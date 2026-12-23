<p align="center">
  <img src="assets/logo.svg" width="88" height="88" alt="Abyssal Reef logo" />
</p>

# Abyssal Reef（夜潜珊瑚）

一款面向 **Google Antigravity** 的护眼午夜深海暗色主题插件：

- **护眼深海配色**：低蓝光午夜蓝底色（`#101622`）+ 柔和月光银白文字（`#CED6E4`），搭配海蓝主按钮、暖珊瑚、柔海草绿与全套 18 项代码语法高亮，全部通过 WCAG AA 对比度校验，并适配高对比度模式（Strong contrast）。
- **主页动态壁纸（Home）**：柔和深海矢量全景（多层海面波纹、月光水下光束、缓慢游过的座头鲸、发光深海水母、双层珊瑚礁与浮游微光，支持系统「减少动态效果」）。
- **对话静态壁纸（Chat）**：主页同款深海场景的纯静态护眼版，适当柔化透明度以兼顾沉浸氛围与长文/代码阅读清晰度。

## 一键安装

> 注意：UI 主题需要安装到**全局插件目录**（不支持仅放在单个项目下）。

### 方式 1：使用 `agy` CLI 一键安装

```bash
agy plugin install https://github.com/Besona/abyssal-reef
```

### 方式 2：直接 `git clone` 到全局插件目录

**macOS / Linux：**

```bash
mkdir -p ~/.gemini/config/plugins
git clone https://github.com/Besona/abyssal-reef.git ~/.gemini/config/plugins/abyssal-reef
```

**Windows (PowerShell)：**

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\plugins" | Out-Null
git clone https://github.com/Besona/abyssal-reef.git "$env:USERPROFILE\.gemini\config\plugins\abyssal-reef"
```

## 启用主题

1. 打开（或重启一次）**Antigravity**。
2. 前往左侧 **Plugins > Installed > Abyssal Reef**，在 **Themes** 卡片上点击 **Apply**。
3. 或前往 **Settings > Appearance > Preset**，选择 **Abyssal Reef**（随时可切回 `Default`）。
