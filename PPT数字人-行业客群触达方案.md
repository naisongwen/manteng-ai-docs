# PPT 数字人：行业客群触达方案

> 2026-12-28。承接《传统行业客户与 PPT 讲解链路-增长分析》与两份示例课件、4 条公共案例。
> 结论基于线上库只读查询 + 本地代码核对；本文件只做方案，未执行任何发布/部署。

## 一、先说结论

**不缺素材，缺的是「带参数的行业分发」。**

现有家底：15 张营销落地页（含 3 张行业页）、`public/docs/` 30 篇问答页、43 篇问答库多平台改写稿、
公众号稿 2 篇（`ppt-video-wechat.md` 通用 + `safety-training-wechat.md` 行业）、知乎 4 篇、小红书 6 篇、
11 张渠道二维码、2 份自制示例课件、`public_example` 4 条案例（其中安全类 2 条），
以及 **完整的最小归因链路**（`public/lp.js` → `src/utils/attribution.ts` → `POST /attribution` →
`interactive_user.source`）。

但线上 8,283 个账号里 `source` 非空的**只有 1 条**（`seo / pricing`）。也就是说这套归因刚上线、
还没被用于任何一次投放。所以第一优先级不是"再补归因开发"，而是**所有外发链接统一带 UTM**，
让渠道效果第一次变得可测。

另一个缺口：三张行业页里匹配到的「示例/样例」全是 `.pptx 格式说明`文字，
**没有任何一张挂了配套样例课件或案例成片**。刚做好的两份 pptx 与 4 条公共案例正好补这个空。

## 二、先定优先级：谁值得重点投

按近 90 天 `ppt_task` 课件名分类 + 真实订单（按用户主类别去重）：

| 优先级 | 行业 | 用户 / 付费 | 收入 | ARPU | 时效 |
|---|---|---|---|---|---|
| P0 | 安全 / 合规培训 | 5 / 1 | 68 元 | **68.0** | **853 号令 2027-01-01 施行，剩 4 天** |
| P1 | 企业内训 / 人力资源 | 归入内训场景 | — | — | 年初培训计划、述职季 |
| P2 | 工程 / 化工汇报 | 6 / 2 | 40 元 | 20.0 | 1 月结课/答辩季，无硬窗口 |
| 不重点 | 教育 / 教学课件 | 31 / 7 | 100 元 | 14.3 | 量最大但最不赚钱 |
| 不投 | 产品方案、金融财税 | 6 / 0、8 / 0 | 0 | 0 | 无付费证据 |

教育课件近 30 天 49 个任务、最活跃，但没有归档留痕/发票/批量这些 B 端需求，
与"提高付费额度"的主线相反，**靠 SEO 长尾自然承接即可，不单独投放**。

## 三、按行业给触达动作

### P0 安全 / 合规培训（这周，唯一有硬窗口的）

- **决策人**：企业 EHS / 安全负责人、安全培训机构课程负责人、园区与宣贯活动组织方。
- **聚集地**：地方应急管理系统宣贯会、安全培训机构公众号与学员群、EHS 交流群、协会资料包。
  天津、广州花都（5,337 家企业、122 分会场）正在宣贯且明确"把宣讲视频制作成课件下发"。
- **钩子不是「AI 数字人」**，是「课件已经做好了，怎么让每个班组都听一遍、需要时还能回看」。
  这条正好是 `safety-training-wechat.md` 的开头，稿子现成、口径已写明"不解读法规、不构成合规意见"。
- **现成可挂**：`/safety-training-video/`（keywords 已含隐患排查、宣贯课件、岗位操作规程）、
  两份示例课件（新员工安全培训 / 隐患排查宣贯）、公共案例 22 与 25 的成片。
- **动作顺序**：
  1. 安全稿带 UTM 发公众号，文内链 `/safety-training-video/`；
  2. 把两份 pptx 与 2 条案例成片挂到该落地页（**需授权：改 `public/` 并部署**）；
  3. 找 3–5 家安全培训机构 / 园区 / EHS 咨询，给"代做一份宣贯课件讲解视频"的样例包换转发；
  4. 知乎补一条回答：「新条例施行，宣贯课件怎么下发到班组」，走同一 UTM。

### P1 企业内训 / 人力资源（1 月）

- **决策人**：HR / 培训负责人、内训师、培训服务商。
- **钩子**：`ppt-video-wechat.md` 开头那段"今年只改四页，视频要重录一遍，一个下午过去嗓子哑了"——
  这是全站最贴内训痛点的文案，直接行业化改写即可。
- **现成可挂**：`/corporate-training-video/`、公共案例 24「人力资源岗位年度述职答辩」。
- **动作**：通用 PPT 稿改内训版发公众号；小红书篇 2（老师/培训师课件变讲解视频）换行业标签复投；
  内训师社区 / HR 科技渠道做一次内容合作。

### P2 工程 / 化工汇报（1 月，无窗口所以排后）

- **决策人**：设计院 / 工程公司技术负责人、工科院系教师与研究生。
- **差异化卖点**：术语读音纠正。线上课件名里有净现值、全生命周期成本、精馏、甲烷化工段、
  工程经济评价——编辑台的「全篇读音纠正」（任务级 `ppt_task.pronunciation_rules`，`{from,to}`
  最多 10 条）正好是这个客群会关心的细节，通用稿里完全没提。
- **动作**：`/chemical-engineering-ppt-video/` 目前零样例 → 做第三份示例课件（工程设计汇报）；
  问答库补 2 条术语读音问句；专业论坛 / 高校课程汇报季做定向内容。
- 注意：`pronunciation_rules` 是任务级设置，课件文件带不了；规则一改会让命中页配音/成片失效并重合成。

## 四、渠道分层：按"能不能马上做"排

### A. 自有内容与搜索（零成本，这周就能做完）

1. **统一 UTM**（见第五节），所有外发链接、二维码指向、公众号阅读原文都带上。
2. **三张行业页补样例**：样例课件 + 公共案例成片。`gen_marketing.py` / `docs_data.py` 是内容源，
   `submit_sitemap.py` 负责提交收录；改完是一次正常前端构建发布，**需要明确授权**。
3. **43 篇问答库补行业问句**（现成多平台改写稿 `faq-43-multiplatform-rewrite.md` 体例，
   每问含小红书 / 知乎 / 短视频三版），建议先补 8 条：
   - 安全生产宣贯课件怎么转成讲解视频下发到班组
   - 隐患排查培训课件做成视频要不要重做 PPT
   - 岗位操作规程 PPT 能逐页配讲解吗
   - 培训课件讲解视频能不能留档、导不导出讲稿
   - 化工设计汇报里的专业术语数字人会读错吗
   - 净现值、全生命周期成本这类词怎么改读音
   - 内训课件每年只改几页，视频要不要重录
   - 述职答辩 PPT 能不能做成讲解视频
4. **知乎 4 篇 / 小红书 6 篇**做行业版改写；`articles/qr/` 已有 11 张渠道二维码
   （`ai-ppt-video.png`、`ppt-video-pricing.png`、`ppt-video-docs.png` 等）可直接复用。

### B. 合作与关系（需要人，1–2 周）

给园区、安全培训机构、EHS 咨询、行业协会提供**脱敏行业样例包**（3 条成片 + 2 份 pptx），
争取挂在宣贯资料包 / 公众号 / 分会场资料里。口径只说"便于归档留痕"，不做法规权威解读或"合规保证"。

### C. 存量账号定向（谨慎）

`interactive_user` 有手机号，可筛"用过 PPT 链路但未付费 / 只付过 10 元"的账号做**一次服务性通知**
（如稳定性修复告知 + 样例课件），不做营销短信轰炸，不做频次投放。

### D. 付费投放（先别做）

当前归因是**账号首次来源、先到先得**，无法归因单次投放带来的付费；
在 `source` 有分布之前投钱等于盲投。先跑 A/B 两周再看。

## 五、UTM 规范（让归因第一次跑起来）

链路已通，不用开发：
`lp.js` 把 `{query, landingPath, referrer, ts}` 存进 localStorage `mt_attribution`
→ 用户点落地页 CTA（`href="/ppt"`，同域，localStorage 保留）
→ 工作台登录后 `reportAttribution` 调 `POST /attribution`
→ `AttributionServiceImpl` 写 `interactive_user.source`（`WHERE source IS NULL`，先到先得）。
**CTA 不需要带参数**；带 `utm_*` 的推广链接总是覆盖本机 30 天内的旧记录。

参数约定：

| 参数 | 含义 | 取值示例 |
|---|---|---|
| `utm_source` | 渠道 | `wechat` / `zhihu` / `ehs_partner` / `park` / `xhs` |
| `utm_medium` | 内容形式 | `article` / `answer` / `referral` / `qr` / `docs` |
| `utm_campaign` | 行业战役 | `safety853` / `internal-training` / `chem-2027q1` |
| `utm_content` | 具体素材 | `safety-wechat-1228` / `partner-huadu` / `zhihu-design-report` |
| `utm_term` | 关键词（可选） | `隐患排查宣贯` |

现成链接示例：

```
https://mindtechassist.com/safety-training-video/?utm_source=wechat&utm_medium=article&utm_campaign=safety853&utm_content=safety-wechat-1228
https://mindtechassist.com/safety-training-video/?utm_source=ehs_partner&utm_medium=referral&utm_campaign=safety853&utm_content=partner-huadu
https://mindtechassist.com/corporate-training-video/?utm_source=wechat&utm_medium=article&utm_campaign=internal-training&utm_content=ppt-video-wechat-internal
https://mindtechassist.com/chemical-engineering-ppt-video/?utm_source=zhihu&utm_medium=answer&utm_campaign=chem-2027q1&utm_content=zhihu-design-report
```

自然搜索不用带 UTM：`attribution.ts` 会自动兜底成 `utm_source=seo` + `utm_content=落地页 slug`
（如 `safety-training-video`），**别自己占用 `seo` 这个值**。

投放后用只读 SQL 验证：

```sql
SELECT source->>'utm_source' AS src, source->>'utm_campaign' AS camp,
       source->>'utm_content' AS content, count(*) AS users
FROM interactive_user WHERE source IS NOT NULL
GROUP BY 1,2,3 ORDER BY users DESC;

SELECT u.source->>'utm_content' AS content, count(DISTINCT o.md5) AS payers,
       sum(o.amount)/100 AS yuan
FROM product_order o JOIN interactive_user u ON u.md5=o.md5
WHERE o.trade_state='SUCCESS' AND u.source IS NOT NULL
GROUP BY 1 ORDER BY yuan DESC;
```

**已知限制**：`source` 按账号先到先得、归因有效期 30 天、老账号不会被新投放改写；
`product_order` 仍只有 `app_key`，**订单级归因没有**。所以能回答"哪个渠道带来的新用户后来付了钱"，
回答不了"这一笔订单是哪次点击促成的"。

## 六、前置与红线

- **P0 稳定性是投放地基**：12-27 该链路 44 成功 / 40 失败，"第 11 页"超时 24 次。
  付了钱拿不到完整交付物时，任何触达都是把人送进漏斗破口。先做单页自动有限次重试/降档、
  页卡「仅重做本页」、编辑只失效受影响页并自动续跑、上传时整份报价。
- **合规口径**：延续两份示例课件——不提条文号、不解读法规、不出现真实单位或事故数据，
  只说"便于归档留痕"，落地页 FAQ 与公众号稿都已写明"不构成合规意见"。
  853 号令施行日期只能作为**落地页/稿件的客观时效陈述**，不能写进课件内容。
- 页面不设服务门禁（表单永远可见）；`MEMBERSHIP_NOT_SUBSCRIBED` 与 `CREDIT_NOT_ENOUGH` 共用 code 208；
  异步能力的前端等待只用 `createPoller`。
- 本方案涉及 `public/` 内容改动与前端构建发布时，**需用户明确授权**才执行（部署红线）。

## 七、衡量什么

先让 `source` 从 1 条变成有分布，再谈 ROI。按 `utm_content` 依次看：
新注册数 → 其中首次使用 PPT 链路的比例 → 付费转化 → 付费金额与 ARPU。
两周后按行业对比 `utm_campaign`，把预算与人力集中到能产生 30/68 元档订单的那条渠道。
