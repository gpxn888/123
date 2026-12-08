# Mika Life OS — V1.1 跨 AI 架构审查 Round 03

- 审查轮次：Round 03
- 日期：2026-12-08
- 审查对象：《Mika Life OS — V1.1 跨 AI 架构审查与对齐提案（Round 02）》
- 基线：Master Plan V1.0（00–17）；archive 中的专题02、B03、B04、V0.1 任务书和研究档案
- 证据边界：本轮没有联网核验，没有克隆或构建任何上游项目，也没有接触用户设备。证据等级标注如下：
  - 【文档声明】：来自 B03、专题02 等既有文档。
  - 【记忆】：审查方自身知识，本轮未核实。
  - 【推测】：审查方推断。
  - 【实测】：本轮没有任何实测。

  文中所有数字阈值都是建议，不是测试成绩。
- 已知设备（不再询问）：日常主力是 iPhone；有 Mac mini、高驰运动手表、Root 过的小米平板（MIUI Pad 14.0.9）。
- 组织方式：按 Round 02 第 12 章的 10 项要求逐项回应，章节对应推荐格式。

---

## 0. 总体结论

1. **接受 E02（音频）和 E04（记忆）进入 V0，但两项的实验设计都要改。**
   - E04 现方案比较"手选的相关上下文"和"无上下文"，结论几乎是预先确定的，测的不是真正的未知数。
   - E02 需要把"信息价值"和"采集质量"拆开，否则口袋录音得到的负面结果无法解释。
2. **音频分歧的解法是采集与处理解耦。** D1 起零代码采集，原始文件保留；处理管线在 D5 之后建成，再批量补跑存量。这样既回应了 Round 02 的"不可回溯"关切，也不会让音频工程挤占前期。
3. **撤回审查方上一轮"让 Aurboda 做 V0 数据底座"的建议。** 落到工程颗粒度后，它会和主动记录、证据文件、13 号契约形成两个事实源。改为：**SQLite 是唯一事实源，Aurboda 只作为限时 2 小时的导入解析器备选。**
4. **Round 02 漏了几项会让 Codex 第一天就卡住的执行细节**，本文第 4、6、9 章逐项给出方案：
   - V0 用什么技术栈。
   - Codex 与真实数据如何隔离。
   - 心率、定位等高频时间序列怎么存。
   - 中文全文检索怎么分词。
   - ChatGPT 导出的对话是树结构，怎么展开。
   - Apple Health 导出的记录没有 ID，怎么去重。
   - 网页离线缓存要求 HTTPS。
   - 国内网络下内网穿透是否可用。
5. **Mika 区别于"生活数据面板"的真正验证点是跨来源问题**，也就是需要至少两个数据来源才能回答的问题，而不只是音频或记忆本身。问题集里要单列这类问题并单独计分（见 2.3）。
6. **V0 的 MUST 编码量约 50–85 小时**（Codex 辅助下用户投入的有效工时）。按每天 3 小时算，编码要 3–4 周。但生活记录从 D1 就开始，不等编码完成。D14 复盘要同时满足"满 14 天数据"和"MUST 全部完成"两个条件。
7. **"工程基础 15%"偏低。** 契约、存储、隐私是所有实验的前提，按第 5 章的任务估算，约占编码量的 35–40%。

---

## 1. 共识矩阵

Round 02 第 2 节表格中的其余 11 项已经达成共识，这里不再展开。下表只列有新判断的条目。

| # | Round 02 条目 | 判断 | 理由 | 替代方案 |
|---|---|---|---|---|
| 1 | §3 音频从 D1 开始 | 部分同意 | "不可回溯"适用于长期产品，不适用于 14 天实验：少采 14 天对长期价值没有影响。但低成本采集确实没有理由推迟。 | D1 起零代码采集，D5–D6 建处理管线并补跑存量；不做连续 24 小时录音；夜间声音降为 SHOULD |
| 2 | §4 E04 有/无记忆对照 | 不同意（方法） | 手选上下文对比无上下文，几乎必然是前者更好。真正的未知是：自动检索能不能找对；旧 AI 回答会不会被当成用户事实；是否比现成产品自带的记忆更好。 | A/B/C/D 四条件对照（2.2） |
| 3 | §5 V0.1 = Flutter 三端、对话、记忆、同步、Agent 适配 | 部分同意 | 这只是把 V1.0 的一次性铺开整体后移。V0.1 的内容应该由 V0 结果决定。 | V0.1 内容按 8.3 的条件表组合。增加 **V0 代码延续原则**：V0 的存储、契约、导入器、API 必须能直接成为 V0.1 的后端，不写一次性代码 |
| 4 | §6 E01"可信时间线" | 部分同意 | 没有定义"可信"。 | 定义为：导入正确、时间对齐、参考事件覆盖率达标（8.1） |
| 5 | §6 E03 | 同意并补充 | 14 天内体重的变化信号小于日常波动，结果指标没有意义。 | 只测过程指标：依从性、记录负担、洞察有用率、是否带来决策改变。体重用 7 日移动平均，仅作描述 |
| 6 | §7 14 天日程 | 不同意（顺序） | D1 先部署 Aurboda，主动记录到 D4 才可用，Life Lab 实际只有约 10 天数据；D1 任务过载；没有区分用户操作和 Codex 编码；没有区分日历时间和工时。 | D0/D1 先用零代码方式开始记录；记录网页 D2–D3 可用；导入器随后。任务标注［用户］/［Codex］（第 5 章） |
| 7 | §8 Life Lab 001 增重与运动平衡 | 部分同意 | 跨领域的选择合适，但"运动平衡"没有主指标，也没有测量协议。 | 主指标：7 日移动平均体重（描述性）、每日能量摄入代理（餐次 × 份量档）、训练负荷。称重协议：晨起、排便后、早餐前。主题由用户最终决定（U1） |
| 8 | §9 Aurboda 首选存储 | 不同意 | 主动记录、照片证据、修订和墓碑、13 号契约都需要自己控制的存储。让 Aurboda 当存储，等于两个事实源，再加 PostgreSQL 和一层映射。它对 V0 的真实价值只在解析 Apple Health 和 FIT，而这两项用 Python 库几小时就能完成。 | SQLite 唯一事实源；Aurboda 做 2 小时 spike，只作解析器（第 7 章） |
| 9 | §9 架构图 | 遗漏 | 没有技术栈、进程划分、数据目录，也没有 Codex 的访问边界。 | 第 4 章 V0 技术基线 |
| 10 | §2"13 号作为唯一现行契约" | 部分同意 | 13 号的字段对 V0 来说太多（sync_state、received_at、设备撤销等）。更重要的是没有区分"事件"和"高频时间序列"：心率样本按事件存，会让时间线和去重都失效。 | 契约 v1 = V0 必需子集 + 保留字段；新增 series、coverage、event_aliases 表（第 6 章） |
| 11 | §10 验收方法 | 同意 | — | 第 8 章补上具体数字 |
| 12 | §11 投入比例 35/30/20/15 | 证据不足 | 比例应该从任务估算推出来，不应先验设定。 | 采用第 5 章的任务工时，不另设比例 |
| 13 | §1 #1"三端自主客户端"为已认可方向 | 交给用户决定 | 和 #10 硬件一样，属于用户偏好。作为长期目标可以，但不应自动成为 V0.1 的第一项。 | 列入用户决策 U9 |

---

## 2. 核心分歧：E02 音频与 E04 记忆

结论：两项都保留为 V0 的 MUST，按下面的设计执行，并且各自先做零代码预检。

### 2.1 E02 重新设计：拆开"信息价值"与"采集质量"

**问题：** 用户日常用 iPhone，Android 设备是平板，所以 V0 唯一的随身麦克风就是 iPhone（放口袋、放桌上或挂绳）。如果直接测"全天音频有没有用"，得到负面结果时，分不清是音频本身没价值，还是口袋收音太差。

| 子项 | 方法 | 样本 |
|---|---|---|
| E02-a 信息价值 | 选 3 个采样日（不连续，工作日和周末都要有），在允许的时段用 iPhone 录音，优先挂绳挂胸前或放桌上，不放裤兜。当天睡前，用户写一份"今天值得记住的事"作为参考集。ASR 转写后，用户花不超过 15 分钟浏览转写稿，标出有价值的条目。 | 3 天 × 每天 4–8 小时 |
| E02-b 转写质量 | 按场景抽样计算 CER（字符错误率），三个场景：本人语音笔记、桌面近距离对话（已获同意）、口袋。 | 3 个场景 × 10 段 × 每段 20–30 秒 |
| E02-c 语音笔记 | 每天 1–3 条主动语音笔记，替代部分文字记录。 | 14 天 |
| E02-d 夜间声音（SHOULD） | 小米平板放床头，原样使用 Sleep Secret，再导出它识别的事件。 | 2 夜 |

**"音频独有的有价值条目"的操作定义**：同时满足以下三点。
1. 用户标记为值得保留。
2. 当天其他任何来源（主动记录、健康数据、位置、聊天历史）都没有这条信息。
3. 能在转写稿里用关键词搜到。

**零代码预检 E02-0（D1–D2）：** 第一个采样日录完后，用任何现成的转写方式粗看一遍。如果用户确认"几乎没有其他来源没有的信息"，E02 的处理管线降为 SHOULD。

**采集与处理解耦：** 从 D1 起，原始文件按"同意依据"放进 inbox 子目录（见 4.3）。处理管线在 D5–D6 建成后，批量处理存量文件。

### 2.2 E04 重新设计：测检索与污染，不测"给上下文有没有用"

| 条件 | 内容 | 作用 |
|---|---|---|
| A 无记忆 | 只给问题 | 下限 |
| B 自动检索 | 系统从全量历史中自动检索前 k 个片段作为上下文 | 被测对象 |
| C 神谕上下文 | 用户事先手选的正确来源片段 | 上限。B 与 C 的差距就是检索损失 |
| D 现成产品记忆（SHOULD） | 同一组问题，交给 ChatGPT 的记忆/项目功能或 Claude Projects 回答 | 竞品基线。如果 D ≥ B，Mika 的差异只能来自"可跨模型迁移"和"能引用证据"，而不是回答质量 |

- **指标：**
  - 正确性：每题 0/1/2 分。
  - 捏造：单独标记。
  - 引用有效性：引用的片段是否真的支持答案。
  - 污染：把旧 AI 的建议当成用户的决定。
  - 过时：已经有更新的观点，仍然使用旧观点。
  - 上下文 token 数。
- **问题集：** 20 题，必须预先登记。分类为：事实 4 题、决策及理由 5 题、已改变或放弃的观点 4 题、时间线 3 题、偏好 4 题。
- **固定条件：** 三个条件使用同一个模型、温度 0、同一个提示词模板。
- **零代码预检 E04-0（D1，约 1 小时）：** 挑 5 道题，手动把相关的历史对话粘进聊天窗口问一遍，也就是手工版的条件 C。如果有没有上下文差别不大，说明问题集没选对，要先改问题集。

### 2.3 真正的差异化验证：跨来源问题

在问题集里单独列出"跨来源问题"，也就是回答需要至少两个来源的问题。例如：

- "训练强度大的那几天，我当天吃得比平时多还是少？"（主动记录 + 高驰）
- "上次我为什么决定调整训练时间？调整后那一周睡得怎么样？"（历史记忆 + 健康数据）
- "肠胃不舒服的那两天，前一晚吃了什么、睡得怎么样？"（主动记录 + 健康数据 + 如厕记录）

跨来源问题的正确率要单独报告。生活数据面板回答不了这类问题；如果 Mika 也答不好，差异化就不成立。

---

## 3. V0 范围矩阵

### 3.1 MUST

| ID | 内容 | 关联实验 | 交付物 |
|---|---|---|---|
| M1 | 契约 v1、SQLite 存储、迁移、kind 校验、测试 | E01–E04 | `mika/core/`、`migrations/0001_init.sql`、`schemas/kinds/*.json`、`tests/` |
| M2 | 主动记录：服务端渲染的网页，加 iOS 快捷指令快捷按钮，支持按照片 EXIF 时间批量补传 | E01、E03 | `mika/web/`、`docs/shortcuts.md` |
| M3 | Apple Health 导入，包括高驰同步到 Health 的数据 | E01、E03 | `mika/importers/apple_health.py`、`reports/health_sources.md`（来源 × 类型清单） |
| M4 | 时间线与检索：Datasette 只读挂载，加每日统计视图（含覆盖率） | E01、E03 | `datasette/metadata.yml`、canned queries、`migrations/` 中的视图 |
| M5 | 音频：inbox → 证据 → VAD + ASR → 转写段事件；CER 抽样工具；E02 计分表 | E02 | `mika/importers/audio.py`、`tools/cer_check.py`、`lab_templates/e02_scoring.csv` |
| M6 | 聊天历史：导出 → Markdown → 中文全文索引 → A/B/C 评测脚本 | E04 | `mika/importers/chat_history.py`、`tools/eval_memory.py` |
| M7 | 周度导出包 + 统计 + 云端解读 + 洞察反馈 | E03 | `mika/export/`、`tools/weekly_report.py` |
| M8 | 隐私基线：数据目录隔离、唯一外发路径、金丝雀外发测试、密钥脱敏、删除传播、加密备份 | 全部 | `tests/test_privacy.py`、`docs/privacy_v0.md` |
| M9 | 预登记、每日参考记录、V0 报告生成 | 全部 | `lab_templates/`、`tools/v0_report.py` |

### 3.2 SHOULD

| ID | 内容 | 关联实验 | 启用条件 |
|---|---|---|---|
| S1 | 高驰 FIT 文件导入 | E01、E03 | T05 的清单显示 Health 里缺睡眠或训练细节 |
| S2 | 位置：OwnTracks iOS 的 HTTP 模式 + 停留点检测 | E01 | 2 小时 spike 内能在后台稳定上报 |
| S3 | ActivityWatch 导入（含敏感窗口排除） | E01 | 有剩余编码时间 |
| S4 | 夜间声音：原样使用 Sleep Secret 并导入其导出事件 | E02 | 用户同意卧室录音场景（U6） |
| S5 | Aurboda spike（限时 2 小时，只作解析器） | E01 | 见 7.2 |
| S6 | Health Auto Export 自动推送，替代手动导出 | E01 | 用户同意付费（U7） |
| S7 | 用独立的 macOS 用户运行数据服务 | 隐私 | 用户接受这点使用摩擦（U10） |
| S8 | E04 加向量检索 | E04 | BM25 的 recall@10 低于 70% |
| S9 | 本地 MCP 服务（3 个只读工具），作为自然语言查询入口 | E01、E03、E04、使用信号 | M1–M4 完成后 |
| S10 | E03 对照组：把健康 App 截图和餐食照片直接贴给聊天 AI，与 Mika 周报比较 | E03 | 第二周 |
| S11 | E04 条件 D | E04 | T09 完成后 |
| S12 | 网页离线队列（Service Worker） | E03 | 已经有 HTTPS（见 4.1） |

### 3.3 NOT IN V0

- 任何平台的 Flutter 客户端，以及原生 iOS/Android App。
- 构建或审计 Thoth、Row-Bot、DSH、DSH Go。
- Agent 任务执行（R07）。
- 跨设备同步协议、配对、设备撤销。
- Intent Engine、知识图谱、Dream Cycle、多 Agent。
- 连续 24 小时录音、说话人分离、声纹。
- 基于 IMU 的行为识别。
- 自动营养计算（V0 只做带区间的估算）。
- 采购或定制任何硬件。
- 自研 Mika Vault。
- Home Assistant、屏幕采集。
- 超过一个平台的历史导入。

---

## 4. V0 技术基线（Round 02 缺失）

### 4.1 技术栈

| 层 | 选择 | 理由 | 回退 |
|---|---|---|---|
| 语言与环境 | Python 3.12 + uv | Apple Health、FIT、音频、统计都有现成库；全部用一种语言 | — |
| 服务 | FastAPI 单进程，launchd 常驻，只绑定 127.0.0.1 | 实现 13 号 API 的子集；V0.1 可以直接当后端用 | — |
| 存储 | SQLite 单文件（WAL 模式） | 唯一事实源 | — |
| 记录界面 | Jinja2 服务端渲染 + HTMX，不需要前端构建链 | iPhone Safari 可用；Codex 容易维护 | iOS 快捷指令 |
| 浏览与检索 | Datasette，只读挂载（不装写入插件） | 成熟，浏览、筛选、全文检索不用自己开发【记忆】 | 自写简单页面 |
| 外网访问 | `tailscale serve`，在私网内提供 HTTPS | 网页离线缓存（Service Worker）必须走 HTTPS；在 iPhone 上用自签证书很麻烦 | 国内网络下 Tailscale 可用性未核实【推测：控制面可能不稳定】。备选 ZeroTier、自建 Headscale；或者只用局域网，外出时用快捷指令写本地文件，回家后批量上传 |
| ASR | sherpa-onnx + SenseVoice-Small + Silero VAD | 中文效果好，CPU 就能跑【文档声明】 | whisper.cpp（必须先过 VAD，防止静音段产生幻觉）；需要说话人分离时用 FunASR【记忆】 |
| 中文分词 | jieba 预分词后存入 FTS5（unicode61 分词器） | FTS5 默认分词器会把一整串连续汉字当成一个词，中文直接搜不到【记忆】 | FTS5 trigram（SQLite 3.34+）；两个字的词改用 LIKE |
| 统计 | pandas | — | — |
| 云端模型 | BYOK，只用一家供应商的 API（U2） | 评测需要固定模型和参数 | 手动粘贴 |
| 密钥 | macOS 钥匙串（Python keyring 库） | 密钥不进仓库，也不进数据目录 | — |
| 备份 | restic 加密备份到外置盘 | — | — |

### 4.2 进程与访问边界

```text
iPhone Safari / 快捷指令 ──HTTPS（私网）──> tailscale serve ──> FastAPI（127.0.0.1:8787）──> SQLite + evidence/
Mac：Datasette（127.0.0.1:8001，只读）──> SQLite
导入命令（mika import <source> <file>）──> inbox/ ──> SQLite + evidence/
导出命令（mika export <task>）──> exports/outbox/<export_id>/ + egress_log ──>（用户确认）──> 云端 API
Codex 开发：只接触仓库和 fixtures/，不访问 ~/MikaData
```

### 4.3 数据目录（放在仓库之外）

```text
~/MikaData/                      # 必须开启 FileVault；不放进 iCloud 同步目录
  db/mika.sqlite
  evidence/<sha256 前 2 位>/<sha256>.<ext>      # 内容寻址，天然去重
  inbox/health/                  # export.zip
  inbox/fit/
  inbox/audio/self_only/         # 只有本人声音
  inbox/audio/all_consented/     # 在场的人都已同意
  inbox/audio/solo_env/          # 独处环境
  inbox/audio/night_private/     # 卧室夜间
  inbox/chat_history/
  exports/outbox/<export_id>/    # 唯一可以外发的位置，每个包附 manifest.json
  lab/                           # 预登记、每日参考记录、评分、报告（含个人信息，所以放在这里）
  logs/
```

仓库里只放代码、`fixtures/`（合成数据）和 `lab_templates/`。

### 4.4 API（13 号的子集，V0 实现）

| 方法 | 路径 | 用途 |
|---|---|---|
| POST | `/v1/events/batch` | 主动记录和快捷指令写入；客户端生成 ULID 作为幂等键 |
| POST | `/v1/evidence` | 上传照片，返回 evidence_id（按 sha256 去重） |
| POST | `/v1/events/{event_id}/revisions` | 纠错，追加一条修订 |
| DELETE | `/v1/events/{event_id}?purge=true` | 写墓碑；带 purge 时同时删除只被这条事件引用的证据文件 |
| POST | `/v1/coverage` | 标记"今天饮水已记全"、隐私暂停等（13 号之外的新增接口） |
| GET | `/v1/timeline?date=YYYY-MM-DD` | 当天事件（只取当前修订） |
| GET | `/v1/stats/daily?date=YYYY-MM-DD` | 当日统计，包含分子和覆盖状态（新增接口） |

认证方式：只在私网内可访问，再加一个静态 Bearer token（存在快捷指令和网页本地存储里）。不暴露到公网。

---

## 5. 任务与验收矩阵

**估算假设：**
- "编码"指 Codex 辅助下用户投入的有效工时，含审查、调试和真机试用，误差 ±50%。
- "用户"指在设备上导出、安装、记录、标注的时间，单独计算。
- 日历时间：生活记录从 D1 开始，不等编码完成。

### 5.1 任务表（MUST）

| ID | 执行者 | 前置 | 动作 | 输入 | 输出 | 验收测试 | 失败回退 | 编码 h | 用户 h |
|---|---|---|---|---|---|---|---|---|---|
| T00 | 用户 | — | 预登记：选定 Life Lab；写问题集 Q-L（15 题，其中跨来源至少 5 题）、Q-A（8 题）、Q-M（20 题）及参考答案；准备每日参考记录模板 | — | `~/MikaData/lab/preregistration.md`，sha256 记入 git 提交信息 | 在 T09/T10 第一次运行之前完成提交 | 无。阻塞评测，不阻塞开发 | 0 | 3 |
| T01 | 用户 | — | 零代码记录启动：餐食拍照（存相册"Mika"）、备忘录记饮水/如厕/体重、录第 1 个采样日 | — | 原始照片、备忘录、m4a | D1 当天就有记录 | — | 0 | 每天 0.5 |
| T02 | Codex | — | 仓库骨架、契约 v1（pydantic + JSON Schema）、迁移、fixtures、测试 | 第 6 章 | `mika/core/`、`migrations/`、`schemas/`、`tests/` | pytest 覆盖：重复导入行数不变；纠错生成第 2 版修订；删除生成墓碑；没有饮水事件的日统计返回"未知"而不是 0；非法 payload 被 kind 校验拒绝 | — | 8–12 | 1 |
| T03 | Codex | T02 | FastAPI 服务 + 记录网页，覆盖：餐食前后照片按 meal_id 配对、份量档、饮水快捷按钮、如厕类型、体重、训练、精力/食欲 1–5 分、症状、自由记录、从相册按 EXIF 时间批量补传；每条记录埋点统计耗时；launchd 配置 | T02 | `mika/web/`、launchd plist | iPhone Safari 上每一类各录 1 条；同一 ULID 重复提交只入库一次；照片按 sha256 去重并提取 EXIF 时间；编辑生成修订；补传的照片时间对应拍摄时间而不是上传时间 | 快捷指令 + 备忘录，之后用脚本导入 | 10–14 | 1.5 |
| T04 | 用户 + Codex | T03 | 用 `tailscale serve` 配 HTTPS；制作快捷指令（饮水 250ml、如厕类型、上传语音笔记），绑定到"轻点背面"或操作按钮 | T03 | `docs/shortcuts.md` | 用蜂窝网络在外面能成功记录；快捷指令 3 秒内完成写入 | 只用局域网；外出时快捷指令追加写入本地文件，回家后批量上传 | 1–2 | 1 |
| T05 | Codex | T02 | Apple Health 导入：流式解析 export.xml，只取选定类型（步数、心率、HRV、睡眠、体重、体能训练、活动能量）。高频类型写入 series 表。输出来源 × 类型清单 | export.zip（用户导出） | `mika/importers/apple_health.py`、`reports/health_sources.md` | 每种类型的记录数与同一文件的 XPath 计数一致；重复导入新增为 0；抽查 10 条，时间与 Health App 显示一致；清单列出 sourceName 含 COROS 的所有类型 | 用 healthkit-to-sqlite 做 1 小时对比 spike；两者都失败就只导入体重、睡眠、训练三类 | 5–8 | 0.5 |
| T06 | 用户 + Codex | T05 | 核查高驰数据：如果 T05 的清单缺睡眠或训练细节，执行 S1，用 fitdecode 解析 FIT。与 Health 里的训练按开始时间 ±60 秒、运动类型相同来关联 | .fit 文件 | `mika/importers/fit.py` | 同一次训练只出现 1 个事件、挂 2 条证据；重复导入 FIT 能通过 event_aliases 找到已有事件 | 只用 Health 数据；如果睡眠缺失，在记录网页加"入睡/起床"手动项 | 0–5 | 0.5 |
| T07 | Codex | T02、T05 | 配置 Datasette：canned queries（当日时间线、每日统计含覆盖状态、跨来源视图），建中文全文索引 | — | `datasette/` | fixture 日的时间线顺序正确（包含跨时区样例）；能搜到"增重"这类两个字的词；没有饮水记录的日子显示"未记录" | 自写简单页面 | 3–5 | 0.5 |
| T08 | Codex | T02 | 音频：只接收 inbox 四个同意依据目录里的文件，其他位置的文件拒收并记日志；证据入库（sha256，起始时间取文件元数据）；VAD + SenseVoice 批处理；转写段事件带音频偏移；CER 抽样工具 | m4a（AirDrop、数据线，或经 iCloud，见 U4） | `mika/importers/audio.py`、`tools/cer_check.py` | 10 分钟的 fixture 音频：分段时间单调递增，并与文件起点对齐；同一文件重放不产生重复；目录外文件被拒收并有日志；CER 工具能按场景输出 CER | whisper.cpp；两者都跑不通，E02 改为人工听取并计分 | 6–10 | 2（标注） |
| T09 | Codex | T02、T00 | 聊天历史：读取导出 → 按 current_node 回溯展开成线性对话 → 每个会话存一个 Markdown（frontmatter 包含 id、标题、时间、模型、丢弃的分支数）→ 密钥脱敏 → jieba 分词后建 FTS5 → A/B/C 评测脚本（固定模型、温度 0，记录 prompt、输出和 token） | conversations.json | `mika/importers/chat_history.py`、`tools/eval_memory.py`、`~/MikaData/lab/eval_runs/*.jsonl` | 含分支的 fixture 能正确展开；两个字的中文词可检索；fixture 里植入的假密钥在索引和外发内容中都不出现；每次运行生成 jsonl；B 条件外发的只有检索片段，并写入 egress_log | 没有 API 时，用同一提示词在聊天 App 里手动执行，并记录结果 | 6–10 | 3（评分） |
| T10 | Codex | T03、T05、T07 | 周度导出包：日聚合 CSV（含分母和覆盖状态）、餐食列表、备注（按隐私级别过滤），附 manifest；pandas 统计（7 日移动平均体重、摄入代理、训练负荷、睡眠）；用固定模板请求云端解读，要求每条洞察都引用日期或事件 ID；提供洞察评分页面 | — | `mika/export/`、`tools/weekly_report.py` | 金丝雀测试：在 fixture 的 L3 字段里植入随机标记串，它在导出包和日志里出现 0 次；洞察引用的事件 ID 全部真实存在（校验器检查）；manifest 哈希一致 | 手动把导出包粘贴给聊天 AI | 6–8 | 每周 1 |
| T11 | Codex + 用户 | T02 | 隐私基线：数据目录在仓库外；.gitignore + pre-commit 钩子拒绝数据路径和金丝雀串；确认 FileVault 开启；restic 备份与恢复演练；删除传播（事件、证据文件、FTS）；除导出模块外禁止联网 | — | `tests/test_privacy.py`、`docs/privacy_v0.md` | 删除一条餐食后：照片文件不存在、FTS 搜不到、新导出包里没有；restic 恢复后的 fixture 库校验和一致；断网时导入、检索、统计的测试全部通过 | — | 3–5 | 0.5 |
| T12 | 用户 | T01 | 每天花 3–5 分钟写参考记录；每周末给洞察评分 | — | `~/MikaData/lab/daily_reference/` | 14 天里至少 12 天有记录 | 缺失的日子在报告中排除 | 0 | 每天 0.1 |
| T13 | Codex | 全部 | V0 报告：从日志和评分自动计算第 8 章的指标，生成报告 | — | `tools/v0_report.py`、`~/MikaData/lab/V0_REPORT.md` | 用 fixture 日志计算的结果与手算一致 | 手工汇总 | 3–4 | 2 |

**MUST 合计：编码约 51–83 小时，用户约 15–20 小时（不含每天的记录时间）。**

**编码时间紧张时的优先顺序：** T02 → T03 → T05 → T11 → T10（E01/E03 的主干，约 32–47 小时）。T08 和 T09 可以晚一些再做，因为原始数据都已保留，到时直接处理存量。

### 5.2 SHOULD 任务（简表）

| ID | 对应 | 编码 h | 关键验收 |
|---|---|---|---|
| T14 | S2 位置 | 4–6 | 测试日的 3 个已知地点都被识别为停留点；坐标精确值属于 L2，导出时只给地点标签 |
| T15 | S3 ActivityWatch | 2–4 | 排除名单里的应用（密码管理器、银行、无痕窗口）从不入库；重复拉取保持幂等 |
| T16 | S9 MCP | 3–4 | 3 个只读工具：`search_events`、`daily_summary`、`search_memory`；隐私级别过滤在工具代码里强制执行 |
| T17 | S5 Aurboda | ≤2 | 见 7.2 |
| T18 | S4 夜间声音 | 1–2 | 导出事件能够导入；抽 20 个检测结果人工标注，按类别报告精确率 |
| T19 | S12 离线队列 | 2–4 | 飞行模式下记 3 条，恢复网络后恰好入库 3 条；页面显示待上传条数 |

### 5.3 依赖图

```mermaid
flowchart LR
  T00 --> T09
  T00 --> T13
  T02 --> T03 --> T04
  T02 --> T05 --> T06
  T02 --> T07
  T05 --> T07
  T02 --> T08
  T02 --> T09
  T02 --> T11
  T03 --> T10
  T05 --> T10
  T07 --> T10
  T08 --> T13
  T09 --> T13
  T10 --> T13
  T12 --> T13
```

### 5.4 日历（生活记录与开发并行）

| 日 | 用户（生活记录） | Codex（开发） |
|---|---|---|
| D0 | T00 预登记（最晚 D2，但必须早于任何评测运行）；E04-0 预检 | 环境：uv、仓库骨架 |
| D1 | T01 零代码记录开始；采样日 1 录音；E02-0 预检 | T02 |
| D2–D3 | 继续零代码记录 | T03。网页能用就切换过去，并按 EXIF 时间补传 D1–D2 的照片 |
| D3–D4 | 导出 Apple Health；用网页记录 | T04、T05、T11 |
| D5–D6 | 采样日 2 | T07、T06（按需）、T08，并补跑 D1 的音频 |
| D7 | 给第一份周报评分；标注 E02 | T10 生成第一份周报 |
| D8–D10 | 记录；E04 评分 | T09；SHOULD 项 |
| D11–D13 | 采样日 3；记录 | 修复问题；T13 |
| D14 及以后 | 复盘 | 生成报告 |

编码进度落后时，日历照常推进：T08、T09、T10 处理存量数据。D14 复盘要等 MUST 全部完成后再做。

---

## 6. 唯一事件契约提案 v1

### 6.1 设计原则

- **事件**是有起止的"一件事"，比如一餐、一次训练、一段睡眠、一段转写。**高频测量**（心率、逐分钟步数、定位点）放进 series 表，事件通过聚合来引用它们。
- 事件级的 `status` 回答"这件事是否发生"；属性级的 `q` 回答"这个值有多可靠"。
- 缺失不等于 0：任何统计都必须同时查询 `coverage`。
- 修订只追加、不覆盖；删除先写墓碑，再按策略清除证据。
- `event_id` 是逻辑身份，跨修订保持不变。

### 6.2 DDL（SQLite）

```sql
CREATE TABLE events (
  event_id         TEXT    NOT NULL,              -- 逻辑 ID，跨修订不变
  revision         INTEGER NOT NULL,              -- 从 1 开始
  schema_version   INTEGER NOT NULL DEFAULT 1,
  kind             TEXT    NOT NULL,              -- 见 6.6 kind 注册表
  start_utc        TEXT    NOT NULL,              -- ISO 8601，UTC，毫秒精度，以 Z 结尾
  end_utc          TEXT,                          -- NULL 表示瞬时事件
  tz               TEXT    NOT NULL,              -- IANA 时区；只知道偏移时存 '+08:00'
  local_date       TEXT    NOT NULL,              -- 归属的本地日期 YYYY-MM-DD，规则见 6.4
  source           TEXT    NOT NULL,              -- 例：mika_capture, apple_health, coros_fit, asr_sensevoice
  source_record_id TEXT,                          -- 来源内部的标识；没有就 NULL
  capture_mode     TEXT    NOT NULL CHECK (capture_mode IN ('passive','active','derived')),
  status           TEXT    NOT NULL CHECK (status IN ('observed','confirmed','inferred')),
  payload          TEXT    NOT NULL CHECK (json_valid(payload)),
  privacy_level    TEXT    NOT NULL CHECK (privacy_level IN ('L1','L2','L3')),
  derived_from     TEXT    CHECK (derived_from IS NULL OR json_valid(derived_from)),
  model_version    TEXT,                          -- status='inferred' 或 capture_mode='derived' 时必填（应用层校验）
  is_deleted       INTEGER NOT NULL DEFAULT 0,    -- 墓碑
  revised_by       TEXT    NOT NULL DEFAULT 'importer' CHECK (revised_by IN ('importer','user','system')),
  import_batch_id  TEXT,
  created_utc      TEXT    NOT NULL,
  PRIMARY KEY (event_id, revision)
);
CREATE INDEX idx_events_start ON events(start_utc);
CREATE INDEX idx_events_kind_date ON events(kind, local_date);

CREATE VIEW events_current AS
SELECT e.* FROM events e
JOIN (SELECT event_id, MAX(revision) AS rev FROM events GROUP BY event_id) m
  ON e.event_id = m.event_id AND e.revision = m.rev
WHERE e.is_deleted = 0;

-- 跨来源合并：例如同一次训练的 FIT 文件重复导入时，能找回已有事件
CREATE TABLE event_aliases (
  alias_id  TEXT PRIMARY KEY,                     -- 例：fit:<sha1>
  event_id  TEXT NOT NULL
);

-- 高频时间序列：不进 events，也不进时间线
CREATE TABLE series (
  series_key      TEXT NOT NULL,                  -- hr | hrv | steps | location | active_energy
  source          TEXT NOT NULL,
  t_utc           TEXT NOT NULL,
  t_end_utc       TEXT,
  value           REAL,
  unit            TEXT,
  payload         TEXT CHECK (payload IS NULL OR json_valid(payload)),  -- 例：位置 {lat, lon, acc}
  q               TEXT NOT NULL CHECK (q IN ('measured','estimated')),
  privacy_level   TEXT NOT NULL,
  import_batch_id TEXT,
  PRIMARY KEY (series_key, source, t_utc)
);

CREATE TABLE evidence (
  evidence_id     TEXT PRIMARY KEY,               -- 等于 sha256，内容寻址
  rel_path        TEXT NOT NULL,                  -- 相对于 ~/MikaData
  mime            TEXT NOT NULL,
  bytes           INTEGER NOT NULL,
  start_utc       TEXT,                           -- 拍摄时间或音频开始时间
  end_utc         TEXT,
  clock_source    TEXT,                           -- exif | exif_no_offset | file_metadata | filename | received
  source          TEXT NOT NULL,
  privacy_level   TEXT NOT NULL,
  consent_basis   TEXT CHECK (consent_basis IS NULL OR consent_basis IN ('self_only','all_consented','solo_env','night_private')),
  retention_until TEXT,
  created_utc     TEXT NOT NULL
);
-- 音频证据的 consent_basis 必填（应用层校验 + 测试）

CREATE TABLE event_evidence (
  event_id        TEXT NOT NULL,
  evidence_id     TEXT NOT NULL REFERENCES evidence(evidence_id),
  role            TEXT NOT NULL,                  -- photo_before | photo_after | audio | source_file
  offset_start_ms INTEGER,
  offset_end_ms   INTEGER
);
-- SQLite 主键里的 NULL 互不相等，所以用表达式唯一索引代替主键
CREATE UNIQUE INDEX ux_event_evidence
  ON event_evidence(event_id, evidence_id, role, IFNULL(offset_start_ms, -1));

CREATE TABLE coverage (
  coverage_id TEXT PRIMARY KEY,
  scope       TEXT NOT NULL,                      -- capture.water | capture.meal | capture.toilet | audio | apple_health ...
  start_utc   TEXT NOT NULL,
  end_utc     TEXT NOT NULL,
  state       TEXT NOT NULL CHECK (state IN ('complete','active','paused','gap')),
  reason      TEXT,
  created_utc TEXT NOT NULL
);

CREATE TABLE memory_docs (                        -- 历史 AI 对话：不是生活事件，不进时间线
  doc_id          TEXT PRIMARY KEY,               -- chat:<platform>:<message_id>
  platform        TEXT NOT NULL,
  conversation_id TEXT NOT NULL,
  role            TEXT NOT NULL CHECK (role IN ('user','assistant','system','tool')),
  created_utc     TEXT,
  title           TEXT,
  rel_path        TEXT NOT NULL,                  -- 对应的 Markdown 文件
  privacy_level   TEXT NOT NULL DEFAULT 'L2',
  import_batch_id TEXT
);

-- body_seg 是 jieba 分词后用空格连接的文本；查询词同样先分词
CREATE VIRTUAL TABLE text_fts USING fts5(
  doc_ref UNINDEXED,                              -- event_id 或 doc_id
  doc_type UNINDEXED,                             -- transcript | note | chat
  body_seg,
  tokenize = 'unicode61'
);

CREATE TABLE import_batches (
  batch_id          TEXT PRIMARY KEY,
  source            TEXT NOT NULL,
  input_sha256      TEXT NOT NULL,
  started_utc       TEXT NOT NULL,
  finished_utc      TEXT,
  seen              INTEGER,
  inserted          INTEGER,
  skipped_duplicate INTEGER,
  failed            INTEGER,
  errors            TEXT CHECK (errors IS NULL OR json_valid(errors))
);

CREATE TABLE egress_log (
  export_id         TEXT PRIMARY KEY,
  task              TEXT NOT NULL,                -- weekly_report | eval_memory | ...
  created_utc       TEXT NOT NULL,
  destination       TEXT NOT NULL,                -- 供应商/模型，或 manual
  max_privacy_level TEXT NOT NULL,
  event_count       INTEGER,
  files             TEXT NOT NULL CHECK (json_valid(files)),  -- [{path, sha256, bytes}]
  approved_by_user  INTEGER NOT NULL DEFAULT 0
);
```

### 6.3 字段在 V0 是否必需

| 字段 | V0 | 说明 |
|---|---|---|
| event_id、revision、kind、start_utc、tz、local_date、source、capture_mode、status、payload、privacy_level、is_deleted、created_utc、schema_version | 必需 | — |
| end_utc | 必需（可以为 NULL） | NULL 表示瞬时事件 |
| source_record_id | 来源有就必须填 | 用于去重和追溯 |
| model_version、derived_from | 推断或派生事件必需 | — |
| import_batch_id | 导入的事件必需 | 主动记录可以为空 |
| revised_by | 必需 | — |
| device_id | **保留，V0 不实现** | 13 号字段；V0.1 多设备时启用 |
| sync_state、received_at | **保留，V0 不实现** | 改用 created_utc |
| missing_fields | **取消** | 改用 payload 里 `q = 'unknown'` 的字段 |
| confidence 数值 | **取消** | 未经校准的数值置信度没有意义；用 q + method 表示 |

### 6.4 时间语义

- 一律存 UTC，毫秒精度。`tz` 记录捕获时所在的时区。
- `local_date` 的归属规则：
  - 默认取 start_utc 换算到 tz 后的日期。
  - `sleep.session` 取 end_utc 的本地日期，即睡醒的那一天。
  - 跨午夜的训练归开始那天。
- Apple Health 导出的时间带偏移（如 `+0800`），但没有 IANA 时区名，所以 tz 存 `+08:00`。
- 照片时间优先用 EXIF 的 DateTimeOriginal + OffsetTimeOriginal。没有偏移时，按用户默认时区计算，并把 clock_source 记为 `exif_no_offset`。
- 音频起点取文件元数据里的时间，并记录 clock_source。V0 不做设备时钟偏差校正，留到 V0.1。
- 对齐容差：设备记录 ±60 秒，主动记录 ±5 分钟。

### 6.5 值质量 q 与"未知"

payload 里每个值都用统一结构：

```json
{"v": 250, "unit": "ml", "q": "confirmed"}
{"v": null, "q": "unknown"}
{"lo": 650, "hi": 900, "unit": "kcal", "q": "estimated", "method": "llm_photo_v1"}
```

- `q` 的取值：`measured`（设备测量）、`confirmed`（用户确认）、`estimated`（模型或用户估算）、`unknown`。
- `q = 'unknown'` 时 `v` 必须是 null，**禁止写 0**。
- `estimated` 必须带 `method`。数值估算要给出 lo/hi 区间。
- 日统计的输出结构：

```json
{"metric": "water.intake", "recorded_sum": 1250, "unit": "ml", "coverage": "partial"}
```

  coverage 有三种取值，界面按对应文案显示：

| coverage | 含义 | 界面显示 |
|---|---|---|
| `complete` | 当天有用户的"已记全"声明 | "饮水 1250 ml" |
| `partial` | 有记录，但没有"已记全"声明 | "已记录 ≥1250 ml" |
| `none` | 没有任何记录，也没有覆盖信息 | "未知" |

### 6.6 kind 注册表（V0）

| kind | capture_mode | 默认隐私 | payload 必填 / 可选 | 来源 |
|---|---|---|---|---|
| meal | active | L1 | 必填：meal_slot（早/午/晚/加餐）、portion（S/M/L，confirmed）。可选：items（estimated）、kcal（estimated 区间）、meal_id 配对照片 | mika_capture |
| water.intake | active | L1 | 必填：volume（confirmed）。可选：drink | mika_capture、shortcut |
| toilet | active | L2 | 必填：type（stool/urine/both/unknown）。可选：bristol（1–7）、feeling | mika_capture、shortcut |
| body.weight | active 或 passive | L1 | 必填：weight（kg，measured/confirmed）、condition（晨起空腹/其他） | mika_capture、apple_health |
| workout | passive 或 active | L1 | 必填：activity、duration。可选：distance、avg_hr、energy；力量训练用 sets[]（动作、重量、次数、RPE） | apple_health、coros_fit、mika_capture |
| sleep.session | passive | L1 | 必填：end_utc 不为空。可选：stages | apple_health |
| feeling | active | L2 | energy、appetite、mood，各 1–5 分，至少填一项 | mika_capture |
| symptom | active | L2 | 必填：name、severity（1–5） | mika_capture |
| note | active | L2 | text，或者挂 audio 证据 | mika_capture |
| audio.recording | passive | L3 | duration；consent_basis 记在 evidence 上 | audio inbox |
| transcript.segment | derived | L2 | 必填：text、lang；model_version 必填；evidence 偏移必填 | asr_sensevoice |
| place.visit（SHOULD） | derived | L2 | place_label；坐标放 series | owntracks |
| app.usage（SHOULD） | passive | L2 | app、title（已过滤） | activitywatch |

### 6.7 各来源的去重键

| 来源 | event_id 生成方式 | 依据 |
|---|---|---|
| mika_capture、shortcut | 客户端生成 ULID（离线重试时保持幂等） | — |
| apple_health 记录 | `ah:` + sha1(type, sourceName, startDate, endDate, value, unit) | export.xml 的记录没有 UUID【记忆】 |
| apple_health 训练 | `ahw:` + sha1(workoutActivityType, sourceName, startDate, endDate) | 同上 |
| coros_fit | 别名 `fit:` + sha1(file_id.serial_number, file_id.time_created)，写入 event_aliases；匹配到 Health 训练时，在该事件上追加修订并挂 FIT 证据，否则新建事件 | FIT 的 file_id 字段【记忆】 |
| audio.recording | `aud:` + evidence sha256 | — |
| transcript.segment | `trs:` + sha256 + offset_start_ms + model_version | — |
| memory_docs | `chat:` + platform + message_id | — |
| series | 主键 (series_key, source, t_utc) | — |
| Health Auto Export（S6） | HealthKit 提供 UUID，但要与手动导出的自然键做映射；切换数据源时需要一次映射迁移 | 【推测】 |

### 6.8 隐私级别（V0）

| 级别 | 内容 | 默认外发规则 |
|---|---|---|
| L1 | 餐次、饮水、体重、训练、步数、睡眠时长 | 周报可以包含 |
| L2 | 如厕、症状、心情、转写文本、精确位置、窗口标题、聊天历史原文 | 周报只给聚合结果（如每日如厕次数和类型）；自由文本必须在单次导出时显式加 `--allow-l2`，并写入 egress_log |
| L3 | 原始音频、身体照片 | 永不外发 |
| L4 | 凭证 | 不入库。导入器检测到疑似密钥或密码格式就脱敏为 `[REDACTED]` 并记日志 |

### 6.9 版本与迁移

- 每行带 `schema_version`。迁移是按编号排列的 SQL 文件，已经执行过的迁移禁止修改。每次升级都要用 fixture 库跑一遍迁移测试。
- 旧字段映射（archive 里的文件不再新增数据，只能按下表迁移）：

| 旧字段（出处） | v1 |
|---|---|
| occurred_at_utc（V0.1 任务书） | start_utc，end_utc = NULL |
| type（B03） | kind |
| value + unit（B03） | payload.<字段>.v / .unit |
| privacy_scope（B03） | privacy_level |
| event_type（专题02） | kind |
| 带偏移的 start_time/end_time（专题02） | start_utc/end_utc + tz |
| consent_scope（专题02） | evidence.consent_basis |
| confidence（专题02） | payload.<字段>.q + method，不保留数值 |
| sync_status / sync_state（多处） | 保留，V0 不实现 |
| received_at（13 号） | created_utc |
| missing_fields（13 号） | payload 中 q = 'unknown' 的字段 |
| capture_mode 的 guided / connected（B04） | V0 只用 passive/active/derived：guided 归为 active，connected 归为 passive |

### 6.10 示例（合成数据）

```json
{"event_id":"01JF3Q9X7K2M8N4P6R0S2T4V6W","revision":1,"schema_version":1,"kind":"meal",
 "start_utc":"2026-12-08T04:12:00.000Z","end_utc":"2026-12-08T04:35:00.000Z","tz":"Asia/Shanghai","local_date":"2026-12-08",
 "source":"mika_capture","source_record_id":null,"capture_mode":"active","status":"confirmed",
 "payload":{"meal_slot":{"v":"lunch","q":"confirmed"},"portion":{"v":"L","q":"confirmed"},
            "items":{"v":["米饭","红烧牛肉","青菜"],"q":"estimated","method":"llm_photo_v1"},
            "kcal":{"lo":750,"hi":1050,"unit":"kcal","q":"estimated","method":"llm_photo_v1"}},
 "privacy_level":"L1","derived_from":null,"model_version":"llm_photo_v1","is_deleted":0,"revised_by":"user",
 "import_batch_id":null,"created_utc":"2026-12-08T04:36:10.000Z"}
```

```json
{"event_id":"trs:9f2c…:184000:sensevoice-small-2024","revision":1,"kind":"transcript.segment",
 "start_utc":"2026-12-08T06:03:04.000Z","end_utc":"2026-12-08T06:03:19.500Z","tz":"Asia/Shanghai","local_date":"2026-12-08",
 "source":"asr_sensevoice","capture_mode":"derived","status":"inferred",
 "payload":{"text":{"v":"下周开始把训练改到早上","q":"estimated","method":"sensevoice-small"},"lang":{"v":"zh","q":"estimated"}},
 "privacy_level":"L2","model_version":"sensevoice-small-2024"}
```

这条事件在 event_evidence 中的对应行：`(event_id, evidence_id=9f2c…, role='audio', offset_start_ms=184000, offset_end_ms=199500)`。

```json
{"coverage_id":"01JF3R…","scope":"capture.water","start_utc":"2026-12-07T16:00:00.000Z","end_utc":"2026-12-08T16:00:00.000Z","state":"complete","reason":"user_attested"}
```

---

## 7. 复用选择与切换门槛

### 7.1 组件表

| 组件 | V0 角色 | 证据等级 | 切换或放弃门槛 |
|---|---|---|---|
| SQLite | 唯一事实源 | 【记忆】成熟 | — |
| Aurboda | 解析器备选，只做限时 spike | 【文档声明】B03：AGPL-3.0、PostgreSQL、REST、MCP，支持 FIT、Apple Health、ActivityWatch、OwnTracks 导入 | 见 7.2 |
| healthkit-to-sqlite | 作为自写 Apple Health 解析器的对照 | 【记忆】Apache-2.0；维护状态未核实 | 1 小时 spike；表结构不合适就只作参考 |
| Datasette | 只读浏览和检索 | 【记忆】Apache-2.0，成熟 | 中文检索体验差时，自写搜索页 |
| sherpa-onnx + SenseVoice | ASR 首选 | 【文档声明】Apache-2.0；模型权重许可另查 | 3 小时内在 Mac 上跑不通官方示例，就换 whisper.cpp |
| whisper.cpp | ASR 回退 | 【记忆】MIT | 必须先过 VAD |
| FunASR | 需要说话人分离时再用 | 【记忆】 | 不进 V0 MUST |
| jieba | 中文分词 | 【记忆】MIT | 回退到 trigram + LIKE |
| Sleep Secret | S4，原样使用 | 【文档声明】GPL-3.0；作者自测单晚 6.5 小时耗电 9%；不保存整夜原始音频 | 不改代码，只用它的导出 |
| OwnTracks iOS | S2 | 【文档声明】【记忆】HTTP 模式可以发到自有端点 | 后台上报不稳定就放弃位置 |
| ActivityWatch | S3 | 【文档声明】默认只监听 localhost，没有认证 | — |
| Health Auto Export | S6 | 【记忆】iOS 付费 App，能定时用 REST 推送；价格和国区可用性未核实 | 继续手动导出 |
| Tailscale | 外网 HTTPS | 【记忆】`tailscale serve` 能提供 HTTPS；国内可用性【推测：不稳定】 | ZeroTier、自建 Headscale，或只用局域网 |
| MCP Python SDK | S9 | 【记忆】 | — |
| wger | **不采用**，仅参考 | 【记忆】AGPL 开源的健身、营养、体重管理系统，可自托管 | 营养库以西方食材为主，而且会多一个服务。如果用户已经在用能导出 CSV 的训练 App，直接导入 |
| Khoj / AnythingLLM | **不采用** | 【记忆】现成的个人 RAG | 检索过程不透明，不利于 E04 的对照实验；可以作为 V0.1 候选 |
| Thoth、Row-Bot、DSH、DSH Go | NOT IN V0 | 【文档声明】 | V0.1 之后视需求再评估 |

**原则：一个用途只用一个组件。** 不长期同时运行 Aurboda 和自建存储；除了 spike 期间，不同时运行两套 ASR。

### 7.2 Aurboda 与 SQLite 的切换门槛

- **Spike 范围（限时 2 小时）：** 安装 → 导入 export.zip → 通过 REST 查询到体重和训练记录 → 导出。
- **超过 2 小时没完成：** 放弃 Aurboda，用自写解析器。
- **成功的情况下：** 比较它和自写解析器（T05）的输出。只有它能解析出 T05 解析不了、而且 Life Lab 用得上的字段时，才保留它作为导入前置步骤：在 Aurboda 里解析 → 通过 REST 读取 → 映射成契约 v1 写入 SQLite。时间线和统计永远不直接读 Aurboda。
- **不允许的做法：** 把 Aurboda 当作主动记录、照片证据或修订的存储。

---

## 8. 验收与 V0.1 进入门槛

### 8.1 各实验的指标

| 实验 | 指标 | 样本 | 记录方式 | 通过线（建议） | 未通过时的动作 |
|---|---|---|---|---|---|
| E01 | 导入正确性：每种类型计数一致、重复导入新增为 0 | 全部来源 | pytest + import_batches | 100% | 先修复，再做后续 |
| E01 | 时间对齐 | 跨来源抽样 20 条 | 人工对照来源 App | 20 条全部在 ±60 秒内 | 修复时区处理 |
| E01 | 参考事件覆盖率 | 7 天的每日参考记录（约 40–60 条），每条标注"应由哪个来源捕获" | `lab/daily_reference/` | 可捕获的事件中至少 90% 出现在时间线里 | 列出未覆盖的原因：来源缺失、导入错误或用户漏记 |
| E01 | Q-L 问答（其中跨来源至少 5 题） | 15 题 | eval_runs | 总体至少 11/15 正确；跨来源子集单独报告 | 分析出错原因 |
| E02 | CER | 3 个场景 × 10 段 | cer_check | 本人语音笔记 ≤10%；近距离对话 ≤20%；口袋只报告不设线 | 换 ASR，或放弃该场景 |
| E02 | 音频独有的有价值条目 | 3 个采样日 | e02_scoring.csv | 平均每个采样日至少 3 条，且用户判断其中至少 1 条"丢了会可惜" | 低于每天 1 条：V0.1 不做连续音频，只保留语音笔记 |
| E02 | 处理成本 | 全部音频 | 日志 | 只报告：每小时音频的处理耗时、存储量、用户标注时间 | — |
| E02 | Q-A 问答 | 8 题 | eval_runs | 只报告 | — |
| E03 | 依从性 | 14 天 | events | 主餐至少记录 70%（42 餐中至少 30 餐）；体重至少记录 10/14 天 | 说明记录负担太重，V0.1 的第一项任务改为降低记录成本 |
| E03 | 记录负担 | 全部条目 | 埋点 | 报告中位数和最差的一天；用户主观上可以接受（是/否） | — |
| E03 | 洞察质量 | 2 份周报 | 洞察评分 | 至少 2 条被评为"有价值"，并且至少 1 条带来实际的行为或决策改变；"判断错误"不超过 25% | 修改分析模板。如果 S10 对照组同样好，记为"差异化不成立" |
| E04 | 正确性 | 20 题 × A/B/C 三个条件 | eval_memory | B ≥ 28/40；B − A ≥ 12；B ≥ 0.8 × C | B 远低于 C：说明是检索问题，加上 S8 再测一次。C 和 A 差不多：说明问题集选错了 |
| E04 | 捏造与污染 | 同上 | 人工标注 | B 条件下捏造 0 题；污染不超过 2 题 | 给片段加上来源角色标注（用户原话还是 AI 回答）后重测 |
| E04 | 引用有效性 | B 条件的全部引用 | 人工标注 | 至少 90% 的引用确实支持答案 | — |
| E04 | 竞品基线 D（SHOULD） | 同一组题 | 手工 | 报告 D 和 B 的差 | 如果 D ≥ B，V0.1 的记忆功能定位改为"可迁移、可引用"，而不是"更准确" |
| 门槛级 | 使用信号 | D8–D14 | 服务端和 Datasette 的访问日志，排除评测运行 | 用户主动发起的查询至少 5 次，且用户回答"会继续用" | 见 8.3 |

**统计说明：** 15 题、20 题、3 个采样日都是小样本，2–3 题的差异在噪声范围内。这些通过线只用来决定下一步投入，不能用来宣称效果。

### 8.2 采集覆盖

覆盖率以已授权的采集时段为分母。隐私暂停（coverage.state = paused）不计为故障；中断和缺失（gap）必须写明原因。报告里要分别列出"全天服务可用率"和"内容采集覆盖率"。

### 8.3 V0.1 进入条件与分支

| 情况 | 动作 |
|---|---|
| E01 未通过 | V0 延长 7 天修复，不进入 V0.1 |
| E01 通过，但使用信号未通过 | 停止扩展。做一次 30 分钟复盘，搞清楚"为什么不用"。可以换 Life Lab 主题或改记录方式，但不启动 Flutter |
| E01 和使用信号都通过 | 进入 V0.1，具体内容按下面几行组合 |
| E03 依从性未通过 | V0.1 第一项改为降低记录成本：原生快捷入口、语音记录、照片自动归类 |
| E02 通过 | V0.1 包含音频采集工程：比较随身录音方案、实现自动导入 |
| E02 未通过 | 音频只保留语音笔记 |
| E04 通过 | V0.1 包含多平台历史导入和记忆检索 |
| E04 未通过 | 记忆降级为手动维护的"项目档案"，不建 Context Engine |
| 无论哪种情况 | V0.1 第一项是不是 Flutter 三端，由用户决定（U9）。Agent 任务执行（R07）不早于 V0.2 |

---

## 9. 隐私与数据管理（V0 强制项）

以下每一项都有对应的测试，不依赖提示词。

| 控制 | 实现方式 | 测试 |
|---|---|---|
| 数据与代码分离 | `~/MikaData` 放在仓库之外；Codex 开发只用 fixtures | pre-commit 钩子拒绝数据路径和金丝雀串 |
| 开发代理隔离 | **必须做：** Codex 不在能读到 `~/MikaData` 的会话里执行真实数据命令。必须说明：这只是流程约束，不是技术隔离，因为以同一系统用户运行的任何进程都能读这个目录。**可选（S7）：** 数据服务用独立的 macOS 用户运行，开发账户没有读权限，这才是技术隔离 | S7：在开发账户下列出数据目录会失败 |
| 唯一外发路径 | 只有 `mika export` 生成的 outbox 包可以外发；所有云端调用都走同一个函数，并写入 egress_log；其他模块禁止联网 | 测试中替换 socket：导入、检索、统计在断网时全部通过；金丝雀测试 |
| 隐私级别过滤 | 导出函数按 privacy_level 白名单过滤；L3 永远不导出；L2 文本必须显式加 `--allow-l2` | 金丝雀测试 |
| 录音同意 | inbox 按 consent_basis 分目录，目录外的文件拒收。不在未获同意的场景录音。暂停就是停止录音，同时在 coverage 里记一条 paused | 拒收测试 |
| 密钥脱敏 | 导入聊天历史和备注时，用正则检测常见密钥和密码格式（如 `sk-`、`ghp_`、`AKIA`、私钥块、"密码："），替换为 `[REDACTED]` 并记日志 | 在 fixture 里植入假密钥，FTS 和导出中都没有命中 |
| 凭证 | 不入库。API Key 存在 macOS 钥匙串里，不写进仓库的 `.env` | 扫描仓库和数据目录，没有发现密钥 |
| 删除 | 先写墓碑，再 purge：删除证据文件和 FTS 行。已经外发的内容无法撤回，这一点要在日志中标注 | 删除传播测试 |
| 保留期 | 原始音频转写后默认保留 60 天（U11，可改）；照片永久保留 | 到期清理测试 |
| 备份 | restic 加密备份到外置盘；不进 iCloud，也不进 GitHub；做恢复演练 | 恢复后校验和一致 |
| 第三方链路 | 在 `docs/privacy_v0.md` 中列出哪些数据会经过第三方：iCloud（如果语音备忘录走 iCloud，见 U4）；高驰云（数据同步到 Health 之前）；Tailscale 控制面（只有元数据）；云端模型供应商 | 文档审查 |

---

## 10. 建议修改的文件及章节

### 10.1 文档权威顺序（写入 00 号）

1. `00_MASTER_PLAN.md`：产品阶段与权威顺序。
2. `15_CODEX_TASKBOOK.md`：**唯一执行入口**，只授权当前阶段的工作。
3. `13_DATA_SCHEMA.md`：唯一现行契约。
4. `17_VALIDATION_CHECKLIST.md`：验收标准。
5. 其他编号文件：目标态说明，不构成执行指令。
6. `archive/*`：没有执行效力。

### 10.2 逐个文件的修改

| 文件 | 具体修改 |
|---|---|
| 00 | 加入权威顺序和产品阶段 V0/V0.1/V0.2/V1.0（与文档版本号区分开）。"已确认方向"中：Thoth 改为"可选参考"，一核双形态改为"假设"，删除 Mika Vault，Flutter 三端标为"长期目标，V0.1 是否首做待用户决定" |
| 01 | 每条需求加上阶段标签。R07 改到 V0.2；R12 删除保险库，改为"外部密码管理器 + 隔离要求"；新增需求与 E01–E04 的映射列 |
| 02 | 现有架构图标为"目标态，非 V0"；新增 V0 架构（第 4 章）；写明 SQLite 是唯一事实源；写明 Aurboda 的角色 |
| 03 | 全文标为 V0.1 及以后的目标；V0 的界面 = 记录网页 + Datasette |
| 04 | 全文标为 V0.1 及以后；Thoth/DSH 改为可选候选；删除"Thoth 全量功能基准" |
| 05 | 新增 V0 感知范围表：Health、主动记录、音频采样日为 MUST；位置、ActivityWatch、夜间声音为 SHOULD |
| 06 | 字段与契约 v1 的 kind 注册表对齐；Bristol 分型设为可选；加入记录耗时埋点 |
| 07 | V0 记忆部分改写为 E04 方法（第 2.2 章）；使用 memory_docs 表；Markdown 导出目录只保留 V0 需要的子集 |
| 08 | 标为 V0.2 |
| 09 | 写入 Life Lab 001 的协议（主指标、称重协议）、周报模板、洞察反馈方式、S10 对照组 |
| 10 | "一核双形态"改为假设；写明 V0 不采购；后续由 E02 的结果决定方向 |
| 11 | 替换为 V0 隐私基线（第 9 章）；保险库改为外部密码管理器 |
| 12 | 新增"证据等级"列；新增 Datasette、healthkit-to-sqlite、FunASR、jieba、Health Auto Export、Tailscale 及其备选；从 archive 中把 Thoth 源码入口抄过来，Codex 就不必再去读 archive |
| 13 | 替换为第 6 章（契约 v1、kind 注册表、去重键、旧字段映射、示例） |
| 14 | 替换为阶段门槛（8.3）和 V0 日历（5.4） |
| 15 | 重写为 V0 任务书（5.1–5.3）；删除上游审计任务 |
| 16 | 新增决策 D15 起：SQLite 唯一事实源、采集与处理解耦、E04 四条件、Vault 删除、V0.1 按条件组合等，每条都写明原因、证据和状态 |
| 17 | 替换为第 8 章 |
| archive 下的 5 个文件 | 每个文件顶部加上：`已被现行规格取代，仅供历史研究参考；其中的任务、提示词、优先级与数据契约不再具有执行效力。` |

---

## 11. 剩余分歧与需要用户决定的事项

### 11.1 两位 AI 仍未对齐的分歧

| # | 议题 | 本方（Round 03） | Round 02 | 性质 |
|---|---|---|---|---|
| 1 | Aurboda 的角色 | SQLite 是唯一事实源；Aurboda 只做解析器 spike | Aurboda 是首选存储，SQLite 是回退 | 架构分歧 |
| 2 | E04 的实验方法 | A/B/C/D 四条件 | 有/无记忆两条件对照 | 方法分歧 |
| 3 | 夜间声音 | SHOULD | 计划在 D3 进行 | 范围分歧 |
| 4 | 位置、ActivityWatch | SHOULD | 计划在 D1/D3 进行 | 范围分歧 |
| 5 | V0.1 的定义 | 按 V0 结果条件组合 | 预设 Flutter 三端等内容 | 阶段分歧 |
| 6 | 投入比例 | 从任务估算推出 | 预设 35/30/20/15 | 计划方法分歧 |
| 7 | "音频不可回溯"的论证 | 不适用于 V0 | 适用 | 只是论证不同，**实际做法一致**（D1 起零代码采集） |

**本方新增、需要 Round 02 方确认的项目：**
- V0 技术栈（4.1）。
- series、coverage、event_aliases、memory_docs 四张表。
- jieba 中文分词。
- 密钥脱敏。
- 唯一外发路径与金丝雀测试。
- 开发代理隔离的诚实表述，以及 S7 独立 macOS 用户。
- S9 MCP 查询入口。
- S10 对照组。
- 跨来源问题集。
- 国内网络下 Tailscale 的可用性问题。
- "使用信号"作为进入 V0.1 的门槛。

### 11.2 需要用户决定

| ID | 决策 | 选项 / 本方建议 |
|---|---|---|
| U1 | Life Lab 001 的主题 | 两位 AI 都倾向"增重与运动平衡"，主指标见第 1 章第 7 条 |
| U2 | 云端模型供应商与 API Key | 用于周报解读和 E04 评测，必须固定一家 |
| U3 | E04 用哪个平台的历史 | 选历史最多、并且能导出的平台（ChatGPT 的导出方式已知）；是否允许把这些历史片段发给另一家供应商 |
| U4 | 语音备忘录怎么传到 Mac | iCloud 同步（方便，但经过苹果云）/ AirDrop 或数据线（纯本地） |
| U5 | 外网访问方案 | Tailscale（第三方控制面）/ ZeroTier / 只用局域网 |
| U6 | V0 允许录音的场景 | 本人语音笔记、独处、已获同意的交流、卧室夜间（如与他人同住，需对方同意） |
| U7 | 是否付费使用 Health Auto Export | 不付费就每周手动导出一次 |
| U8 | 每天能投入多少时间 | 记录加参考记录（建议不超过 10 分钟）；开发时间（决定日历长度） |
| U9 | V0.1 第一项是否固定为 Flutter 三端 | 本方建议按 8.3 由结果决定 |
| U10 | 是否接受用独立 macOS 用户运行数据服务（S7） | 可以得到技术隔离，代价是一些使用摩擦 |
| U11 | 原始音频保留期 | 默认 60 天 |

### 11.3 由工程实测决定（不需要用户选）

Aurboda 去留（按 7.2）、ASR 选型、FTS 分词方案、是否需要 FIT、是否加向量检索、位置工具、Service Worker 是否可行。

### 11.4 条件分支（不再询问已知设备）

- **体重：** 如果有智能体重秤并同步到 Apple Health，走 T05 导入；否则在网页手动记录。
- **训练记录：** 如果已经在用能导出 CSV 的训练 App，直接导入；否则用网页的简易表单。
- **饮食估算校准：** 如果有厨房秤，用至少 10 份称重样本校准误差；否则用包装食品上标注的热量作参照样本。
- **睡眠：** 如果高驰的睡眠数据没有同步到 Health，在网页加"入睡/起床"手动项，高驰 App 截图只作人工对照。
- **Mac mini 芯片和内存未知：** 只影响批处理时长，不影响 V0 的结论。如果是 Intel 机型，优先用 whisper.cpp 小模型，或者接受更长的批处理时间。
- **小米平板：** 只用于床头（S4）和功能测试，不作为随身设备。

---

**对齐标准：** 如果 Round 02 方接受 11.1 中的新增项，并对第 1–6 条分歧给出结论，或者明确交由用户裁决，那么第 3、5、6、8 章就可以直接改写成 15 号任务书和 13 号契约，交给 Codex 执行。
