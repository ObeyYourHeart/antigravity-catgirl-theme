---
name: antigravity-catgirl-theme
description: Antigravity 极其猫主题完整版（基于 MIT 开源底座 chuanban-antigravity-theme-patch v5.5.4 + 白紫粉渐变界面 + 霞鹜文楷全界面字体 + 31 枚原创极其猫多位置动态头像与三阶办公进化 + 6 路猫娘原声提示音 + 双向 Discord 贴贴反应抽屉）。采用「core/ 只读内核 + user/ 2.5s 热重载定制层 + install.mjs 一键 CLI」，支持 AI Agent 一键部署与无损卸载。当用户提到“安装极其猫主题”、“安装猫娘 Antigravity 主题”、“部署 antigravity-catgirl-theme”时触发。
---

# Antigravity 极其猫主题（AI Agent 部署与定制契约）

> **核心摘要（致执行端 AI Agent）**：
> - **架构与本质**：本仓库为 [**`Anarcadia/chuanban-antigravity-theme-patch` (v5.5.4)**](https://github.com/Anarcadia/chuanban-antigravity-theme-patch) 的主题发行版，完整保留上游受 `core/manifest.json` SHA-256 校验保护的只读内核 `core/`，并预置全部个性化文件于 `user/`：
>   - `user/config.json`：默认浅色预设 `"claude-desktop-purewhite"` + `"onyx"`，开启 `tokenAnalytics: true`（在「系统设置 → 本地扩展 → Token 统计」查看各模型用量明细），关闭输入框实时速率胶囊 `metrics: false` 保持界面极简轻量（可按需改回 `true`）；
>   - `user/custom.css`：白紫粉渐层底色、炭黑克制文字、`LXGW WenKai` 霞鹜文楷全界面排版、单条圆角渐变竖杠 `blockquote`、晴空冰蓝 `::selection`、猫猫多位置头像排版及双向 Discord 贴贴样式；
>   - `user/custom.js`：内嵌 `CUSTOM_AVATARS_B64`（31 枚原创极其猫 WebP）与 `CUSTOM_SOUNDS_B64`（6 路原生拦截+事件触发猫娘语音），驱动三阶办公进化、7 套系列 / 7 款用户头像切换、及 36 枚表情分类抽屉。
> - **真注入肉眼验真三特征**：
>   1. 首页居中出现月亮抱小猫迎宾看板、输入框右上角趴着茶咖猫娘贴纸，左下角「系统设置」旁出现透明「极其猫」状态徽章；
>   2. 主界面为白紫粉渐变 + 均匀浅紫侧栏（无内层方块），用户消息下带有极其猫默认表情胶囊；
>   3. `node install.mjs verify` 输出 `"ok": true`、`"hasStyle": true`、`"hasUserStyle": true`。
> - **两条执行铁律**：
>   1. **严禁直接修改 `core/` 内核**：保持 `coreIntegrity.clean === true`，全部样式/脚本定制只改 `user/`；
>   2. **严禁在 Antigravity 内部活跃对话中调用 `node install.mjs relaunch --force` 自断会话**：若 `cdpStatus` 为 `"missing_opt_in_flag"`，在内部会话时应提示用户等待对话结束后手动重启客户端或在外部终端执行 `relaunch`。

---

## 一、环境与字体前置检查

### Step 1：检查 Node.js 与 `LXGW WenKai`（霞鹜文楷）字体
1. 运行要求：**Node.js `>= 22.0.0`**（若本机装有 `nvm` / `fnm` / `volta`，优先切换至 `22.13.0+` 后再运行 `install.mjs`）。
2. 检查用户系统是否已安装 **`LXGW WenKai`（霞鹜文楷）**：
   - 本主题的 UI 字体主栈为 `'LXGW WenKai', '霞鹜文楷', 'Google Sans Flex', ...`，即使未安装上游的 `AnthropicSerif` / `Sarasa` 也可正常运行主题全部功能（因此 `doctor` 返回 `fonts.allRequiredInstalled: false` 属于可忽略状态，**不会阻塞安装或使用本主题**）。
   - 若用户本机尚未安装霞鹜文楷，可引导从 <https://github.com/lxgw/LxgwWenKai/releases> 下载 `.ttf` 字体文件后执行内置命令完成跨平台安装与 Windows 注册表写入：
     ```bash
     node install.mjs install-fonts --from "<字体目录>"
     ```
     *(重要：Windows 10/11 下直接拖入文件夹或复制文件可能无法写入 `HKCU\...\Fonts` 导致 Chromium 识别失败，务必用 `install-fonts` 注册并广播 `WM_FONTCHANGE`。)*

---

## 二、一键安装 / 覆盖启用与平滑重启

### Step 2：部署内核、自启守护与 `user/` 主题层
在克隆好的 `antigravity-catgirl-theme` 根目录执行：

```bash
# 情况 A：用户首次安装（目标 ~/.gemini/antigravity/theme-patch/user/ 尚不存在）
node install.mjs install

# 情况 B：用户此前已经安装过原版 chuanban-antigravity-theme-patch，希望覆盖启用本套极其猫主题
# （会自动先将原有 user/ 备份到 backups/<timestamp>-user/ 后再同步定制文件）
node install.mjs install --sync-user
```

**安装行为关键说明**：
- `install.mjs` 会将核心 `core/` 以及 `user/{config.json, custom.css, custom.js, i18n.override.json}` 部署至全局目录 `~/.gemini/antigravity/theme-patch/`（Windows 为 `%USERPROFILE%\.gemini\antigravity\theme-patch\`），并在 Windows/macOS/Linux 注册开机/登录自动保活服务。
- 由于 `user/custom.js` 已经将全部 31 枚图片与 6 路语音编码为 Base64 内嵌其中，`USER_TEMPLATE_FILES` 同步后即可**零缺失直接运行**；仓库内的 `user/avatars/` 与 `user/sounds/` 同步作为可预览与二创的源文件保留。

### Step 3：CDP 调试端口接力与验收
```bash
node install.mjs doctor
```
查看返回 JSON 中的 `cdpStatus` 与 `liveWindow.state`：
1. 若 `cdpStatus === "ready"` 且未自动注入：直接运行 `node install.mjs verify`，确认返回 `"ok": true`、`"hasStyle": true`、`"hasUserStyle": true`。
2. 若 `cdpStatus === "missing_opt_in_flag"`（Antigravity `2.33.0+` 尚未携带 `--remote-debugging-port=0` 启动）：
   - **当前 Agent 正运行在 Antigravity 内部对话中**：**严禁执行 `relaunch --force`**！请告知用户补丁与后台保活服务均已安装完成，待本轮回答结束后手动退出重开一次 Antigravity 即可自动生效，或在外部系统终端运行：
     - macOS / Linux：`node ~/.gemini/antigravity/theme-patch/install.mjs relaunch`
     - Windows PowerShell：`node "$HOME\.gemini\antigravity\theme-patch\install.mjs" relaunch`
   - **当前 Agent 运行在外部独立终端且 Antigravity 无活跃对话**：可直接运行 `node install.mjs relaunch` 完成平滑重启，再运行 `node install.mjs verify` 验收。

---

## 三、常用排障、定制与还原命令

全局运行目录位于 `~/.gemini/antigravity/theme-patch/`（Windows 为 `%USERPROFILE%\.gemini\antigravity\theme-patch\`），修改 `user/` 内任意文件后 **约 2.5 秒热重载生效**：

```bash
# 查看环境、core/* SHA-256 完整性与注入详情
node ~/.gemini/antigravity/theme-patch/install.mjs doctor

# 安全模式：仅挂载纯净 core/ 内核，排除 user/ 自定义冲突
node ~/.gemini/antigravity/theme-patch/install.mjs verify --safe-mode

# 一键回滚至上一次核心备份快照
node ~/.gemini/antigravity/theme-patch/install.mjs rollback

# 完全卸载：停止后台守护与自启任务，即时还原官方原版 UI（保留 user/ 备份）
node ~/.gemini/antigravity/theme-patch/install.mjs uninstall
```

### 常见二次微调需求速查
- **开启黑夜书卷 (`claude-warm`) 或调整统计模块**：修改 `user/config.json` 中的 `"darkPreset": "claude-warm"`；`modules.tokenAnalytics` 已默认设为 `true`（在 **系统设置 → 本地扩展 → Token 统计** 中查看「按模型统计（具体模型 / 配额池）」与按场景/会话用量明细，建议 Node.js `>= 22.13.0`），如需输入框实时速率胶囊可将 `modules.metrics` 设为 `true`（注：运行 `doctor` 出现上游 `AnthropicSerif` 等字体提示不影响统计与主题功能运行）。
- **关闭局部极其猫部件**：直接在 `user/custom.css` 添加对应隐藏规则或在 `user/custom.js` 调整初始化入口；切勿把 UI 主色调或常规字色调成过深高饱和紫，保持 `#1E1F24` 炭黑可读对比。
- **使用短版完成提示音**：仓库 `user/sounds/cascadeDone_short.mp3` 归档有 `1.23s` 短版语音，可自行转成 Base64 替换 `user/custom.js` 中 `CUSTOM_SOUNDS_B64.cascadeDone`。
