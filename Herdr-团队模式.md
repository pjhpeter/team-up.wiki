> 适合谁：想让多个 AI Agent 像一个小团队一样，接力把一个 GitLab 需求从方案做到上线的同事。
> 本文讲现在已经在用的做法；规则本体是仓库根目录的 [`PROTOCOL.md`](https://git.bootingai.net/ai-hub/skills/workflow/team-up/-/blob/main/PROTOCOL.md)，有冲突以它为准。

## 先说人话

**遇到的问题**：让一个 AI 从头做到尾，它容易「自己写、自己评、自己说通过」，就像让学生自己批改自己的卷子；需求一大，聊天上下文也撑不住，做到一半就忘了前面定过什么。

**怎么解决**：像真实团队一样分工——一个「调度者」只管派活和推进，方案、评审、开发、测试各由不同的 Agent（甚至不同厂家的模型）来做，互相挑刺；进度写进 GitLab issue 和任务记录，谁接手都能接着干。

**为什么这样做**：不同模型互相评审，能拦住单个模型的盲点；每个 issue 用新会话，上下文不会越聊越乱；需求、进度、上线清单都在 GitLab 上，人只需要在关键节点拍板。

Herdr 是一个终端窗格管理器：能在一个个窗格（pane）里启动 Claude Code、Codex、omp 等命令行 Agent，并让它们互相发消息、等结果。本流程靠它把多个 Agent 组织成团队。

## 整体怎么跑

```mermaid
flowchart LR
  U[你在 GitLab<br/>打标签+指派] --> I[收件箱<br/>常驻窗格轮询]
  I --> E[team-up 入口]
  E --> S[调度者<br/>只派活不干活]
  S --> A[arch 架构师]
  S --> L[arch-lite 写方案]
  S --> R[reviewer 评方案]
  S --> D[dev-fe 前端开发<br/>dev-be 后端开发]
  S --> C[code-review 评代码]
  S --> T[test 测试]
  S --> G[(GitLab<br/>issue/进度/MR)]
  U -. 评论回复 .-> I
```

## 角色与模型

角色用什么工具、什么模型写在 [`herdr/config.yaml`](https://git.bootingai.net/ai-hub/skills/workflow/team-up/-/blob/main/herdr/config.yaml)，改那里即可。当前配置：

| 角色 | 干什么 | 工具 + 模型 |
| --- | --- | --- |
| scheduler 调度者 | 组队、派活、推进阶段、维护 issue；**自己不写代码、不评审** | omp，跟随发起时的模型 |
| arch 架构师 | 判断难度、关键取舍、代码最终把关 | Claude Code + Opus，effort medium |
| arch-lite 方案作者 | 写技术方案、按评审意见改 | omp + Opus，thinking medium |
| reviewer 方案评审 | 独立评审方案 | Claude Code + Opus，effort high |
| precheck 取证 | 机械阅读、找证据，只出证据不下结论 | omp + Opus，thinking low |
| code-review 代码评审 | 评代码、终审测试用例 | omp + Opus，thinking medium |
| dev-fe 前端开发 | 按方案和用例写前端代码，只改前端仓库 | omp + GPT，thinking low |
| dev-be 后端开发 | 按方案和用例写后端代码，只改后端仓库 | omp + GPT，thinking low |
| dev 开发 | 不分前后端的仓库（脚本、工具）用它 | omp + GPT，thinking low |
| test 测试 | 写用例、跑自动化测试、截图取证 | Codex + GPT，effort low |

## 一个需求经过哪些阶段

```mermaid
flowchart TD
  A0[0 判断难度<br/>简单/中等/复杂] --> A01{{你确认判定<br/>可改判}}
  A01 -->|简单/中等| D6
  A01 -->|复杂| A1[1 写方案]
  A1 --> A2[2 评审方案<br/>最多 5 轮]
  A2 --> A21{{你确认方案}}
  A21 --> A3[3 拆步骤/写 issue]
  A3 --> A4[4 写测试用例<br/>评审最多 3 轮]
  A4 --> D6[6 开发]
  D6 --> D7[7 代码评审<br/>最多 6 轮]
  D7 --> D8[8 自动化测试]
  D8 --> D9[合入测试分支→冒烟<br/>→合入 release 分支]
  D9 --> M{{你合并 main 上线}}
```

- 双括号的三步一定停下来等你：**确认难度判定**（不同意可以直接改档）、**确认方案**、**合并 main**。main 的合并请求永远不会自动合并。
- 评审轮数有上限，超过就按架构师意见定，不无限扯皮。

## 前后端都要改时：两个人同时写

**问题**：以前只有一个开发者，后端写完才轮到前端，前端只能干等。
**办法**：先把接口定下来，前端、后端各派一个开发者同时写。只有浏览器测试要等后端部署好。
**为什么先定接口**：不定接口就拆，两边会各写各的，最后返工，比不拆还慢。

```mermaid
flowchart TD
  J[架构师判定难度<br/>同时写出接口约定] --> OK{{你确认判定}}
  OK --> B1[dev-be 写后端]
  OK --> F1[dev-fe 写前端<br/>测试里先模拟接口]
  B1 --> B2[后端代码评审]
  F1 --> F2[前端代码评审]
  B2 --> B3[后端测试<br/>逐条验证接口]
  B3 --> B4[后端合入 develop<br/>部署 + 冒烟]
  F2 --> W((等后端部署好))
  B4 --> W
  W --> F3[前端真实浏览器测试<br/>连真实后端]
  F3 --> F4[前端合入 develop<br/>冒烟]
  F4 --> M{{你合并 main<br/>先后端、再前端}}
```

| 规则 | 一句话说明 |
| --- | --- |
| 什么时候拆 | 同一个需求前端、后端都要改；只改一边就只派一边 |
| 接口约定 | 路径、请求和返回的字段、错误码、旧前端调新后端会怎样；写不出来先问清楚 |
| 难度不变 | 简单、中等任务也能拆，不会因为拆了就变成「复杂」 |
| 接口要改 | 先停下，架构师拍板，两边都按新约定改，受影响部分重新看一遍 |
| 各管各的仓库 | 前端开发只改前端仓库，后端开发只改后端仓库 |
| 合并顺序 | 后端先进 develop；用到新接口的前端不能比后端先进 develop |
| 上线顺序 | 先合并、部署后端，再合并前端 |

详细规则见 [PROTOCOL「前后端并行开发」](https://git.bootingai.net/ai-hub/skills/workflow/team-up/-/blob/main/PROTOCOL.md)。

## GitLab 上怎么看进度

| 看什么 | 在哪 |
| --- | --- |
| 每个需求在哪一步 | 项目的「需求看板」，链接要带 `?label_name[]=需求`（地址在各仓库 `docs/agents/herdr-project.yaml`） |
| 需求内部做到第几步 | 根 issue 描述末尾的「进度」勾选，列表页显示 x/y |
| 要上线哪些改动 | 根 issue 描述里的「上线清单」表 |
| 评审里没修的小问题 | 根 issue 下的「待定清单」评论，你点名才处理 |
| 与需求无关的问题 | 项目里那张「登记池」issue，只记录不排期 |

标签只有 9 个：`需求`、`子任务`、6 个 `状态:`（等你处理 / 待开始 / 方案中 / 开发中 / 测试中 / 待上线）、`herdr-auto`。每张开着的 issue 只有一个 `状态:` 标签。

## 在 GitLab 上怎么指挥它

收件箱常驻在一个 Herdr 窗格里，每分钟看一次 GitLab。**建单时只打 `herdr-auto` 并指派**，`需求` 和 `状态:` 标签由 Agent 按阶段自动换，不用手动选。

| 你做的事 | 它的反应 |
| --- | --- |
| 给 issue 打 `herdr-auto`，指派给 Agent 账号 | 开一个调度者，先进入**对话模式**：派人只读分析，回复结论 |
| 在 issue 里说「让架构师看看」 | 派对应角色分析（没点名默认派 arch） |
| 评论 `/go`，或明确说「开工」 | 进入正式交付；`/go 极简` 只开发并提 MR |
| 在发起 issue 下任何回复 | 原样转给负责的调度者，并立刻回一条回执 |
| 评论 `/status` | 收件箱直接回进度，不打扰调度者 |
| 评论 `/new` | 让调度者开新会话，再按记录接着干 |
| issue 描述里写 `/model …`、`/thinking …` | 指定这次调度者的模型和思考强度 |
| 关闭发起 issue | 调度者收尾，收件箱停止跟踪（只有你能关） |

需要你拍板时，它会在 issue 里 @你，同时发手机通知（ntfy）。

## 在飞书里指挥它（可选）

不想开 GitLab 时，可以直接在飞书私聊自己的机器人（或在群里 @它）。飞书桥只负责来回搬消息，Agent 还是只看 GitLab，所以上面的指令在飞书里一样能用。

| 在飞书里发 | 它的反应 |
| --- | --- |
| `需求：<内容>` 或 `/需求 <内容>` | 用你的名义建 issue（打 `herdr-auto`、指派给 Agent），在这条消息下回 issue 链接 |
| `#123 <内容>` 或贴 issue 链接 | 把这个飞书话题关联到已有 issue，内容写成评论 |
| 在上面的话题里回复 | 写成该 issue 的评论；`/go`、`/status`、`/new` 照常生效 |
| Agent 在 issue 里发评论 | 几十秒内出现在同一个飞书话题里（太长会截断，附全文链接） |

群里使用时，每句话（包括话题里的回复）都要 @机器人，它才收得到；私聊不用。

每人一套：每人建一个飞书自建应用，桥跑在自己电脑上；还要一个**你本人 GitLab 账号**的个人访问令牌（存在钥匙串里），因为收件箱只认你本人的发言，Agent 账号说的话会被当成 Agent 自己的。完整接入步骤、用法和排查见 [飞书接入](飞书接入)。

## 怎么装

前提：装好 Herdr 和 hwf 插件、`glab`（已登录）、要用到的 Agent 命令行（omp / claude / codex）。

```sh
# 1. 装流程
git clone git@git.bootingai.net:ai-hub/skills/workflow/team-up.git ~/.hwf
sh ~/.hwf/install.sh

# 2. 每个要用的仓库接入一次（先不加 --apply 看看要做什么）
python3 ~/.hwf/scripts/init-project.py ~/code/<仓库> --apply \
  --smoke "国内=https://<测试环境地址>"

# 3. 在一个 Herdr 窗格里常驻收件箱（想用 GitLab 指挥时）
python3 ~/.hwf/scripts/gitlab-inbox.py

# 4. 想用飞书指挥时，再开一个窗格常驻飞书桥（先按 Wiki「飞书接入」配好）
python3 ~/.hwf/scripts/feishu-bridge.py
```

`init-project.py` 会补齐：9 个标签、登记池、需求看板、收件箱登记、仓库里的 `docs/agents/herdr-project.yaml` 等说明文件。可重复运行，已有的不会重建。

不想用 GitLab 指挥，也可以在仓库的 Herdr 窗格里按 `Ctrl+B` 再按 `k`，选「Herdr Issue 交付流程」，输入需求或 issue 链接；命令行等价于：

```sh
hwf run team-up --input task="issue 链接或具体需求"
```

## 用自己的配置

- **换成自己的 Agent 账号或白名单**：在本机 `~/.hwf/gitlab-inbox.local.json` 里覆盖 `allowed_users` 等键，不用改入库配置。
- **某个仓库想换角色模型**：在该仓库 `.hwf/config.local.yaml` 里按整条角色覆盖，例如：
  ```yaml
  profiles:
    dev:
      kind: omp
      args: ["--model", "<你的模型>", "--thinking", "low", "--approval-mode", "yolo"]
  ```
- **任务记录在哪**：仓库里的 `.hwf/tmp/<任务标识>/`（不提交），INDEX 和 STATE.md 记着做到哪、下一步是什么。

## 已知限制

- 只能在装了 Herdr 的电脑上跑；电脑关机或合盖，团队就停了。
- 收件箱目前按「专门的 Agent 账号」区分人和机器，用自己的账号当 Agent 会分不清。
- 成员默认是免审批（YOLO）权限，只在信任的仓库里用；「不在远程服务器执行命令」等全局规则仍然有效。
- 多个模型一起跑，额度消耗比单个 Agent 高不少，小改动可以用 `/go 极简`。

## 想改流程

在 `~/.hwf` 里建分支 → 改 → 跑 `python3 -m unittest discover -s tests -p 'test_*.py'` → 推送开合并请求。合并后其他人 `git -C ~/.hwf pull` 即生效。



