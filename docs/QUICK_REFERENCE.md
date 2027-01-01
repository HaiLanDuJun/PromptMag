# PromptMag 快速参考

本文汇总 PromptMag 常用快捷键、本地数据目录、出弹模式与开发打包命令。完整功能说明请返回 [README.md](../README.md)。

## 默认快捷键

| 快捷键 | 作用 | 说明 |
| :--- | :--- | :--- |
| `Alt+Q` | 呼出 / 隐藏悬浮窗 | 全局快捷键 |
| `Alt+V` | 弹出待办提示词 | 按当前出弹模式自动粘贴至光标处并标记已用 |
| `Alt+Z` | 呼出收藏 / 账号弹窗 | 全局独立快捷键，弹窗内 `Tab` 切换双 Tab，主窗口内也可用于快速切换视图 |
| `Ctrl+Enter` | 入队 / 保存修改 | 编辑器内提交新任务或保存编辑 |
| `Ctrl+Tab` / `Ctrl+M` | 快速切换弹夹 | 支持 `Ctrl+Shift+Tab` 反向轮转（可在设置中自定义） |
| `Ctrl+1` ~ `Ctrl+9` | 数字键直达弹夹 | 在支持场景下快速切换到对应弹夹 |

> 收藏 / 账号独立弹窗内：`Enter` 自动填充（账号 → `Tab` → 密码），`Shift+Enter` 仅填账号，`Ctrl+Enter` 仅填密码，`Space` 临时显隐密码（10 秒自动恢复掩码）。

## 出弹模式

| 模式 | 规则 | 适用场景 |
| :--- | :--- | :--- |
| 霰弹枪（默认） | FIFO 先进先出 | 按录入顺序依次推进待办任务 |
| 左轮 | 随机挑选 | 从待用提示词中随机抽取一条 |
| 手枪 | LIFO 后进先出 | 优先弹出最新保存的提示词 |

## 本地数据目录 (`~/.prompt-mag/`)

| 路径 | 用途 |
| :--- | :--- |
| `data.json` | 弹夹队列、收藏记录、设置项及 DPAPI 加密后的账号条目 |
| `images/` | 粘贴或拖入的本地截图文件（孤儿图片自动清扫，收藏引用与 1 小时内文件受保护） |
| `texts/` | 长文本自动转存生成的 `text_<时间戳>_<序号>.txt` 锚点文件 |
| `logs/main-YYYY-MM-DD.log` | 按自然日轮转的运行诊断日志，最多保留 7 天 |

## 开发与打包命令

```bash
# 开发模式（Vite + Electron）
npm run electron:dev

# 仅构建前端资源
npm run build

# 使用已构建产物启动 Electron
npm run dev:static

# 重新生成应用图标
npm run icon

# 打包 Windows 安装版与绿色版（输出至 installer/）
npm run dist

# 仅打包绿色便携版
npm run dist:portable
```
