# AI 会话统一模型（session / message / task）

> 目标：把「网页 agent 对话」「知识库公开问答」「模板任务调用」收敛成同一套概念与同一套写入协议。  
> 本文是纲领，`知识库与对外咨询H5-设计.md` 与 `LLM调用记录统一存储-评估.md` 降为实现细节。

---

## 1. 复杂度从哪来：不是表多，是同一件事有 5 种取法

`interactive_record` 现在同时装着三种东西，用三把刀切：

| 装的东西 | 怎么区分                          | 特征                  |
| ---- | ----------------------------- | ------------------- |
| 任务行  | `isTaskRow`                   | 有状态机、有回调、有重试        |
| 对话行  | `session_id IS NOT NULL` 且非任务 | `result_url` 存助手正文  |
| 附件行  | `service_type` + 在同一轮里        | 存文件元信息，被 `[附件N]` 引用 |

在于是「读会话内容」这一个意图，长出了 5 个方法，每个都带一段「为什么不能拿另一个顶替」的注释：

| 方法                               | 排序                            | 为什么单独存在              |
| -------------------------------- | ----------------------------- | -------------------- |
| `getInteractiveRecordsBySession` | `id ASC` + 游标                 | 前端时间线分页              |
| `getRecordsByTurn`               | `id ASC`                      | 按轮找附件，不想搬整个会话        |
| `getRecentRecordsUpToTurn`       | `turn_id <= ?` + `id DESC`    | 附件序号在最近几轮里都认         |
| `getRecentRecordsBySession`      | 先 DESC 取 N 再反转                | 服务端重建上下文（要最近的，不是最旧的） |
| `getRecentTaskRecords`           | `id DESC` + `service_type IN` | 回答「刚才那个好了吗」          |

**这 5 个方法的差异全部来自「排序方向」和「过滤条件」，不来自数据模型。** 这是最典型的可收敛信号：同一个表、同一个索引、五个特化查询。

再看概念层，实际有 6 个名字在描述 3 件事：

```
session（容器）
  └── turn（一次用户发言）
        └── round（轮内第 N 次模型往返）   ← 与下面的 record 1:1
              └── record（一行账单）
                    还有 task / attachment 混在同一张表
```

`round` 和 `record` 是 1:1 的（每轮往返各冻结各结算），却有两个名字；`task` 和 `attachment` 不是消息，却和消息同表。

**结论：复杂度的根因是「4 个概念描述 2 层结构」+「3 类数据同表」。**

---

## 2. 统一模型：3 个概念

```
session   一段对话（容器，只有身份与游标，不含内容）
  └── message   一条消息（user 一行、assistant 每个往返一行；计费挂 assistant）
        └── task    产物（可选，挂在该轮的 message 上，不在 message 内）
```

- `session`：一段对话。网页 agent 一个会话一行，知识库一次访客咨询一行
- `message`：**一次模型往返**。用户发一句 → 模型答一句 = 1 条（若模型调了工具，一次用户发言会有多条 assistant message）
- `task`：异步产物。它是 message 的**兄弟**，不是子节点 —— 因为任务的生命周期（状态机/回调/重试）与消息无关，只是发生在同一轮

三个概念覆盖全部场景：

| 场景                  | session                    | message            | task |
| ------------------- | -------------------------- | ------------------ | ---- |
| 网页 agent            | 有（`kind='agent'`）          | 一轮多条               | 有则挂  |
| 知识库公开问答             | 有（`kind='kb'`，访客 token 归属） | 一问一条               | 无    |
| 模板任务（plan/deck/ppt） | **无**                      | 有（`session_id` 为空） | 有    |
| 公开代理 `/v1`          | **无**                      | 有（`session_id` 为空） | 无    |

**`session_id` 可空是这个模型能统一的关键。** 有会话的场景填上，没有的留空，`message` 表照写不误 —— 不需要为「一次性调用」另开一张表。

---

## 3. 表结构

### 3.1 `ai_session`：由 `agent_session` 扩两列

```sql
-- 现有 6 列不动：id / md5 / title / is_deleted / create_date / update_date
ALTER TABLE agent_session ADD COLUMN IF NOT EXISTS kind VARCHAR(16) NOT NULL DEFAULT 'agent';
ALTER TABLE agent_session ADD COLUMN IF NOT EXISTS owner_type VARCHAR(16) NOT NULL DEFAULT 'md5';
ALTER TABLE agent_session ADD COLUMN IF NOT EXISTS owner_id VARCHAR(64);
ALTER TABLE agent_session ADD COLUMN IF NOT EXISTS visitor_token VARCHAR(64);
ALTER TABLE agent_session ADD COLUMN IF NOT EXISTS turn_seq INT NOT NULL DEFAULT 0;

-- kind='kb' 时不看 md5，看 (owner_id=spaceId, visitor_token)
CREATE INDEX IF NOT EXISTS idx_session_kb_visitor
    ON agent_session (owner_id, visitor_token)
    WHERE kind = 'kb' AND COALESCE(is_deleted, 0) = 0;
```

四条列的用途：

- `kind`：`agent` / `kb`。将来 `voice` 直接加枚举值，不改结构
- `owner_type` / `owner_id`：`md5` 场景 `owner_id` 留空（沿用 `md5` 列）；`kb` 场景 `owner_id` 存 `spaceId`
- `visitor_token`：**公开侧拿到的会话引用，不是自增 id**。访客看到自增 id 就等于能看到全平台会话总量
- `turn_seq`：会话内轮次游标，见 §4

**为什么不新建 `ai_session` 而改 `agent_session`**：它只有 6 列、7 个方法在跑，改名会让 7 处调用点全部变动而收益为零。加 `kind` 之后语义已经通用，等哪天真要改名，`ALTER TABLE ... RENAME` 是一行 DDL。

### 3.2 `ai_message`：一行 = 一条消息

```sql
CREATE TABLE IF NOT EXISTS ai_message
(
    id             BIGSERIAL,
    md5            VARCHAR(64)  NOT NULL,           -- 计费主体
    session_id     INT,                             -- 可空：一次性调用没有会话
    turn_seq       INT,                             -- 会话内第几轮用户发言；无会话时为空
    role           VARCHAR(16)  NOT NULL,           -- user / assistant
    round          SMALLINT     NOT NULL DEFAULT 0, -- user 行 0；assistant 行 1..N
    scene          VARCHAR(24)  NOT NULL,           -- agent / kb / plan / deck / proxy
    bucket         VARCHAR(30),                     -- 计费桶
    scope_id       INT,                             -- kb 的 spaceId、deck 的 deckId
    visitor_token  VARCHAR(64),                     -- kb 访客归属
    content        TEXT,                            -- user=原话，assistant=回答
    attachments    JSONB,                           -- user 行的附件元信息，见 §3.4
    tool_calls     JSONB,                           -- assistant 行的工具调用链
    provider       VARCHAR(24),                     -- qwen / anthropic / doubao / none
    model          VARCHAR(64),
    tokens_in      INT,
    tokens_out     INT,
    quota          INT          NOT NULL DEFAULT 0, -- 收了多少积分；只有 assistant 行非 0
    settled        SMALLINT     NOT NULL DEFAULT 1, -- 0 待结算 / 1 已结算 / 2 已退冻结
    status         VARCHAR(20)  NOT NULL,           -- COMPLETED / FAILED
    answered_by    VARCHAR(16),                     -- kb 专属：entry / model
    entry_ids      VARCHAR(128),                    -- kb 专属
    error          VARCHAR(255),
    latency_ms     INT,
    create_date    TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id, create_date)
) PARTITION BY RANGE (create_date);
```

一次用户发言产生 1 + N 行（N = 模型往返次数）：

| 行               | role        | round | content             | quota |
| --------------- | ----------- | ----- | ------------------- | ----- |
| 用户提问            | `user`      | 0     | 原话                  | 0     |
| 第 1 次往返         | `assistant` | 1     | 回答（可能只带 tool_calls） | 1     |
| 第 2 次往返（调完工具继续） | `assistant` | 2     | 最终回答                | 1     |

要点：

- **`ORDER BY turn_seq, round, id` 就是模型要的 messages 数组**，不需要任何转换
- **计费只挂 assistant 行**。`user` 行的 `quota` 恒 0、`settled` 恒 1（不参与冻结）
- **`tool_calls` 留在 assistant 行的 JSONB 里，不单独成行**。标准协议里 tool 是独立 role，  
  但那样一次往返要写 1 + 2N 行，且 tool 行的 `content` 永远是工具原始返回，  
  除了回灌模型没有任何消费方 —— 不值得为它占行。读取时从 JSONB 展开成 `role:tool` 消息
- **`id + create_date` 复合主键**：分区表硬要求。这张表**没有按 id 的更新**  
  （结算走 `WHERE id=? AND create_date=?`），所以复合主键不带来额外成本
- **`quota` 与 `tokens_*` 并存**：`quota` 是收了多少积分，`tokens_*` 是花了多少 token。  
  出账争议只能靠后者解释
- **`settled` 默认 1**：一次性调用（KB 直答、代理）不走冻结，直接已结算；只有 agent 有冻结期
- **`user` 行 INSERT 后永不更新**，只有 assistant 行会被写回（`content` / `quota` / `settled`）。  
  一半的行因此是真正的 append-only

**为什么拆两行而不是「一行装一问一答」**：那是上一版的选择，我改了。理由不是审美，是**这份数据有两个消费方，各自写了一版拆解逻辑，而且拆法不一致**：

| 消费方     | 位置                                     | 它怎么拆                                                  |
| ------- | -------------------------------------- | ----------------------------------------------------- |
| 后端重建上下文 | `AgentTurnContextBuilder.appendRecord` | 一行拆成 user + assistant + N 条 tool，带 3 处 `continue`     |
| 前端渲染气泡  | `useAgentChat.ts`                      | 一行拆成两个气泡，**用 `rec-${id}-u` / `rec-${id}-a` 造了两个假 id** |

一份数据两种解释，解释散落在两处、条件还不同（前端多一个 `isBareMediaResult` 判断，  
因为「模型把产物地址当正文回」这种行要特殊处理）。这正是 `result_url` 一列两义的同一个形状，  
只是从「列」挪到了「行」。

拆开后：前端 `role` 直接映射气泡，不用造假 id；后端 `buildHistory` 退化成一次 map。  
**代价是行数翻倍、INSERT 翻倍，但 UPDATE 次数不变**（每往返仍然只回写一次）。

**代价要说清**：内容行数按往返数 ×2 增长。按 §1.5 那张表的口径，KB 场景一年 3650 万行变 7300 万行。  
分区表扛得住，但如果实测下来存量只有几百万行，这个翻倍根本不值得讨论 —— 那就更该选结构正确的那个。

### 3.3 `interactive_record` 减两列职责

任务行保留 `session_id`，但 `turn_id` 换成 `turn_seq`（语义变了，见 §4），并去掉「LLM 行」这个角色：

```sql
-- 任务挂到「哪一轮」，不再挂到「哪个时间戳」
ALTER TABLE interactive_record ADD COLUMN IF NOT EXISTS turn_seq INT;
CREATE INDEX IF NOT EXISTS idx_record_turn
    ON interactive_record (session_id, turn_seq)
    WHERE session_id IS NOT NULL;
```

**迁移期保留 `turn_id` 只读**，新写入双填，切换完成后再删列。

### 3.4 附件：从「一行」变成「一列」

现在附件是 `interactive_record` 的一行（且 `isTaskRow=false`），靠 `(session_id, turn_id, ref)` 三元组查。统一后它是用户消息的一部分：

```json
[{"ref": 1, "name": "报表.xlsx", "url": "...", "size": 20480, "kind": "sheet"}]
```

`[附件1]` 里的 `1` 就是数组下标 + 1，不再需要跨表反查。这一改动同时消掉 `getRecordsByTurn` 与 `getRecentRecordsUpToTurn` 两个方法存在的理由 —— 它们本质上都在做「按轮找附件」。

**标为第二阶段**：附件结构改动影响 `AgentAttachmentServiceImpl` 与工具执行，先跑通消息表，再收附件。

---

## 4. 序：`turn_id` 是这次重构里唯一必须先修的 bug

```java
private int nextTurnId() {
    long now = System.currentTimeMillis() / 1000;
    return (int) lastTurnId.updateAndGet(previous -> Math.max(now, previous + 1));
}
```

三个问题叠在一起：

1. **它是秒级时间戳**，所以不能当「第几轮」展示，也不能写 `turn_id = 1`
2. **`lastTurnId` 是 JVM 内 `AtomicLong`**，多实例下不唯一：同会话两轮打到不同实例、又落在同一秒 → 相同 `turn_id`
3. 后果不是显示错乱，是**数据错**：`getRecordsByTurn(sessionId, turnId)` 正是按这两列查的，会把两轮的行混成一轮

修法：**把序放到会话行上，用一条 UPDATE 原子取**。

```sql
UPDATE agent_session
SET turn_seq = turn_seq + 1, update_date = CURRENT_TIMESTAMP
WHERE id = ?
RETURNING turn_seq;
```

- 跨实例安全（行锁，不是 JVM 内存）
- 单调、唯一、连续，可以直接 `turn_seq <= ?` 比大小
- 顺带把 `touch` 合并进这条语句 —— 现在每轮要写两次（取序 + 刷新活跃时间），合并后一次

`message` 的 `round` 由 Java 循环变量给（1、2、3…），不需要持久化游标。

---

## 5. 读：5 个方法收敛成 1 个

```java
public record MessageQuery(
        int sessionId,
        Integer untilTurn,    // 截止到第几轮（含）；null = 全部
        Long afterId,         // null = 从头
        boolean descending,   // true = 取最近的
        int limit) {}

List<AiMessageDO> find(MessageQuery query);
```

`untilTurn` 取「截止」语义而不是「精确匹配」，因为调用方要的是**上下文窗口**（「这一轮之前说过什么」），  
不是「这一轮有哪几行」。「这一轮精确有哪几行」在附件收进 `attachments` 列（§3.4）之后就没有调用方了 ——  
那是 `getRecordsByTurn` 唯一存在的理由。

所以顺序是：**先做 §3.4 的附件改造，再删 `getRecordsByTurn`。** 在那之前保留一个  
`findByTurn(sessionId, turnSeq)` 作为过渡，别为了「一步到位」把附件和读取一起改。

5 个旧方法如何映射：

| 旧方法                              | 新调用                                     |
| -------------------------------- | --------------------------------------- |
| `getInteractiveRecordsBySession` | `find(q(sid, null, null, false, n))`    |
| `getRecordsByTurn`               | `findByTurn(sid, turnSeq)` 过渡 → 附件改造后删除 |
| `getRecentRecordsUpToTurn`       | `find(q(sid, turnSeq, null, true, n))`  |
| `getRecentRecordsBySession`      | `find(q(sid, null, null, true, n))` 后反转 |
| `getRecentTaskRecords`           | 移出：这是任务表的查询，不属于消息表                      |

索引只需两条：

```sql
-- 会话时间线：ORDER BY turn_seq, round, id 全程走索引，不排序
CREATE INDEX IF NOT EXISTS idx_ai_message_timeline
    ON ai_message (session_id, turn_seq, round, id)
    WHERE session_id IS NOT NULL;

-- 一次性调用（无会话）：按 md5 + 场景翻
CREATE INDEX IF NOT EXISTS idx_ai_message_md5
    ON ai_message (md5, scene, id);
```

两条索引覆盖全部读法。`round` 必须进第一条索引 —— 排序键是 `(turn_seq, round, id)`，  
少一列就要多一次 Sort。**分两张表时是 2+2=4 条，合并后是 2 条**，这是「少一张表」真正的收益。

---

## 6. 知识库怎么接进来：只多一个 `kind`，不多一张表

| 环节           | 网页 agent          | 知识库公开问答                                         |
| ------------ | ----------------- | ----------------------------------------------- |
| 建会话          | 用户点「新对话」          | 访客首次提问时惰性建（`kind='kb'`）                         |
| 会话归属         | `md5`             | `owner_id = spaceId` + `visitor_token`（随机 32 位） |
| 一轮几条 message | 1 + N（N = 工具往返次数） | 2（一问一答）                                         |
| 计费           | 冻结 → 结算           | `settled=1` 直接结算；未命中不建行                         |
| 读上下文         | `session_id`      | `session_id`（同一个读入口）                            |
| 公开侧可见的 id    | 自增 id 无妨（要登录）     | **只能给 `visitor_token`**                         |

**关键：`visitor_token` 必须是随机会话键，`ai_session.id` 绝不能出现在公开响应里。** 这是多租户下的信息泄露 —— 暴露自增 id 等于泄露全平台咨询量。

`kind='kb'` 的 session 不参与 `listByUser`（那是 `md5` 查询，`md5` 为空自然查不到），所以不改 `agent_session` 的任何现有方法，只新增一个 `findOrCreateKbSession(spaceId, visitorToken)`。

### 知识库方案里那条「不做访客会话表」要改

原文：「会话上下文只在前端内存里活一个页面生命周期，刷新即新会话」。

改成：**访客上下文存 `ai_message`，用 `visitor_token` 定位，前端 localStorage 记住 token**。理由：

- 商户要看「这个访客问了 5 句都在问发票」，只有落库才能看
- 后端限流与重复提问判定都需要服务端有据可查
- 成本是每轮多一条 UPDATE（刷 `update_date`），不是多一张表


刷新即新会话仍然成立 —— token 丢了就是新会话，只是旧会话的数据还在（便于商户复盘）。

---

## 7. 迁移：分三步，每步可独立回滚

| 步 | 动作                                        | 可验证点                                        | 回滚                      |
| - | ----------------------------------------- | ------------------------------------------- | ----------------------- |
| 1 | `turn_seq` 上线，`nextTurnId` 改 DB 递增，新旧字段双填 | 并发两个实例同会话连发两轮，`turn_seq` 不重复                | 改回 `AtomicLong`，双填的列不用了 |
| 2 | 建 `ai_message`，LLM 链路**双写**（旧表 + 新表）      | 同一轮问答在两表内容一致、`quota` 一致                     | 停止双写，新表 TRUNCATE        |
| 3 | 读切到 `ai_message`，旧表停写 LLM 行               | `GET /sessions/{id}/messages` 返回内容与切换前逐字段一致 | 读回旧表（旧表还在）              |

**存量不迁**：`interactive_record` 里的历史 LLM 行留原处，靠 TTL 自然清理。迁移几千万行的风险远大于收益，而这些行本来就要过期。

**双轨期唯一不能省的验收项**：两张表的 `create_date` 必须同源（都用 DB `CURRENT_TIMESTAMP`），否则跨表读会把同一轮排错位。

---

## 8. 这次重构能删掉什么

| 删掉                                               | 原因                                                                                                                                       |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `nextTurnId` + `AtomicLong lastTurnId`           | 换成 DB 递增，顺带修掉多实例重号                                                                                                                       |
| 3 个会话查询方法                                        | 收敛进 `MessageQuery`                                                                                                                       |
| `isTaskRow` 分支                                   | 消息行在 `ai_message`，任务行在 `interactive_record`，不再同表判断                                                                                       |
| **两处「一行拆多条」的转换逻辑**                               | `AgentTurnContextBuilder.appendRecord` 的 3 处 `continue`，以及前端 `useAgentChat` 造 `rec-${id}-u` / `rec-${id}-a` 两个假 id。一行一条消息之后，两边都退化成直接 map |
| `prompt LIKE '%"client":"customer-service"%'`    | 换 `scene = 'kb'`，可走索引                                                                                                                    |
| `payload->>'planLlm' = 'true'`                   | 换 `scene = 'plan'`                                                                                                                       |
| `AgentReplySanitizer.withoutArtifactUrls` 在读出侧调用 | 任务行与消息行不同表后，`content` 不再混入产物 URL；该清理移到写入侧                                                                                                |
| `follow_up` 这个 JSON 标记                           | 换 `role` + `round` 表达，不再需要布尔                                                                                                             |

---

## 9. 明确不做

- **不做通用「AI 数据平台」**。`voice_chat_message`（外部回调 + `content_hash` 幂等 + `seq` 排序）、`memoir_material_message`（关系表）、`insights_message`（查询快照）不并进来。它们的写入协议与模型调用无关，并进来只会得到 4 个永远为 NULL 的列
- **不做稿件归一**。`VIDEO_TRANSCRIPT` / `ANIMATION_VIDEO_PLAN` / `SHU_ZI_REN_SCRIPT` 有身份、可回看、可反复出片，是「文档」不是「消息」
- **不把 `ai_session` 拆成 org 级**。租户 = 个人账号，`md5` 既是用户也是租户。要支持多员工共享，改动点是 `ai_session` 加 `org_id`，不是加表
- **不给 `ai_message` 做「按 id 更新」**。分区表上任何 `WHERE id = ?` 都要扫全部分区。  
  唯一的写回是 assistant 行的 `content` / `quota` / `settled`，必须带 `create_date`  
  （`WHERE id = ? AND create_date = ?`）—— 这是它能分区的前提，也是 `AiMessageRow` 里  
  必须有 `create_date` 的原因。`user` 行 INSERT 之后永不更新

---

## 10. 一句话

**把「四层概念压成三层、三类数据分回三张表、五种取法收敛成一个参数对象」** —— 结构上只改了一个序的生成方式，其余是删代码。

真正的收益不是表少了一张，而是：**「一次问答」从此只有一个定义**，agent 和知识库不必各自解释一遍什么叫消息、什么叫轮、钱记在哪。
