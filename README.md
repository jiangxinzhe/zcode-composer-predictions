# ZCode Composer Predictions

在 ZCode 桌面客户端的输入框里显示“下一句建议”：一轮回复结束后，如果草稿为空，输入框里会出现灰色提示；按 **Tab** 接受，按 **Esc** 忽略（忽略后可用 **Alt+Z** 或 ↺ 按钮找回）。思路参照 DSH 的 [`dsh-plugin-composer-predictions`](https://github.com/boshihaihai/dsh-plugin-composer-predictions)，但 ZCode 的插件清单没有客户端 UI 能力，所以这是一个**客户端注入 mod**，不是插件市场里的插件。

![输入框幽灵提示演示](docs/demo.png)

> 演示图使用插件真实的 overlay 渲染，非真实会话数据。

## 功能

- 一轮 assistant 回复结束后，在空输入框里显示灰色建议；
- **Tab** 把建议写入 Lexical 草稿，**Esc** 忽略；
- 开始输入、切换会话、关闭开关时自动清除；
- 右下角 ✦ 按钮或 `Alt+P` 快速开关；
- 建议内容跟随当前会话语言和上下文；
- 建议只在草稿为空时请求，不会在你已经打字时浪费模型请求。

## 环境要求

- Windows 或 macOS 上的 **ZCode 桌面客户端**（当前在 Windows + ZCode 3.15.3 实测）；
- **Python 3.8+**；
- 能访问 ZCode 当前会话使用的模型 provider（helper 会读取 ZCode 自己的 provider 配置）。

## 安装

### 方式一：下载 Release（推荐）

打开 [Releases](https://github.com/jiangxinzhe/zcode-composer-predictions/releases/latest)，下载最新版本（示例为 v0.1.2）：

- `zcode-composer-predictions-v0.1.2.zip`（Windows / macOS 通用）
- 或 `zcode-composer-predictions-v0.1.2.tar.gz`（macOS / Linux 习惯用 tar.gz）

解压后进入目录，运行：

```bash
python install.py
```

Release 页面上的 `SHA256SUMS.txt` 里有安装包校验值，可自行核对。

### 方式二：从源码安装

```bash
git clone https://github.com/jiangxinzhe/zcode-composer-predictions.git
cd zcode-composer-predictions
python install.py
```

### 安装器会做什么

安装器会做四件事：

1. 自动探测 ZCode 的 `app.asar`（默认 `D:\ZCode\resources\app.asar`，也可用 `--asar` / `--root` 指定）；
2. 把运行时复制到 `~/.zcode/zcode-composer-predictions/`；
3. 在 `app.asar` 的主入口 `out/main/index.js` 尾部追加一行 loader 的 dynamic import；
4. 生成 `config.json`，并把当前 Python 解释器写进 `pythonPath`。

安装器不会覆盖已有的 `config.json`，只补缺失字段。

### 退出并重启 ZCode

安装完成后**完全退出 ZCode，再重新打开**（不是只关窗口；确保托盘/后台进程也退出）。

如果安装时 ZCode 正在运行，Windows 可能不允许替换被占用的 `app.asar`。这时安装器会启动一个独立的 finalizer 监视 ZCode 退出：

1. 正常退出 ZCode；
2. **等 5 秒左右**再重新打开，给 finalizer 时间完成替换；
3. 重开后建议功能生效。

如果重开后没有生效，说明 finalizer 没赶上。**在 ZCode 完全关闭的状态下**双击运行时目录里的 `finalize.cmd`，或执行：

```bash
python "$HOME/.zcode/zcode-composer-predictions/patch_install.py" install --finalize
```

finalizer 的日志在 `~/.zcode/zcode-composer-predictions/finalize.log`。看到 `patched app.asar successfully` 就说明 asar 已经替换完成。

### 验证

1. 发一条短消息，等回复结束；
2. 点一下空的输入框，应该出现灰色建议；
3. 按 **Tab** 应填入草稿，按 **Esc** 应消失；
4. 输入任意字符，建议应消失；
5. 点右下角 ✦ 或按 `Alt+P`，确认开关能关闭/开启。

运行日志在 `~/.zcode/zcode-composer-predictions/zcp.log`，能看到 `predicting` / `suggestion shown` 或具体错误。

## 配置

配置文件：`~/.zcode/zcode-composer-predictions/config.json`（Windows 下通常是 `C:\Users\<你>\.zcode\zcode-composer-predictions\config.json`）。

| 字段 | 说明 |
|---|---|
| `enabled` | 总开关，默认 `true` |
| `pythonPath` | 运行 helper 的 Python 绝对路径，安装器会自动写入 |
| `dbDir` | 会话数据库目录；留空 = `~/.zcode/cli/db` |
| `predict.providerId` / `modelId` | 留空 = 跟随当前会话的模型；可在 ✦ 设置面板直接选，也可手工指定 |
| `predict.fallbackProviderId` / `fallbackModelId` | 备用预测 provider：会话模型无法用于预测时（如账号套餐型 provider）自动改用它，见下文 |
| `predict.maxChars` | 建议长度上限，默认 160 |
| `predict.maxTranscriptChars` | 发给模型的对话上限，默认 12000 字符 |
| `predict.maxMessageChars` | 单条消息截断上限，默认 4000 字符 |
| `predict.timeoutMs` | 模型请求超时，默认 30 秒 |
| `predictRetryMs` | 预测失败后的重试间隔，默认 15 秒 |
| `predictMaxAttempts` | 同一条消息最多重试次数，默认 3 |
| `debug` | 写入更详细的日志 |

指定预测模型的例子（把 `your-provider` / `your-model` 换成你 ZCode 里实际存在的 provider id 和 model id；留空则跟随当前会话）：

```json
{
  "predict": {
    "providerId": "your-provider",
    "modelId": "your-model"
  }
}
```

### 在界面里选预测模型

点击输入框右下角的 ✦，面板里有一项「预测模型」：

- **跟随会话模型（默认）**：用当前会话自己的模型预测，等价于把 `providerId` / `modelId` 留空；
- **预设模型**：列出 `provider_config.json` 里所有可直连的 provider 及其模型，选中即固定使用；
- **自定义…**：供应商从上述列表选，模型 id 手工填（有些反代接受列表外的别名）。

选择会写回 `config.json` 的 `predict.providerId` / `modelId`，helper 下一次预测就生效，不用重启。只能选有 `baseUrl` + `apiKey` 的 provider——`account:*` 这类套餐型不在列表里，它们无法被外部 helper 直接调用。

面板只对当前这台机器生效；`fallbackProviderId` 仍需要手工编辑 `config.json`。

### 让预测在“任何会话”里都能工作

跟随会话模型有一个前提：该 provider 必须有 helper 能直接调用的 `baseUrl` + `apiKey`。**内置账号套餐型 provider（id 形如 `account:...`，比如登录后赠送的套餐）不满足**——它的凭证加密存在 ZCode 应用内部，外部 helper 拿不到，这类会话里预测会一直失败（日志报 `provider ... has no baseUrl`）。

两种解法：

1. **固定预测模型**（上面的例子）：所有会话统一用一个便宜的自定义 provider；
2. **备用 provider**（推荐）：平时仍跟随会话模型，只有当会话模型无法用于预测时才切换：

```json
{
  "predict": {
    "fallbackProviderId": "your-provider",
    "fallbackModelId": "your-model"
  }
}
```

`fallbackModelId` 留空时会沿用会话的模型 id（要求备用 provider 提供同名模型）；预测结果里的 `"usedFallback": true` 表示本次走了备用。

helper 会从以下位置找 provider 配置：`ZCODE_DATA_BASE_DIR/.zcode/v2/provider_config.json`、`~/.zcode/v2/provider_config.json`、`~/.zcode/cli/config.json`。它按 ZCode 自己的 provider 配置发请求，不经过 ZCode 的内部接口。

## 手工测试 helper

```bash
cd ~/.zcode/zcode-composer-predictions
python predict_helper.py status  --session sess_xxx --pretty
python predict_helper.py predict --session sess_xxx --dry-run --pretty
```

`status` 返回 `state: complete` 才表示一轮已结束。`predict --dry-run` 只打印 transcript 和提示词，不调模型；去掉 `--dry-run` 才会实际请求。

## 卸载

```bash
python install.py --remove
```

只剥离本工具的注入行，不影响其它工具（例如 token 用量状态栏）的注入行。加 `--purge` 会同时删除运行时目录。

建议在 ZCode 完全关闭时卸载；如果正在运行，`app.asar` 可能被锁，卸载会失败并提示你退出后重试。

## 更新

### 如果你是 git clone 装的

```bash
cd zcode-composer-predictions
git pull
python install.py          # 同步运行时 + 更新 asar 注入行
```

### 如果你是下载 Release 解压装的

不用重新下载安装包，直接**在运行时目录**重跑安装器即可。运行时目录是 `~/.zcode/zcode-composer-predictions/`：

```bash
python ~/.zcode/zcode-composer-predictions/install.py
```

（Windows 下路径通常是 `C:\Users\<你>\.zcode\zcode-composer-predictions\install.py`）

`install.py` 会做三件事：

1. 把本目录的源码同步到运行时副本；
2. 更新 `app.asar` 里的注入行（指向运行时副本）；
3. 处理 ZCode 正在运行时的 `app.asar` 锁定（退出后自动替换）。

改的是注入行指向的**运行时文件**版本，升级后**完全退出并重启 ZCode** 生效。`overlay.js` 开了热更新的话，改完大概 2 秒自动生效；主进程 loader 或 helper 升级则需要重启。

### 确认版本

重启后看日志：

```bash
tail -20 ~/.zcode/zcode-composer-predictions/zcp.log
```

应出现 `loaded v0.1.6`。也可以直接看版本号：

```bash
grep 'VERSION' ~/.zcode/zcode-composer-predictions/predict_helper.py
```

### v0.1.6 的变化

- **误忽略后可以找回建议**：按 Esc、开始打字或清空草稿导致建议消失后，它会留在本地缓存里，可以随时还原——不重新请求模型、不产生费用。
  - **Alt+Z**：直接还原刚才那条建议；只要没有换会话、也没有出现新的建议，就一直有效；
  - **↺ 恢复**：忽略后提示条位置会出现一个小按钮，30 秒内点击即可还原；超时只隐藏按钮，Alt+Z 仍然可用。
  - 还原条件是输入框为空、且仍是同一会话；按 Tab 接受后不再缓存，换会话或新建议出现会作废旧缓存。
- 本版只改 `overlay.js`，**部署后不需要重启 ZCode**（overlay 有热更新）。

### v0.1.5 的变化

- **修复 `anthropic-messages` 类型 provider 的请求地址**：当 provider 的 `baseUrl` 已经带 `/v1`（例如 `https://api.apigoto.com/v1`）时，之前会拼成 `/v1/v1/messages`，请求返回 `404 page not found`、界面不再出建议。现在会正确拼成 `/v1/messages`。
- 只改了 helper，升级后重启 helper 即可（kill 掉常驻 helper 会自动拉起），不必重启 ZCode。

### v0.1.4 的变化

- **打开设置面板时刷新模型列表**：在 ZCode 里新增或修改 provider 后，点一下 ✦ 面板即可看到最新模型，不用重启客户端。刷新按窗口节流（5 秒内最多一次），面板打开期间不会覆盖你刚做的选择。
- 面板状态行在模型列表未就绪时给出提示。

### v0.1.3 的变化

- **界面里可选预测模型**：✦ 设置面板新增「预测模型」，可选“跟随会话模型”（默认）、`provider_config.json` 里任一可直连 provider 的模型，或自定义供应商 + 手填模型 id。选择写回 `config.json`，下一次预测即生效，无需重启。
- helper 新增 `models` 命令（`predict_helper.py models --pretty` 可手工查看列表），只返回有 `baseUrl` + `apiKey` 的 provider。
- 面板状态行会显示当前生效的模型来源（跟随会话 / `provider / model`）。

### v0.1.2 的变化

- **备用预测 provider（`predict.fallbackProviderId` / `fallbackModelId`）**：会话模型无法用于预测时（典型场景：内置账号套餐型 provider，凭证加密在应用内、没有可直接调用的 baseUrl/apiKey），自动改用备用 provider，预测在任何会话里都能出；未配置备用时，错误提示会明确给出配置建议。
- 预测结果新增 `"usedFallback"` 字段，方便确认本次是否走了备用 provider。
- README 补充“让预测在任何会话里都能工作”的说明与账号套餐型 provider 的常见问题。

### v0.1.1 的变化

- 预测请求遇到网络/超时等瞬时错误时，最多重试 3 次（间隔 15 秒），不再把这一轮永久跳过；确定性的 `SKIP`/无内容仍会记住，不会反复请求。
- 模型响应加了 64KB 大小上限，异常 provider 不会把超大 body 读进内存。
- 首次运行仍默认开启，✦ / `Alt+P` 可随时关闭。

## 常见问题

**重启后没有灰色建议**

- 先看 `finalize.log` 是否出现 `patched app.asar successfully`；
- 再看 `zcp.log` 是否有 `loaded v0.1.2`、`helper started`、`predicting`；
- 确认回复结束后输入框是空的，且没有正在输入；
- 用 `predict_helper.py status --session <id>` 确认 `state: complete`；
- 如果日志里是 `provider ... not found`，在 `config.json` 里显式指定 `predict.providerId` 和 `modelId`。

**用账号套餐（登录赠送的套餐）的会话不出建议**

日志里反复出现 `provider 'account:...' has no baseUrl`。这是预期行为：账号套餐的凭证加密在 ZCode 应用内部，helper 无法直接调用它。按上文[让预测在“任何会话”里都能工作](#让预测在任何会话里都能工作)配置固定模型或备用 provider 即可。

**`replace failed` / `WinError 5 拒绝访问`**

ZCode 还在运行，`app.asar` 被占用。完全退出 ZCode 后运行 `finalize.cmd`，或执行上面的 `patch_install.py install --finalize`。

**`python` 找不到 / helper 起不来**

把 `config.json` 里的 `pythonPath` 改成 Python 的绝对路径，例如：

```json
{ "pythonPath": "C:\\Users\\you\\AppData\\Local\\Python\\pythoncore-3.14-64\\python.exe" }
```

**Tab 填入后发送按钮没亮**

这是 Lexical 状态没有同步的迹象。保留 `zcp.log` 并开 issue；目前可以先手动在填入的文字后按一下空格再发送。

**ZCode 升级后失效**

ZCode 升级会用新的 `app.asar` 覆盖注入行，重跑一次 `python install.py` 即可。

## 风险与边界

- **非官方注入**：修改 `app.asar` 属于客户端 mod，依赖当前 `EmbeddedAsarIntegrityValidation=0`；官方一旦启用完整性校验或改动入口结构，注入会失效。
- **升级即失效**：每次 ZCode 升级后需要重跑安装器。
- **隐私**：建议会把最近几轮对话发给所选 provider。不要把敏感项目的会话交给不可信的模型；可以随时用 ✦ 或 `Alt+P` 关闭。
- **成本**：每次建议 = 一次模型请求。默认跟随会话模型，建议在配置里换成便宜的 flash 模型。
- **远程会话**：v0.1 只支持本机 SQLite 里的会话；ZCode 连接远端 zcode-server 时本地库没有对话，不会出建议。
- **多窗口/分屏**：主进程按窗口的 active session 推送；输入框优先选当前聚焦的编辑器，其次是窗口里最靠下的编辑器。极端分屏布局可能选错输入框，先只用单窗口。
- **中文输入法**：组合输入期间不会显示或接受建议。

## 结构

```
install.py              安装/卸载入口（探测 asar、部署运行时、调 patch）
patch_install.py        asar 注入/剥离（复用 token 状态栏的 asar 读写思路）
finalize_on_exit.py     运行中无法替换 asar 时，等 ZCode 退出后完成替换
inject-main.cjs         Electron 主进程 loader：注入、会话跟随、DB 监听、调 helper
overlay.js              渲染进程 UI：ghost text、Tab/Esc、设置面板
predict_helper.py       读 SQLite、判断轮次、拼提示词、调 OpenAI/Anthropic 兼容接口
config.example.json     配置模板
docs/demo.html          演示页（使用真实 overlay 渲染）
docs/demo.png           README 演示图
test/                   单元测试与 composer 冒烟页
```

`finalize.cmd` 由安装器在运行时目录生成，不放在仓库里。

## 致谢 / License

- 交互概念来自 [boshihaihai/dsh-plugin-composer-predictions](https://github.com/boshihaihai/dsh-plugin-composer-predictions)（MIT）。
- asar 注入/重打包思路来自 [xhwxt/zcode-token-usage-statusbar](https://github.com/xhwxt/zcode-token-usage-statusbar)（MIT）。
- 本项目 MIT，见 `LICENSE`。
