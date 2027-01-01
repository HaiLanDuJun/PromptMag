# PromptMag

CLI 提示词弹夹。为 Claude Code / Codex / AGY 等 CLI 编码 Agent 设计的桌面悬浮工具：随时捕获提示词与多张截图，编译成无歧义的图文 Prompt，通过多项目弹夹与多 Agent 安全互斥接力实现全自动编码协作。

[English](#english) · [中文](#中文) · [快速参考](docs/QUICK_REFERENCE.md)

[![License: MIT](https://img.shields.io/github/license/HaiLanDuJun/PromptMag)](LICENSE) [![Release](https://img.shields.io/github/v/release/HaiLanDuJun/PromptMag)](https://github.com/HaiLanDuJun/PromptMag/releases) ![Platform: Windows](https://img.shields.io/badge/platform-Windows-blue) [![XERJ Corpus Hub contributor](https://hub.xerj.org/contributors/HaiLanDuJun/badge.svg)](https://hub.xerj.org/contributors/HaiLanDuJun)

---

## 中文

### 下载（v1.9.30，Windows x64，开箱即用）

| 包 | 说明 | 路径 |
|------|------|------|
| **绿色版（推荐）** | 双击即用，免安装，数据存 `~/.prompt-mag/` | [`installer/PromptMag-Portable-1.9.30.exe`](/installer/PromptMag-Portable-1.9.30.exe) |
| 安装版 | NSIS 向导安装，支持中英双语选择，可建桌面/开始菜单快捷方式 | [`installer/PromptMag-Setup-1.9.30.exe`](/installer/PromptMag-Setup-1.9.30.exe) |

也可以从 [Releases](https://github.com/HaiLanDuJun/PromptMag/releases) 页面直接下载。下载后双击运行，默认 `Alt+Q` 呼出悬浮窗。

### 解决什么问题

用 CLI Agent 干活时，终端被滚动输出占着：想法来了没法随手记，截图贴不进终端，好不容易贴进去还怕模型认错图片顺序；多 Agent（如 Claude Code、Codex、AGY）协同修改代码时，缺乏写入排他互斥机制容易冲掉文件；任务跑完一单，还得守在屏幕前手动传下一棒。

PromptMag 是一个置顶小窗。`Alt+Q` 呼出，`Ctrl+V` 在光标处贴图（自动落盘为本地文件并插入 `[图1]` 锚点），`Ctrl+Enter` 入队。复制时编译器把锚点展开成带绝对路径的结构化文本，模型绝不认错图。开启「接力」后，各项目弹夹队列实时写入本地任务文件，多 Agent 遵循单写多读互斥锁安全接力，界面与终端实时双向同步。

### 核心功能

- **多项目弹夹与独立队列隔离**：
  - 支持按项目或工作区新建专属弹夹，相互隔离互不干扰；
  - 任务保存支持弹窗选择目标弹夹，或直接存入当前/默认弹夹；
  - 每个弹夹拥有专属的接力任务文件与历史队列。
- **多 Agent 安全接力与互斥写锁**：
  - **单写多读锁机制**：文件修改类任务同一时刻仅限一个 Agent 独占（写锁保护），读取类任务支持多 Agent 并发；写锁释放后自动触发接力交接；
  - **三态流转（pending → doing → done）**：清晰呈现任务正在被谁执行（Claude、AGY、Codex 等），执行完成后自动记录「谁解决的」与「解决方案」，无缝开启下一棒；
  - **一键复制接力启动提示词**：为每个项目弹夹一键生成量身定制的 Agent 启动指令，完美适配 Claude `loop` 等持续工作机制。
- **文件锚点丢失修复、锚点自愈与数据回写竞态修复（v1.9.30）**：
  - **根因修复**：图片数归零时的胶囊清理不再连带删除文件胶囊（退出重开后 `[文件: xxx.txt]` 内容"消失"的根因）；
  - **锚点自愈兜底**：编辑器挂载时 files 记录仍在而正文锚点丢失则自动补回，历史丢失内容重开面板即恢复；
  - **输入法卡死防护**：组词状态下持续同步 DOM→state，杜绝编辑器与数据永久脱节；
  - **数据回写竞态修复**：Alt+Z 收藏/账号弹窗改为只读，不再回写 data.json 覆盖主窗口新数据；
  - **锚点丢失诊断**：锚点意外丢失自动写入运行日志。
- **拖拽文本智能管线、粘贴路由修正与渲染层诊断日志（v1.9.29）**：
  - **拖拽文本兜底**：从 IDE/浏览器拖拽文本入框不再触发浏览器默认原文插入，统一走智能管线（长文本自动转 TXT、编译提示词还原、普通文本插入）；
  - **粘贴路由修正**：不再仅凭剪贴板 Files 格式判定为图片粘贴——IDE 复制代码携带杂项格式时优先按文本处理（≤300 字符的单行路径仍走图片/文件流程）；
  - **全链路异常兜底**：粘贴/拖拽处理任何异常都不允许默认行为把原文整段插入编辑器，改为明确 Toast 提示；
  - **渲染层诊断日志**：粘贴/拖拽全链路埋点与全局异常、未处理 Promise 拒绝经 `pm:renderer-log` 写入运行日志。
- **长文本智能粘贴优化、防卡死兜底与孤儿图片自动清扫（v1.9.28）**：
  - **三路粘贴统一智能判定**：编辑器 Ctrl+V、「粘贴文本」按钮与快捷面板粘贴共用一套智能管线（已编译提示词还原 → 长文本自动转 TXT → 普通文本插入）；长文本阈值默认下调至 200 字符（旧默认自动迁移，自定义值不动）；
  - **文件锚点胶囊卡片**：`[文件: xxx.txt]` 渲染为紫罗兰色胶囊，显示文件名与内容预览，悬浮查看绝对路径，点击删除自动清理关联记录；
  - **防卡死兜底**：长文本落盘失败或主进程版本过旧时绝不整段插入编辑器，改为明确 Toast 提示，根除渲染进程卡顿假死；
  - **孤儿图片自动清扫**：扫描 images 目录自动删除不再被弹夹队列、编辑器与收藏夹引用的历史遗留图片（1 小时内新文件与收藏夹图片绝对保护）；每次清理任务后与每次应用启动时自动执行。
- **测试账号专属独立弹窗与一键自动填充登录（v1.9.27）**：
  - **像收藏夹一样随时弹出**：新增全局独立快捷键（默认 `Alt+Z`，设置面板可自定义），在任意外部应用（浏览器/终端/VS Code等）随时呼出账号弹窗；专属弹窗完美融合「⭐ 常用收藏」与「🔐 账号密码」双 Tab，支持按 Tab 键极速互切；
  - **一键填充登录（账号 → Tab → 密码）**：在弹窗中按 Enter 或点击「填充」，自动先模拟输入账号，接着自动按下 Tab 键跳入密码框并填入密码，一气呵成完成表单登录！操作完成后自动还原用户剪贴板，不留密码痕迹；
  - **全键盘极速取用与快捷切换**：按 Shift+Enter 仅填账号，按 Ctrl+Enter 仅填密码，空格键显隐密码（10 秒自动恢复掩码防窥屏），数字键 1-9 极速直达；主窗口内支持 `Alt+Z` / `Ctrl+Shift+A` 快速切换视图，面板新增「⧉ 弹出面板」按钮。
- **长文本粘贴自动转存 TXT 与测试账号密码速记管理（v1.9.26）**：
  - **长文本自动落盘**：输入框粘贴长文本（默认 ≥ 1000 字符或多行）自动转为 `texts/text_<时间戳>_<序号>.txt` 本地文件，正文仅留 `[文件: 文件名.txt]` 短锚点，复制编译时自动展开为绝对路径供 Agent 直接读取；设置中可调整阈值或关闭；
  - **测试账号密码速记**：顶栏 🔒 按钮切换账号面板，密码经 safeStorage（Windows DPAPI）加密后存入 `data.json`；默认掩码显示，支持 10 秒防窥原文切换与账号/密码一键复制；
  - **全链路流转与数据迁移**：文件锚点随任务保存、编辑回填、清空与短锚点还原全链路闭环，数据目录迁移时 `texts/` 一并迁移。
- **更新状态强制锁定大窗口防缩小化卡死机制（v1.9.25）**：
  - **更新全流程窗口锁定**：彻底解决更新弹窗弹出时因窗口未展开导致内容截断、以及失焦/贴边自动缩为 56px 悬浮球导致页面被挤压卡死的严重缺陷；
  - **双向防缩小化与贴边抑制**：更新弹窗打开与下载更新全期间，主进程与渲染进程严格双向锁定大窗口（mode='full'），全程严禁贴边缩小或收缩为悬浮球或快捷面板，热键 Alt+Q 呼出时智能定位大窗口并聚焦，确保更新页面完整可见；
  - **自适应关闭与先前形态恢复**：更新弹窗右上角关闭按钮、稍后提醒与 Escape 键全程可用（下载中支持随时取消下载），关闭更新弹窗后安全解除锁定并平滑恢复更新前的窗口形态。
- **运行日志每日独立单文件轮转与最多保留 7 天机制（v1.9.24）**：
  - **每日单文件存储**：运行诊断日志全面升级为按自然日独立归档（`logs/main-YYYY-MM-DD.log`），单日独立记录，彻底消除单一日志文件无限膨胀风险；
  - **最多保留 7 天自动归档**：启动与跨天时自动清理距今超过 7 天的历史日志，轻量纯净；
  - **智能查看最新**：点击「查看最新运行日志」直达当天最新记录，设置页新增「打开日志目录」支持一览最近 7 天日志；
- **输入框靠边/失焦缩放修复与应用内更新交互优化（v1.9.23）**：
  - **输入框缩放基准修复**：彻底修复在「默认缩放为悬浮窗」配置下，快捷输入框（QuickPanel）靠边缩放或失去焦点时依旧以半截长条黑块卡在屏幕边缘的问题；统一自动平滑缩放为精致悬浮球（capsule），鼠标悬停或热键呼出时瞬间展开；
  - **更新弹窗形态与交互闭环**：彻底解决新版本检测在输入框形态弹出时受限于 195px 窗口高度导致截断、无法打开完整工作台且无法关闭的问题；唤起更新时强制平滑自动展开为完整大窗口，支持随时点击右上角取消/关闭或按 Escape 退出，弹窗内容自适应滚动，关闭后无缝回缩先前形态。
- **Mandate 授权边界、Observe 试运行与 Attention 注意力面板（v1.9.22）**：
  - **Mandate 协议级授权边界**：动作严格划分三级（L1 只读改代码、L2 运行命令与测试、L3 高危删除文件/Push/发布/改配置），任务行注释附带 `mdt:<强度>:<等级>`；L3 动作严格限定用户亲自下达（explicit），超范围任务自动改写为 `[?]` 挂起并提问，杜绝 Agent 越界；
  - **Observe 试运行模式**：Agent 在 `tasks.md` 中自生成的新增任务自动进入末尾 `## 待批准（OBSERVE）` 分区，且不用 `- []` 格式防止偷跑；批准后任务转正并升为 explicit 亲令，自动累计采纳率；
  - **Attention 注意力中心**：界面顶部专区只呈现“等人的事”（Blocked 挂起提问与 Proposed 待批提案），支持在卡片内直接输入回答并无缝恢复接力；无待办事务时零占位完全隐藏，普通列表不再重复打扰。
- **⭐ 收藏弹夹与资产永久防删保护**：
  - 常用提示词与高频指令一键收藏入库，收藏弹夹常驻展示在默认弹夹旁；
  - **文件级防删保护**：被收藏的提示词及其关联的截图享有强力防删保护，自动清理或批量删除其他任务时，被引用的图片绝不丢失；
  - **纯净知识库模式**：收藏弹夹自动屏蔽待办/已办流转与出弹控制，专注模板沉淀与一键回填复用。
- **提示词安全编辑模式（防误触覆盖）**：
  - 点击列表提示词弹出确认框，防误触冲掉当前输入框中的新内容；
  - 编辑态下原条目**不提前删除**，列表中常驻显示并带有 `[✏️ 编辑中]` 醒目标签；
  - 取消编辑原样保留，点击「保存修改」（`Ctrl+Enter`）后原地更新文本与图片映射，并自动生成结构化 Prompt 写入剪贴板。
- **弹夹独立定时自动清理策略**：
  - 每个弹夹均可独立设置自动清理周期（3天/7天/30天或“不自动清理”），收藏弹夹永久免疫自动清理；
  - 支持一键「清理未收藏且未使用的提示词与图片」，彻底释放磁盘空间；
  - 清空弹夹具备二次确认防误删提醒。
- **三种出弹模式（弹夹出弹规则自由切换）**：
  - 💥 **霰弹枪模式（默认）**：先进先出（FIFO），最先保存的提示词最先弹出；
  - 🎲 **左轮模式**：轮盘随机，从所有待用提示词中随机挑选一条弹出；
  - 🎯 **手枪模式**：后进先出（LIFO），先入的提示词最后弹出（最新保存的先弹出）；
  - 列表顶部指示胶囊一键循环切换，设置面板提供卡片式切换。
- **中英双语国际化（i18n）**：
  - 安装程序原生支持语言选择（简体中文 / English）；
  - 界面所有组件、设置浮层、托盘菜单、提示气泡全面中英双语化；
  - 编译器输出与接力指令严格贴合所选语言（中文 `[图1]` / 英文 `[Img 1]` 及其双语指令块）；
  - 顶栏一键 `中 / EN` 极速切换。
- **原生级安全光标粘贴**：
  - 独家原生输入辅助组件，智能等待用户物理按键释放，杜绝组合键冲突；
  - 安全激活外部前台应用（微信、VS Code、记事本、Windows Terminal 等），解决粘贴后导致目标窗口异常关闭的问题；
  - 「弹出提示词」（默认 `Alt+V`）：根据出弹模式自动将待办提示词直接粘贴至光标处并标记为已用。
- **光标处内联贴图与提示词编译器**：
  - `[图N]` 锚点 + 本地绝对路径；删除、拖拽重排后自动改号；
  - 复制时自动展开为包含精准多图映射说明的结构化 Prompt，模型无法认错图。
- **设置面板四大分类重构与 Git 仓库社区**：
  - 将设置重构为「默认设置」、「快捷键」、「存储管理」、「版本与更新（含 Git 仓库）」四大专属 Tab，告别冗长滚动；
  - 内置 GitHub 仓库一键 Star、Releases 历史与 Issues 建议反馈直达链接。
- **快速换弹快捷键全场景支持与自定义**：
  - 新增用户自定义快速切换弹夹快捷键（默认 `Ctrl+Tab` / `Ctrl+M`，支持任意组合键录制）；
  - 在快捷面板、完整录入区以及任务图片列表中全局随时响应，支持 `Ctrl+Shift+Tab` 反向轮转与 `Ctrl+1~9` 数字键直达。
- **多通道弹性更新检测与双时区多语言诊断日志（v1.9.21）**：
  - 支持 GitHub API、jsDelivr CDN 与网页重定向多通道智能降级检测，更新异常自动弹出镜像直链下载引导，彻底解决弱网超时；
  - 运行时诊断日志全面自适应用户语言偏好（中文=北京时间 UTC+8 + 中文日志，英文=美国东部时间 + 英文日志），支持 5MB 自动归档轮转，并在设置中心提供一键打开日志。
- **出弹单行保证与终端防多次请求优化（v1.9.21）**：
  - 针对终端与 CLI 工具（Antigravity、Gemini CLI、Claude Code、PowerShell、CMD 等），出弹时将换行符平铺压缩为单行格式，彻底解决多行日志或多段正文在终端被当成多次回车而触发多次请求的痛点，确保仅触发单次完整请求；
  - 引入 600ms 热键防抖与并发互斥锁，杜绝快捷键连击重复出弹；出弹后与「使用后立即清理」规则实时联动，界面队列与弹夹徽章全量响应式同步。
- **应用内版本号展示与 GitHub Releases 自动检测更新**：
  - 设置面板直观展示当前版本号（如 v1.9.25），支持启动自动静默比对与一键手动检测；
  - 发现新版本弹出专属说明窗口，支持「立即更新」、「忽略此版本」与「稍后提醒」灵活掌控。
- **悬浮形态与无冲突人体工学快捷键**：
  - 圆球 `capsule` / 快捷输入 `quick` / 完整 `full` 三种形态；
  - 悬停即开、失焦靠近边缘自动缩进（仅露约 20px）、置顶自愈；
  - 快捷键可随时解绑清空，默认左手按键彻底避开微信与常用软件热键。

### 编译效果

输入框里写：

```text
把 [图1] 的导航栏改成 [图2] 的配色
```

复制到剪贴板的内容：

```text
把 [图1 (本地路径: "C:/Users/you/.prompt-mag/images/img_01.png")] 的导航栏改成 [图2 (本地路径: "C:/Users/you/.prompt-mag/images/img_02.png")] 的配色

---
### 附加上下文图片精确映射（请严格按编号对应读取本地图片文件）：
- 【图1 / 第一张图】路径: "C:/Users/you/.prompt-mag/images/img_01.png" | 针对此图的说明: 当前导航栏
- 【图2 / 第二张图】路径: "C:/Users/you/.prompt-mag/images/img_02.png" | 针对此图的说明: 目标配色
```

主输入框没写正文、只在每张图下写了批注时，编译器自动汇总为逐图分步指令。

### 快速开始

```bash
git clone https://github.com/HaiLanDuJun/PromptMag.git
cd PromptMag
npm install
npm run dev:all      # 开发模式（Vite 热更新，端口 5199 + Electron）
npm run dev:static   # 构建前端后直接启动，不起任何端口
npm run preview      # 生产构建 + 运行
```

前端开发服务默认监听 `5199`（可用 `PM_DEV_PORT` 覆盖），不再占用 5173；
`npm start` / `npm run dev:static` / 打包产物都直接加载 `dist/`，不依赖任何端口。

Windows 截图工具常会抢焦点，输入区的「贴图」按钮是手动兜底。

### 打包与更新 exe

每次项目代码修改或更新后，运行一行命令即可一键完成构建与打包：

```bash
npm run update:exe    # 或 npm run dist：构建前端并打包，自动将最新 exe 同步至 installer/
```

- 该命令会自动清除旧构建、执行 `vite build`、通过 `electron-builder` 产出绿色版与安装版，并由 `scripts/sync-installer.cjs` 自动清理旧版本并将最新版复制到 `installer/`。
- `installer/PromptMag-Portable-1.9.25.exe`：单文件免安装绿色版，双击即用
- `installer/PromptMag-Setup-1.9.25.exe`：安装向导版，可自选安装目录与桌面快捷方式
- 用户配置与队列数据默认保存在 `~/.prompt-mag/`，替换或更新 exe 均不影响既有数据。

### 架构

纯本地 Electron 桌面应用，无服务端、无网络依赖：

| 进程 | 技术 | 职责 |
|------|------|------|
| 主进程 | Node.js（`electron/main.cjs`） | 窗口与快捷键、剪贴板图片落盘、`data.json` / `next_tasks.md` 读写与监听、本地图片协议 |
| 渲染进程 | Vue 3 + Vite + Tailwind | 输入区、图片卡片、队列、弹夹管理与设置 |

### 数据目录结构

默认 `~/.prompt-mag/`，可改为任意位置：标题栏齿轮 → 「更改…」选择目录，
现有数据会复制到新目录并自动重启应用。配置记录在 `%APPDATA%\prompt-mag\app-config.json`。

```text
<数据目录>/
├── images/            # 贴入的截图（Prompt 中引用绝对路径）
├── data.json          # 弹夹配置、任务队列、窗口设置与自动清理策略
├── next_tasks.md      # 默认接力任务文件（支持项目弹夹独立分发）
├── magazines/         # 项目专属弹夹与任务队列
└── window-state.json  # 窗口位置与形态
```

### 悬浮形态

三种形态，核心是「平时几乎不占屏幕」：

| 形态 | 尺寸 | 说明 |
|------|------|------|
| 圆球 `capsule` | 56×56 深色圆球（青色发光核心） | 悬停或点击即开输入面板；按住拖动可移动（点击与拖拽互不干扰）；靠近边缘自动缩进，只露约 20px |
| 快捷输入 `quick` | 400×210 | 类输入法悬浮窗：可直接打字、`Ctrl+V` 粘贴文字或图片、`Ctrl+Enter` 存弹夹 |
| 完整 `full` | 396×640（可拉伸） | 队列 / 收藏弹夹 / 图片分镜批注全功能 |

- 鼠标移出快捷面板约 0.18 秒极速自动收回圆球；正在输入（窗口持有焦点）时不收起
- **边缘缩进（0 侵入）**：失焦且靠近屏幕边缘（<90px）时自动缩进到最近的边，只露约 20px（圆球）/ 26px（面板），鼠标移到露出的部分即滑回原位；收成圆球后会重新排队缩进
- **置顶自愈**：每 2s 检测一次，若被全屏/游戏/远控类窗口挤出 TOPMOST 则自动重新置顶（掉线时才动作）
- 拖拽期间禁用悬停响应，拖拽不打断、不误触
- 窗口位置、尺寸与形态自动记忆

### 开源交流与支持

如果你觉得 PromptMag 对你的日常开发或 Agent 协作有所帮助，欢迎在设置面板点击跳转或前往 [GitHub 仓库](https://github.com/HaiLanDuJun/PromptMag) 为我们点亮一个 ⭐ Star，这对我们是极大的鼓励！

### 路线图

见 [DREAM.md](./DREAM.md)（中英双语）。

### License

[MIT](./LICENSE)

---

## English

### Download (v1.9.30, Windows x64)

- **Portable (recommended)**: [`installer/PromptMag-Portable-1.9.30.exe`](/installer/PromptMag-Portable-1.9.30.exe) — no install needed, portable mode
- Installer: [`installer/PromptMag-Setup-1.9.30.exe`](/installer/PromptMag-Setup-1.9.30.exe) — with English/Chinese language selection

Or grab the latest build from [Releases](https://github.com/HaiLanDuJun/PromptMag/releases). Default hotkey to summon the window: `Alt+Q`.

### The Problem

While CLI agents (Claude Code, Codex, AGY, etc.) are busy running, terminal outputs flood the screen: you can't jot down the next task, screenshots won't paste, and when they do, models often confuse image sequence. Furthermore, when multiple agents collaborate, concurrent writes can corrupt task files, and manual relay requires constant babysitting.

PromptMag provides an always-on-top floating dock. Press `Alt+Q` to summon, paste screenshots directly at cursor with `Ctrl+V` (saved locally and pinned with `[Img 1]`), and press `Ctrl+Enter` to queue. On copy, the compiler expands anchors into unambiguous absolute file paths with mapping tables. With Relay Mode enabled, multi-agent mutual exclusion locks ensure only one agent writes while others wait or read, creating a seamless automated handoff.

### Core Features

- **Multi-Magazine Project Isolation**:
  - Create dedicated magazines per project or repo with independent queues;
  - Save prompts directly to the active magazine or choose target magazine via modal;
  - Project-level relay tasks prevent cross-project interference.
- **Multi-Agent Relay with Mutex Write Lock**:
  - **Single-Writer Multi-Reader Lock**: File modification tasks are strictly locked by one agent (e.g. Claude Code), while other agents (like AGY) wait or read;
  - **Three-State Workflow (pending → doing → done)**: Tracks which agent claimed the task, records resolution details upon completion, and unlocks the next task;
  - **Relay Startup Prompt Generator**: One-click generation of tailored instructions for agents, fully compatible with continuous loop execution.
- **File Anchor Loss Fix, Anchor Self-Healing & Data Write-Back Race Fix (v1.9.30)**:
  - **Root Cause Fixed**: keyword-chip cleanup no longer removes file chips when the image count reaches zero (the root cause of `[文件: xxx.txt]` content "disappearing" after panel exit/reopen);
  - **Anchor Self-Healing**: on editor mount, missing body anchors with an existing `files` record are automatically re-appended — previously lost content is restored by reopening the panel;
  - **IME Stall Guard**: DOM→state sync continues during IME composition, eliminating permanent editor/state divergence;
  - **Write-Back Race Fixed**: the Alt+Z favorites/credentials popup is now read-only and never writes data.json over the main window's fresh data;
  - **Anchor-Loss Diagnostics**: unexpected anchor loss is logged to the runtime log.
- **Drag-Drop Text Pipeline, Smarter Paste Routing & Renderer Diagnostics (v1.9.29)**:
  - **Drag-Drop Fallback**: dragging text from an IDE/browser into the editor now runs the same smart pipeline (long text auto-TXT, compiled-prompt restore) instead of the browser's default raw insert;
  - **Smarter Paste Routing**: a clipboard `Files` flavor alone no longer forces the image flow — IDE code copies carrying miscellaneous formats are handled as text first (short single-line paths still route to the image/file flow);
  - **Full-Chain Exception Guard**: any paste/drop processing error never dumps raw content into the editor — a clear toast explains instead;
  - **Renderer Diagnostics**: paste/drop breadcrumbs plus global errors and unhandled promise rejections are logged to the runtime log via `pm:renderer-log`.
- **Smart Long-Text Paste Polish, Anti-Freeze Guard & Orphan Image Sweeper (v1.9.28)**:
  - **Three-Path Unified Smart Paste**: Editor Ctrl+V, "Paste Text" button, and QuickPanel paste share one smart pipeline (compiled-prompt restore → long-text auto-TXT → plain insert); long-text threshold lowered to 200 chars by default (old default auto-migrated, custom values untouched);
  - **File-Chip Capsule**: `[File: xxx.txt]` anchors render as violet capsule chips with filename & content preview, hover-to-peek absolute path, and one-click deletion that auto-cleans the associated record;
  - **Anti-Freeze Guard**: if TXT saving fails or the main process is outdated, oversized text is never dumped into the editor — a clear toast explains instead, eliminating renderer freezes;
  - **Orphan Image Sweeper**: auto-deletes historical images no longer referenced by any magazine queue, composer, or favorites (files under 1 hour old and favorites are always protected); runs after every cleanup task and on every app launch.
- **Test Credentials Popup & One-Click Auto-Fill Login (v1.9.27)**:
  - **Pop Up Anywhere Like Favorites**: Dedicated global hotkey `Alt+Z` (customizable in Settings) to summon the test credentials popup at cursor from any external app (browser, terminal, VS Code, etc.). Unified dual-tab picker seamlessly toggling between ⭐ Favorites and 🔐 Credentials via Tab;
  - **One-Click Auto-Fill (Username → Tab → Password)**: Pressing Enter or clicking "Fill" simulates entering the username, pressing Tab to jump into password field, and pasting the decrypted password in one smooth sequence! Restores original clipboard upon completion so passwords never linger;
  - **Full-Keyboard Workflow & Quick Actions**: Shift+Enter to paste username only, Ctrl+Enter to paste password only, Space to reveal password with 10s auto-remasking, and 1-9 shortcuts; in main window, press `Alt+Z` or `Ctrl+Shift+A` to toggle views.
- **Auto-Save Pasted Long Text to TXT & Test Credentials Manager (v1.9.26)**:
  - **Long Text Auto-TXT**: Plain text exceeding the threshold (default 1000 characters) pasted into the input box is automatically saved locally under `texts/text_<timestamp>_<seq>.txt`. Body retains a clean `[File: xxx.txt]` anchor, expanded to the full absolute path upon compilation for CLI agents to read directly;
  - **Test Credentials Recorder**: TitleBar 🔒 toggle opens the test account panel. Passwords are saved with system-level DPAPI encryption via Electron safeStorage in `data.json`. Default `••••••••` masking with 10s auto-remasking countdown, plus 1-click copy for usernames and passwords;
  - **Full-Lifecycle Relay & Migration**: Anchors persist across task saving, editing, clearing, and copying; the `texts/` directory is migrated along with data directory moves.
- **Update State Full-Window Lock & Anti-Shrink Freeze Prevention (v1.9.25)**:
  - **Full-window update status lock**: resolved severe bugs where update prompts displayed inside a compact 195px quick panel cutting off content, or collapsed upon blur/edge-tucking into a 56px round floating capsule locking/freezing the entire interface;
  - **Strict anti-shrink & edge-tuck suppression**: during update checking, downloading, or modal interaction, both Electron main and renderer processes enforce a strict full-window lock (`mode='full'`), blocking all attempts to collapse into a capsule or quick panel, and ensuring Alt+Q refocuses the update window;
  - **Responsive dismissal & safe mode restoration**: cancel/close buttons, "remind later", and Escape shortcuts remain fully responsive throughout (supporting instant cancellation during downloads); closing the update modal safely releases the lock and cleanly restores the previous window scale mode.
- **Daily Log Rotation with 7-Day Retention & Latest Log View (v1.9.24)**:
  - **Daily Rolling Log Files**: diagnostic logs now rotate daily into independent files (`logs/main-YYYY-MM-DD.log`), preventing infinite file growth;
  - **7-Day Retention Lifecycle**: automatically purges log files older than 7 days on startup and daily midnight transitions;
  - **Instant Latest Log Access**: clicking "View Latest Log" immediately opens the active/latest daily log, alongside an "Open Logs Folder" button to inspect recent history;
- **Input Box Edge Tucking & Scale Normalization, Plus Update Modal Trapped-State Fix (v1.9.23)**:
  - **Input Box Scale Normalization**: fixed input box (quick mode) sticking to screen edges as an awkward cut-off bar instead of transforming into the compact floating orb (capsule) when tucking or losing focus under "Default Scale to Floating Window";
  - **Update Modal Responsive Workspace**: completely resolved trapped update modal when triggered in quick panel mode by auto-expanding to full workspace, ensuring Escape/close buttons remain responsive during downloads, and safely collapsing back upon dismissal.
- **Mandate Authorization, Observe Staging & Attention Deck (v1.9.22)**:
  - **Mandate Protocol Boundaries**: Explicit 3-level action hierarchy (L1 read/edit code, L2 run commands/tests, L3 high-risk delete/push/release). Comments carry `mdt:<strength>:<level>`; L3 requires explicit user authorization, auto-marking out-of-scope tasks as `[?]` blocked with a question sub-line;
  - **Observe Staging Mode**: Agent-appended tasks land in a dedicated `## Pending Approval (OBSERVE)` section without `- []` checkboxes to prevent premature execution; approving promotes tasks to explicit user mandates and tracks acceptance metrics;
  - **Zero-Footprint Attention Deck**: Displays only items waiting on humans (blocked queries and pending proposals) with direct in-card answering; vanishes completely when healthy with no distraction to the regular queue.
- **⭐ Protected Favorites Magazine**:
  - Permanent repository for frequent prompts and instructions right next to the Default Magazine;
  - **File-Level Protection**: Images referenced by favorited prompts are permanently locked against auto-cleanup and batch deletion;
  - **Clean Knowledge Base View**: Strips away pending/done toggle clutter for a distraction-free snippet library.
- **Safe Prompt Editing Mode (Anti-Overwrite Protection)**:
  - Clicking any prompt item prompts a confirmation modal to avoid overwriting current editor inputs;
  - Retains the item in the list marked with `[✏️ Editing]` badge;
  - Cancel keeps original content intact; saving (`Ctrl+Enter`) updates text/images in place and copies the compiled prompt.
- **Independent Magazine Auto-Cleanup**:
  - Configurable retention period per magazine (3/7/30 days or never);
  - One-click clean for unstarred and unused prompts & images;
  - Favorites Magazine is permanently exempt from auto-cleaning.
- **Three Firing Modes (Magazine Rules)**:
  - 💥 **Shotgun Mode (Default)**: First-In First-Out (FIFO) — oldest saved prompt pops first
  - 🎲 **Revolver Mode**: Random chamber — randomly pops any pending prompt
  - 🎯 **Pistol Mode**: Last-In First-Out (LIFO) — newest saved prompt pops first (bottom of magazine fired last)
  - Interactive mode badge on top of queue tab to switch with one click, plus a 3-card selector in Preferences
- **Full Bilingual Support (i18n)**:
  - Installer with English / Simplified Chinese selection
  - Complete UI, settings, system tray, and notifications in English & Chinese
  - Dynamic compiled prompts and Agent relay directives matching your selected language
  - Quick `中 / EN` toggle button on the title bar
- **Safe Hardware-Level Cursor Paste**:
  - Native helper detects physical modifier release to prevent key collision (`Ctrl+Alt+V`)
  - Safely brings external foreground apps (WeChat, VS Code, Notepad, Windows Terminal) into focus without closing or crashing windows
  - Pop Prompt (`Alt+V`): automatically paste next pending prompt directly into active cursor (by active firing mode)
- **Inline Image Pinning**: `[Img N]` anchors + local absolute paths; auto-renumbering on delete / drag-reorder
- **Storyboard Cards & Lightbox**: double-click thumbnail or keyword badge to zoom into full-resolution preview
- **Prompt Compiler**: inline path expansion + precise bottom mapping table
- **Categorized 4-Tab Settings Deck & GitHub Community**:
  - Restructured preferences into 4 dedicated tabs (Default, Hotkeys, Storage, Version/GitHub) for a cleaner, non-scrolling UI;
  - Built-in GitHub Star, Releases history, and Issues feedback direct shortcuts.
- **Global Customizable Magazine Cycling**:
  - Customizable `hotkeyCycleMag` (default `Ctrl+Tab` / `Ctrl+M`, supports custom recording);
  - Works globally across QuickPanel, full editor, and the prompt/image queue list; supports `Ctrl+Shift+Tab` for reverse cycling and `Ctrl+1~9` for direct jumping.
- **Multi-channel Resilient Updater & Locale-Adaptive Diagnostic Logging (v1.9.21)**:
  - Multi-channel auto-fallback update checking and mirror acceleration with auto direct download modal on network error;
  - Comprehensive runtime diagnostic logging automatically adapting to user language (Chinese = Beijing Time UTC+8 + Chinese logs, English = US Eastern Time + English logs), 5MB log rotation, and 1-click log access in Settings.
- **Single-Line Pop & Multi-Request Terminal Prevention (v1.9.21)**:
  - Automatically flattens newlines in popped prompts into clean single-line format for CLI/terminals (Antigravity, Gemini CLI, Claude Code, PowerShell, CMD), eliminating premature Enter triggers and ensuring only a single request is submitted;
  - Added 600ms hotkey debounce and concurrency locking to eliminate duplicate triggers; added real-time cleanup integration for `done_only` magazines and full-spectrum queue badge synchronization.
- **In-App Version Display & GitHub Releases Auto-Updater**:
  - Settings panel clearly displays current version (v1.9.25) with automatic and manual update checks;
  - Release notes update modal with flexible choices: Update Now, Ignore this Version, or Remind Me Later.
- **Floating Form Factors & Hotkeys**: frameless dark orb with glowing core, always-on-top, 40%–100% opacity, customizable conflict-free global hotkeys

### Compile Example

What you type:

```text
把 [图1] 的导航栏改成 [图2] 的配色
```

What lands on your clipboard:

```text
把 [图1 (本地路径: "C:/Users/you/.prompt-mag/images/img_01.png")] 的导航栏改成 [图2 (本地路径: "C:/Users/you/.prompt-mag/images/img_02.png")] 的配色

---
### 附加上下文图片精确映射（请严格按编号对应读取本地图片文件）：
- 【图1 / 第一张图】路径: "C:/Users/you/.prompt-mag/images/img_01.png" | 针对此图的说明: 当前导航栏
- 【图2 / 第二张图】路径: "C:/Users/you/.prompt-mag/images/img_02.png" | 针对此图的说明: 目标配色
```

If the main input is empty and you only wrote per-image notes, the compiler turns them into step-by-step instructions.

### Quick Start

```bash
git clone https://github.com/HaiLanDuJun/PromptMag.git
cd PromptMag
npm install
npm run dev:all      # dev mode (Vite HMR on port 5199 + Electron)
npm run dev:static   # build the renderer, then launch with no port at all
npm run preview      # production build + run
```

The dev server listens on `5199` (override with `PM_DEV_PORT`) instead of 5173. `npm start`, `npm run dev:static` and packaged builds load `dist/` directly — no dev server needed.

### Package as exe

```bash
npm run update:exe    # produces two executables under installer/
```

- `installer/PromptMag-Portable-1.9.25.exe`: single-file, no installation, double-click to run
- `installer/PromptMag-Setup-1.9.25.exe`: installer wizard with a choosable install directory
- User data lives in `~/.prompt-mag/` and survives exe replacement.

### Architecture

Fully local Electron app — no server, no network dependency:

| Process | Stack | Responsibility |
|---------|-------|----------------|
| Main | Node.js (`electron/main.cjs`) | window & hotkeys, clipboard image saving, `data.json` / `next_tasks.md` I/O & watching, local image protocol |
| Renderer | Vue 3 + Vite + Tailwind | composer, image cards, queue, magazine management & settings |

### Data Layout

```text
<data-dir>/
├── images/            # Pasted screenshots (referenced in prompts via absolute path)
├── data.json          # Magazines, queue, snippets, settings, auto-clean policies
├── next_tasks.md      # Relay queue file
├── magazines/         # Dedicated project magazines
└── window-state.json  # Window positions & mode
```

### Community & Support

If you find PromptMag helpful for your development workflow or Agent orchestration, please give us a ⭐ Star on [GitHub](https://github.com/HaiLanDuJun/PromptMag)!

### Roadmap

See [DREAM.md](./DREAM.md) (bilingual).

### License

[MIT](./LICENSE)
