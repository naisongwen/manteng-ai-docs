# AI 视频生成

> 口径基准（2026-12-28）：**AI 视频生成是对外主服务；「图片数字人 / 照片对口型」是它的一种能力，不再是独立服务。**
> 本文是这块的唯一结构说明，其它文档、落地页、问答与稿件的口径以本文为准。

## 一、产品结构

| 层级 | 名称 | 入口 |
|---|---|---|
| 主服务 | AI 视频生成 | 工作台 `/ai-video`；落地页 `/ai-video-generator/` |
| 生成方式 | 文生视频 / 图生视频 / 首尾帧 / 全能参考 | 页面顶部四个模式 |
| 其中一种能力 | 图片数字人（照片对口型、口播） | 全能参考里的「开口说话」「图片数字人」「带货口播」「产品种草」等模板 |
| SEO 长尾入口 | `/photo-digital-human/` | 落地页仍在，但 CTA 指向 `/ai-video`，描述已按 AI 视频秒桶统一 |

对外一律叫「AI 视频生成」，**不暴露上游供应商或模型名**。「照片数字人」只作为 SEO 长尾词与用户习惯说法保留在落地页/问答里，不指代一个独立产品或独立计费账户。

## 二、四种生成方式

| 模式 | `videoMode` | 需要什么 | 适合 |
|---|---|---|---|
| 文生视频 | `TEXT` | 一句文字描述 | 没有素材，直接把画面描述变成视频 |
| 图生视频 | `IMAGE` | 1 张图 + 画面描述（可选 1 段参考音频） | 让静态图动起来；参考音频可驱动人物开口 |
| 首尾帧 | `FRAMES` | 首帧 + 尾帧 | 两画面之间的过渡、转场 |
| 全能参考 | `REFERENCE` | 多图 / 参考视频 / 参考音频自由组合 | 保持人物、场景、动作运镜与声音氛围的一致性 |

可选参数：

- 清晰度 `480p / 768P / 1080p / 2K`（默认 768P）
- 时长 4~15 秒（默认 5 秒）
- 画幅 `adaptive`（跟随素材）/ 16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9；文生视频不支持 `adaptive`
- 声音：上传参考音频（成片带同步音轨）、开启 AI 生成音轨、或输出无声视频
- 素材上限：图片 9 张、参考视频 3 段（单段 2~15 秒、总长 ≤15 秒）、参考音频 3 段（单段 2~15 秒、总长 ≤15 秒）
- 参考图规格：宽高 256~5760px、宽高比 0.4~2.5、单张 ≤30MB
- 提示词 ≤7000 字；不写也有推荐描述，模板点一下即填，素材可按 `图片1` / `视频1` / `音频1` 引用

### 图片数字人在哪一条上

不在单独的菜单里。它在**全能参考**模式的一组 `speech` 模板中：一张人物图 + 一句「人物自然看向镜头开口说话」的描述，即可让人物开口；传了参考音频则口型与表情同步该音频，没传则自动切到 AI 音轨。图生视频模式传入参考音频时，上游也能原生输出音画同步的说话画面。

所以「图片数字人」= AI 视频生成在人物口播这一类需求上的用法，规格（4~15 秒、可选清晰度与画幅、参考音频 2~15 秒）跟主服务一致，**不再有单独的时长上限、分辨率或字数闸**。

## 三、计费：一个 AI_VIDEO 秒桶

| 项 | 值 | 落点 |
|---|---|---|
| 服务类型 | `AI_VIDEO("AI 视频生成", 1)` | `ServiceTypeEnum` |
| 单位 | 秒（`rate=1`，`service_limit/used`、`quota` 都直接是秒） | `product_service` |
| 单价 | 0.5 元/秒（50 分/秒） | `PackageGrantServiceImpl.AI_VIDEO_FEN_PER_SECOND`，唯一价格来源 |
| 充值 | 自定义金额，10 元起（=20 秒），上限 3000 元 | `AI_VIDEO_MIN_AMOUNT` / `AI_VIDEO_MAX_AMOUNT` |
| 有效期 | 每笔充值从下单起 3 个月 | `AI_VIDEO_VALID_MONTHS` |
| 下单 | `POST /order/prepay?packageName=AI_VIDEO_RECHARGE&amount=分` | `PackageTypeEnum.AI_VIDEO_RECHARGE`（`amount` 恒 0，只是套餐编码） |

不占通用积分，新人赠送的 10,000 积分也不能抵这个桶；配音等配套能力仍从通用积分扣，提交前两笔报价分开显示。

**冻结与结算同一把尺**：

```
计费秒 = ceil( (输出时长 + max(0, 参考视频秒数)) × 分辨率系数 × (>15秒 ? 2 : 1) )
```

- 分辨率系数：480p 0.45、512p/768P 0.65、1080p 1.0、2K 1.3、未知按 1.0 保守处理
- 参考音频输入免费，不参与计费
- 提交时按请求参数冻结，结算按上游 `usage` 实测秒数同口径折算并**封顶到冻结额**（资金守恒）
- 前端 `estimateBillableSeconds` ↔ 后端 `PackageGrantServiceImpl#photoVideoBillableSeconds`，页面报价与后端同源
- 审核不过、上游异常、付费失败 → 原路退回

## 四、链路与代码落点

| 职责 | 位置 |
|---|---|
| 提交 / 服务状态 / 案例 / 记录 | `VideoGenerationController`（`/video-generation/submit`、`/service`、`/examples`、`/records`） |
| 表单结构 | `VideoGenerationRequestDTO`（整份序列化进 `interactive_record.prompt`） |
| 生成策略（拉取式） | `VideoGenerationStrategy implements LipSyncStrategy, PullTaskAdvancer` |
| 上游客户端 | `MetasoH3Client` / `MetasoProperties`，提交即拿 `taskId` 存进 payload（键 `imageVideoTaskId`） |
| 前端页面与模式/模板 | `src/views/ai-video/`（`index.vue`、`options.ts`、`format.ts`） |
| Agent / MCP 工具 | `VideoGenerationAgentTool`，工具名 `video_generation` |
| 秒桶换算与充值发放 | `PackageGrantServiceImpl#grant`、`#photoVideoBillableSeconds`、`#videoResolutionFactor` |

**拉取式任务没有 worker 心跳**：提交即置 `PROCESSING`（留 `QUEUE` 会被通用调度器当死任务扫走退款），靠 `advance` 定时拉取并 `touchHeartbeat` 保活。同类型下不同链路的记录靠 payload / prompt 归属区分，**所有「按 service_type 扫在途记录」的逻辑都必须先判归属再动手**（见 `VideoGenerationStrategy#advance`）。

## 五、已下线与内部口径（别再对外写）

1. **原「照片数字人」独立服务已下线**。旧形态是火山 OmniHuman 2.0：一张照片 + 音频/文案 → 720P 说话视频，0.6 元/秒、独立「照片数字人时长」账户、最长 5 分钟 / 1200 字、`image_lipsync` 工具名，还有一套专门的照片要求与提示词指南。现在 `PhotoHumanServiceImpl` 的 `submit` / `confirmOnRecord` / `previewVoice` **没有任何 controller 调用**，只剩 `PhotoHumanWatchdog` 调 `refresh` / `fail` 收尾历史在途单。旧规格、旧价、旧工具名都不再适用。
2. `PHOTO_HUMAN` 枚举与 `PHOTO_HUMAN_FEN_PER_SECOND` 常量**已从代码删除**；全仓库只剩 OSS 目录名 `photo_human`，别把它读成产品名或计费桶。
3. `IMAGE_LIP_SYNC("动效短片画中画（内部）", 300)` 是**动效短片内部画中画子账单**（自研 AVTR-1，300 积分/分钟、不足 1 分钟按 1 分钟），走通用积分，不是对外产品。禁止在任何页面、落地页、文档、`llms.txt` 或通知里写成「照片数字人 300 积分/分钟」。
4. `PackageTypeEnum.IMAGE_LIP_SYNC` 是 2024 年后停售的历史套餐，仅保留给历史订单 `valueOf` / 展示；新单走 `AI_VIDEO_RECHARGE`。
5. `/lip_sync/submit_img_lip_sync`、`/lip_sync/submit_image_avatar` 均已 `@Deprecated`，前端无调用方，仅内部画中画链路沿用；不要作为对外产品入口写进 API 文档或示例。
6. 历史数据兼容：配音单与成片单曾共用 `AI_VIDEO`，靠 `payload.voiceOnly` 区分；新单不再产生这种记录，兼容条件保留在 `PhotoHumanServiceImpl` 的「我的作品」分页里。
7. 邀请奖励发放秒数时，若桶已过期须用覆盖式 `addServiceQuota` 作废旧余额——`addServiceQuotaIncrement` 取 `max(现有到期日, 新到期日)`，只延不缩，会让已过期余额「复活」。

## 六、对外内容现状（口径已统一，仅层级待统一）

- `scripts/docs_data.py` 的问答分类仍是 `('photo', '照片数字人与 AI 视频')`，其中 `ai-video-bucket` / `ai-video-model` 两页及 43 篇改写稿的价格、秒桶、四模式口径**均已是新口径**（0.5 元/秒、3 个月、独立秒桶），只是仍把「照片数字人」当并列栏目名。
- `/photo-digital-human/` 落地页描述已改为「按 0.5 元/秒独立 AI 视频秒桶计费」，CTA 指向 `/ai-video`，属正常的长尾 SEO 入口，不是旧服务 resurrect。
- 若要彻底统一层级，可把分类名改成「AI 视频生成」、把文案里的「照片数字人」改成「AI 视频生成 · 图片数字人」，但这会触发 `gen_marketing.py` 重新生成全部问答页并需重新构建发布，属发布动作，另行安排。

## 七、变更记录

- 2026-12-28：按「原照片数字人服务下线、图片数字人归入 AI 视频生成」重整理；删除旧稿 `照片数字人.md`，同步 `数字人服务功能.md`、`数字人与语音合成服务.md`、`API_DOC.md`、`MCP.md`、`README.md` 与两篇上线稿的过时口径。
