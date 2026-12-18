# 反重力 · 极其猫主题（Antigravity Catgirl Theme）

[![License: MIT](https://img.shields.io/badge/License-MIT-C084FC.svg)](LICENSE)
[![Base Engine](https://img.shields.io/badge/Upstream_Core-chuanban_v5.5.4-F472B6.svg)](https://github.com/Anarcadia/chuanban-antigravity-theme-patch)
[![Antigravity](https://img.shields.io/badge/Antigravity-2.34.0%2B-8E6BC9.svg)](https://github.com/ObeyYourHeart/antigravity-catgirl-theme)
[![Node.js](https://img.shields.io/badge/Node.js-%3E%3D22.0.0-339933.svg)](https://nodejs.org/)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-93C5FD.svg)](README.md)

基于 MIT 开源项目 [**`Anarcadia/chuanban-antigravity-theme-patch` (v5.5.4)**](https://github.com/Anarcadia/chuanban-antigravity-theme-patch) 打造的 **Google Antigravity 极其猫主题定制完整版**：  
白紫粉柔光渐变界面 + 全局 **霞鹜文楷 (`LXGW WenKai`)** + **31 枚原创「极其猫」多位置动态头像（含办公三阶进化）** + **6 路原创猫娘原声提示音** + **双向 Discord 风格猫猫贴贴反应（36 枚分类表情）**。  
纯运行时本地 CDP 无损热注入，不修改客户端 `.asar` 与系统签名，零第三方 npm 依赖，克隆本仓库一条命令即可直接装好全套体验！

> 供 AI Agent（Antigravity / Claude Code / Codex / Cursor）读取的一键部署契约位于仓库根目录 **[`SKILL.md`](SKILL.md)**。

---

## 🖼️ 实机效果预览

### 1. 迎宾首页与干净可读的白紫粉渐变界面
> `#FFFDFE → #F5EEFE → #FDEBF4` 白紫粉柔光底色、统一的 `#F6EFFD` 无方框主侧栏、炭黑高对比正文（克制不发紫）、月云怀抱小猫迎宾看板、输入框右上角趴沿茶咖猫娘贴纸，全界面采用「霞鹜文楷」与代码等宽独立分离排版。

![欢迎首页实机预览](assets/preview-welcome.png)

### 2. 办公三阶自动进化 × 圆角引用框 × 晴空冰蓝选中高亮
> Agent 运行期间会根据耗时自动切换三种工作程度，侧栏底部实时滚动秒数：
> - **`0–4s` · `极其猫 · 办公 Lv.1`**：认真戴眼镜敲彩虹键盘
> - **`5–15s` · `极其猫 · 狂敲 Lv.2`**：皱眉小汗滴 + 手部残影 + `</>` 星火节拍弹跳
> - **`16s+` · `极其猫 · 爆肝 Lv.3`**：星星眼 + 四重极速虚影 + 全息浮窗 + 热咖啡续命
>
> Markdown 引用框采用单条 `3px` 圆润渐变竖杠（`#C4B5FD → #F5A9B8`）与昼夜双模式精修，文字复制选中采用晴空冰蓝高亮。

![三阶爆肝办公态实机预览](assets/preview-working-lv3.png)

### 3. 双向 Discord 风格「极其猫贴贴」与 36 枚分类表情抽屉
> - **极其猫给你的发言贴表情**：执行中实时显示 `琢磨中` / `狂敲中` / `爆肝冲`，结束后按消息语境自动落定 2～3 枚猫猫反应胶囊（悬停会弹出猫猫此刻的想法小气泡），左键还能 Discord 式 `+1` 点赞。
> - **你也能给极其猫回贴表情**：点击回复下方 `😺+ 贴表情` 或快捷表情即可携你的咖啡猫小头像回敬贴贴，再次悬停还会触发猫猫专属害羞/开心回应气泡，完整记录持久化于本地 `localStorage`。

![双向 Discord 表情贴贴与 36 枚分类抽屉预览](assets/preview-discord-emoji.png)

### 4. 左键切 7 套猫猫系列 · 右键换 7 款个人头像 · 设置弹窗精修
> - 点击主侧栏左下角透明胶囊徽章：**左键**轮换 7 套日常情景皮肤（`茶咖日常 / 打字专心 / 火力全开 / 喝茶摸鱼 / 咖啡时光 / 针织日常 / 星辰新绘`），**`Shift + 左键`** 立即播放 9.7 秒四态连贯演示，**右键**轮换 7 款右侧圆形用户头像（默认为捧着立体猫爪拿铁的咖啡猫）。
> - 系统设置弹窗统一使用无边框淡紫粉柔渐变选中胶囊与干净炭黑/中性灰字体，柔和不刺眼。

![7 套系列与 7 款头像切换预览](assets/preview-catgirl-series.png)

![设置弹窗界面精修预览](assets/preview-settings.png)

---

## ✨ 特色清单

| 模块 | 内容说明 |
| :--- | :--- |
| 🎨 **白紫粉皮肤与排版** | `LXGW WenKai`（霞鹜文楷）全界面字体（严格保留 Monaco / 终端 / `.inline-pill[data-uri]` 代码等宽与图标字体）；无方框统一侧栏 `#F6EFFD`；渐变用户气泡与天蓝紫粉发送圆圈；昼夜双模式 `blockquote` 单竖杠与晴空冰蓝 `::selection`。 |
| 🐱 **31 枚原创极其猫视觉** | 蓝紫渐变长卷发＋呆毛＋双丸子发髻＋紫猫耳＋异色瞳＋四角星发饰原创日常插画：含圆头徽章、透明 `76×59` 输入框趴沿贴纸、月亮抱猫迎宾看板、7 款可换用户头像，所有贴纸与语音已打包内嵌于 `user/custom.js`，并保留全部 `.webp` 与 `.mp3` 源文件于 `user/`。 |
| 🔊 **6 路猫娘原声提示音** | `cascadeDone.mp3`（「喵！主人，完成啦！」）、`actionRequired.mp3`（「喵？主人，看一下嘛～」）、`send.mp3`（「收到，喵！」）、`newChat.mp3`（「新的一页，开始喵！」）、`error.mp3`（「哎呀，好像出错啦！」）、`copy.mp3`（「喵！」），外加短版 `cascadeDone_short.mp3` 备选存档。 |
| 🐾 **双向 Discord 贴贴** | AI 发言情绪识别 + 悬停内心 OS 气泡 + 主人主动回贴 + `🐱 极其猫表情包` / `💖 贴贴与小情绪` / `✨ 饮品和气氛` 共 36 枚分类表情抽屉。 |
| ⚙️ **零侵入稳定底座** | 完整沿用上游 `chuanban-antigravity-theme-patch` (`v5.5.4`) `core/` 只读内核、`1,940` 条零冲突汉化、单图标 CDP 启动接力与 Windows/macOS 开机自启守护，保存 `user/*` 后 `2.5s` 自动热重载。 |

---

## 🚀 给朋友的一键安装指南

### 前置准备
1. **Node.js `>= 22.0.0`**（推荐 `>= 22.13.0`）。
2. **安装「霞鹜文楷 (`LXGW WenKai`)」字体**（强烈推荐，用于还原图中的手写温润观感；如暂未安装会自动回退系统默认字体，不影响主题与猫猫生效）：
   - 前往 [**`lxgw/LxgwWenKai` Releases**](https://github.com/lxgw/LxgwWenKai/releases) 下载 `LXGWWenKai-Regular.ttf` / `LXGWWenKai-Bold.ttf` 等字体文件；
   - Windows 用户推荐用本仓库内置命令一键写入系统注册表：
     ```bash
     node install.mjs install-fonts --from "<你的字体解压目录>"
     ```
   - *(可选：如同时想使用黑夜书卷 `claude-warm` 默认衬线或消除上游 `doctor` 字体提示，也可按需安装 [上游字体包](https://github.com/Anarcadia/chuanban-antigravity-theme-patch)。)*

---

### 方式 A：直接让你的 AI Agent 一键部署（最省心）

把下面这段话直接复制发送给你的 **Antigravity / Claude Code / Codex / Cursor** 即可：

> **💬 复制发给 AI Agent（全自动安装极其猫主题）**：  
> 请帮我克隆 `https://github.com/ObeyYourHeart/antigravity-catgirl-theme.git`，先完整阅读仓库根目录的 `SKILL.md`，然后按以下步骤帮我部署：
> 1. 检查本机 Node.js 版本（需 `>= 22.0.0`，如有 `nvm`/`fnm`/`volta` 优先切换）以及是否已安装 `LXGW WenKai`（霞鹜文楷）字体；若我的下载目录里有 `LXGWWenKai*.ttf`，请用 `node install.mjs install-fonts --from <目录>` 帮我安装注册，没有的话提醒我去 GitHub 下载。
> 2. 如果是全新安装运行 `node install.mjs install`；如果我之前装过 `chuanban-antigravity-theme-patch`，请运行 `node install.mjs install --sync-user`（自动备份旧 `user/` 并启用极其猫主题）。
> 3. 检查输出的 `cdpStatus`：若为 `"missing_opt_in_flag"` 且你当前正运行在 Antigravity 对话中，**切勿使用 `--force` 强行重拉自断对话**，等对话结束后由我手动重开一次 Antigravity（或我在外部终端跑 `node install.mjs relaunch`）；若端口已就绪直接跑 `node install.mjs verify` 确认 `ok: true` 且 `hasUserStyle: true`。

---

### 方式 B：手动命令行安装

```bash
# 1. 克隆仓库
git clone https://github.com/ObeyYourHeart/antigravity-catgirl-theme.git
cd antigravity-catgirl-theme

# 2. （可选但推荐）注册安装下载好的霞鹜文楷字体
node install.mjs install-fonts --from "C:\Users\<你的用户名>\Downloads\LxgwWenKai"

# 3. 安装内核、守护服务并写入极其猫 user/ 定制层
# 全新安装：
node install.mjs install
# 如果之前装过原版船板补丁，请加 --sync-user（会自动先备份你原来的 user/）：
# node install.mjs install --sync-user

# 4. 让 Antigravity 带上调试端口并验收注入（请在独立终端执行，不要在 Antigravity 正在回复时执行 --force）
node install.mjs relaunch
node install.mjs verify
```

看到 JSON 输出里包含 `"ok": true`、`"hasStyle": true`、`"hasUserStyle": true`，主界面立刻变成粉紫猫娘主题喵～

---

## 🛠️ 日常定制与维护

已安装目录位于：`~/.gemini/antigravity/theme-patch/`（Windows 为 `%USERPROFILE%\.gemini\antigravity\theme-patch\`）。修改 `user/` 下任何文件后 **约 2.5 秒自动热重载生效，无需重启客户端**：

- **换头像 / 换声音源文件**：源文件已归档在仓库 [`user/avatars/`](user/avatars)（31 个 `.webp`）与 [`user/sounds/`](user/sounds)（7 个 `.mp3`）。注意运行时是从 `user/custom.js` 内嵌的 `CUSTOM_AVATARS_B64` 与 `CUSTOM_SOUNDS_B64` 加载（以确保纯本地单文件秒加载且不触发跨源权限限制），如自行替换语音或立绘请更新对应 Base64 字段后保存 `user/custom.js`。
- **开启黑夜书卷或实时速率胶囊**：编辑 `user/config.json`：
  - 将 `"darkPreset"` 改为 `"claude-warm"`，或在外观设置里点击 **📖** 按钮即可切换暖纸深夜；
  - 已默认开启 **「系统设置 → 本地扩展 → Token 统计」**（`"tokenAnalytics": true`），可在设置内查看 26 周热力图、趋势与**「按模型统计」（支持具体模型 / 配额池切换与输入/缓存/思考/正文拆解）**，且已完成白紫粉渐变配色统一；输入框实时速率胶囊（`"metrics": false`）为保持极简默认关闭，需要时改回 `true` 即可。
- **临时还原官方原貌 / 安全排障 / 完全卸载**：
  ```bash
  node install.mjs verify --safe-mode   # 绕过 user/ 仅测试纯净内核
  node install.mjs doctor              # 自检状态、SHA-256 与实时注入字段
  node install.mjs uninstall           # 停止守护进程并瞬时还原原版界面（保留 user/ 备份）
  ```

---

## 🙏 致谢与开源协议

- 本项目基于 [**`Anarcadia/chuanban-antigravity-theme-patch`**](https://github.com/Anarcadia/chuanban-antigravity-theme-patch) (`v5.5.4`) 的非侵入式 CDP 注入底座与 `core/` 只读内核构建。非常感谢原作者 **忒修斯的船板 (@Anarcadia)** 及所有上游贡献者提供了如此稳健、低占用且可热重载的扩展框架！
- 强烈推荐搭配 [**`lxgw/LxgwWenKai`**](https://github.com/lxgw/LxgwWenKai)（霞鹜文楷）开源中文字体使用。
- 仓库代码与主题资源基于 [**MIT License**](LICENSE) 开源，欢迎拿去和朋友们一起享用与二创喵～🐾💜✨
