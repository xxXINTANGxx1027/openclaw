# 让阿信能在你电脑上操作、看、读

当阿信（OpenClaw 助手）仍然无法在你电脑上执行命令、读取文件或通过浏览器“看”页面时，按下面清单逐项检查。

## 1. 本机「操作」权限（exec）

- **配置**：`~/.openclaw/openclaw.json` 中需有  
  `"tools": { "exec": { "host": "gateway", "security": "full", "ask": "off" } }`  
  已配置则无需改。
- **审批**：`~/.openclaw/exec-approvals.json` 中 `defaults` 和 `agents.main` 的 `security` 应为 `"full"`，`ask` 为 `"off"`。已配置则无需改。
- **网关**：必须**先停再启**网关后，上述配置才会生效：
  ```bash
  openclaw gateway stop
  openclaw gateway run --bind loopback --port 18789
  ```
  保持运行网关的终端不要关。

## 2. macOS 系统权限（否则读不了文件、也难“操作”）

阿信是通过**跑网关的那个程序**在你电脑上读文件、执行命令的。  
若你用**终端**跑 `openclaw gateway run`，就要给**终端**授权；若用 **OpenClaw 应用**跑网关，就给 **OpenClaw** 授权。

### 2.1 完全磁盘访问权限（必做）

1. 打开 **系统设置 → 隐私与安全性**
2. 点 **完全磁盘访问权限**
3. 若列表里已有 **Terminal**（或 iTerm / OpenClaw），只需把该行右侧**开关打开**；若没有，点 **+**，在「应用程序 → 实用工具」里选 **终端** 添加后再打开开关
4. （可选）若要用 Chrome 扩展让阿信“看”网页，可顺便把 **Google Chrome** 的开关也打开
5. **完全退出**该应用（终端或 OpenClaw），再重新打开，再启动网关

未开「完全磁盘访问」时，阿信无法读取 `~/Documents`、`~/Desktop`、`~/Downloads` 等目录下的文件，执行命令也可能受限。

### 2.2 让阿信“看到并直接操作”电脑里的 App（辅助功能 + 屏幕录制）

若你希望阿信不仅能读文件、跑命令，还能**看到你电脑上的 App 界面**（如 Notion 桌面版、Finder）并**直接操作**（点击、输入），需要再开两项权限，且**最好用 OpenClaw Mac 应用跑网关**（或把本机配对为节点）：

1. **系统设置 → 隐私与安全性** 里：
   - **辅助功能**：添加 **OpenClaw**（或你用来跑网关的 Terminal），并打开开关  
     → 允许自动化/控制其他 App 的界面
   - **屏幕录制**：添加 **OpenClaw**（或 Terminal），并打开开关  
     → 允许截图/录屏，阿信才能“看到”画面

2. **用 OpenClaw Mac 应用跑网关**（推荐）：  
   安装并打开 **OpenClaw.app**，在应用里启动网关并保持运行；把上述权限都给 **OpenClaw**。这样“完全磁盘访问 + 辅助功能 + 屏幕录制”都在同一个进程上，阿信在本机执行、看屏、操作 UI 都会生效。

3. **或本机作为节点**：若网关在别处跑，可在本机装 OpenClaw Mac 应用，连接到同一网关并**配对为节点**；把辅助功能、屏幕录制给 **OpenClaw**，网关即可通过该节点对你的 Mac 做屏幕截图和 `system.run`。

详见：[macOS 权限](https://docs.openclaw.ai/platforms/mac/permissions)、[Mac 远程节点](https://docs.openclaw.ai/platforms/mac/remote)。

## 3. 「读」Notion 等文件

- **方式 A（推荐）**：在 Notion 里把页面**导出为 Markdown 或 PDF**，记下保存路径（如 `/Users/xt/Documents/Notion_Exports/page.md`），在 WhatsApp 里告诉阿信：「请读取 `/Users/xt/.../xxx.md` 并总结」。  
  前提：已完成上面第 2 步（完全磁盘访问），且网关已重启。
- **方式 B**：把要读的内容**复制粘贴**到对话里发给阿信。

## 4. 「看」Notion 页面（浏览器 + Chrome 扩展）

阿信不能直接“看到”你屏幕，只能通过 **OpenClaw Browser Relay** 扩展，把你 Chrome 里**当前标签页**的内容传给网关。需要以下几步：

1. **安装扩展**（在跑 OpenClaw 的本机执行）：

   ```bash
   openclaw browser extension install
   openclaw browser extension path
   ```

   在 Chrome 打开 `chrome://extensions` → 开发者模式 → 加载已解压的扩展程序 → 选择上一步打印的目录。

2. **设置扩展**：点扩展的 **Options**，填写：
   - **Port**：默认 `18792`
   - **Gateway token**：与 `~/.openclaw/openclaw.json` 里 `gateway.auth.token` 一致

3. **配置**：`~/.openclaw/openclaw.json` 中要有 `"browser": { "enabled": true }`（已配置则无需改）。  
   若刚改过配置，需**重启网关**（见第 1 步）。

4. **使用**：在 Chrome 打开 Notion 页面 → 点击工具栏里的 **OpenClaw Browser Relay** 图标，把**当前标签页**挂上（图标变亮/ON）。  
   然后在 WhatsApp 里对阿信说：「请用 browser 看一下我当前挂上的 Notion 页面」或类似话术。

### 4.1 扩展连不上 / 阿信看不到页面时

- **扩展图标显示 `!`**：表示连不上本机 relay，或 Gateway token 错误。
  1. 确认**网关正在运行**（终端里 `openclaw gateway run --bind loopback --port 18789` 没关）。
  2. 打开扩展 **Options**，确认：
     - **Port**：`18792`（网关 18789 时，relay 默认是 18792）。
     - **Gateway token**：必须和 `~/.openclaw/openclaw.json` 里 `gateway.auth.token` **完全一致**（整段复制，不要多空格或少字符）。
  3. 保存后刷新 Notion 标签页，再点一次扩展图标，看是否变成 **ON**。

- **已经是 ON 但阿信说看不到**：
  1. 确认是**当前这个标签页**点的 ON（每个标签页都要单独挂一次）。
  2. 在 WhatsApp 里明确说：「用 browser 工具、profile chrome，对当前挂上的标签页做一次 snapshot，并把结果总结发给我」。
  3. 若仍失败，看运行网关的终端里是否有报错（例如 `browser`、`relay`、`CDP`）。

- **未安装扩展**：在终端执行 `openclaw browser extension install`，再用 `openclaw browser extension path` 得到的路径，在 Chrome → `chrome://extensions` → 加载已解压的扩展程序。

详见：[Chrome Extension](https://docs.openclaw.ai/tools/chrome-extension)、[Browser](https://docs.openclaw.ai/tools/browser)。

## 5. 快速自检

- **操作**：在 WhatsApp 发「运行 `ls ~` 并把结果发给我」。若阿信能回复目录列表，说明 exec 和系统权限正常。
- **读**：导出一个 Notion 页面到 `~/Documents/test.md`，发「读取 `/Users/xt/Documents/test.md` 并总结」。若阿信能总结内容，说明读权限正常。
- **看**：Chrome 打开 Notion → 点击扩展挂上标签页 → 发「用 browser 看一下当前页面并总结」。若阿信能描述页面内容，说明浏览器 relay 正常。

---

若仍不行，请把**网关所在终端的报错**或**阿信的回复原文**贴出来，并说明你做完了上面哪几步（是否已开完全磁盘访问、是否已重启网关、是否已装扩展并挂上标签页）。
