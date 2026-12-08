<p align="center">
  <img src="assets/profile-banner.svg" width="100%" alt="Evan Wei — Native macOS Craft & Interactive AI Agents" />
</p>

### ✦ Featured Projects · 代表作品

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/PoetHeart/transter">Transter</a></h4>
      <p><b>macOS 菜单栏实时屏幕与系统音频翻译工具</b><br/>
      0.22s 零录屏 <code>AXUIElement</code> 悬停即指即译、<code>⌘⇧T</code> 屏幕区域实时覆盖翻译、系统音频流式双语字幕，支持 Apple 离线与本地 Ollama / 云端大模型无缝切换。</p>
      <p><code>Swift 6</code> <code>ScreenCaptureKit</code> <code>Vision</code> <code>Speech</code> · <a href="https://github.com/PoetHeart/transter/releases/latest">下载 DMG</a></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/PoetHeart/MacIsland">MacIsland</a></h4>
      <p><b>灵动岛窗口分屏与原生连接状态面板</b><br/>
      将窗口拖至屏幕顶部即刻预览并应用左半屏、居中或右半屏布局；菜单栏三合一图标实时展示电量、Wi-Fi 强度与音量，并支持蓝牙设备快捷控制。</p>
      <p><code>Swift</code> <code>SwiftUI</code> <code>AppKit</code> · <a href="https://github.com/PoetHeart/MacIsland/releases/latest">下载 DMG</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/PoetHeart/farmguard-stardew">FarmGuard · 星露谷 AI 共斗伙伴</a></h4>
      <p><b>基于真实存档状态校验的《星露谷物语 1.6》LLM 队友 Mod</b><br/>
      实时提取世界快照并经大模型规划与前置条件双重校验，支持自主农耕、畜牧机器补料、蓝鲸海钓增益与矿洞随行护航。</p>
      <p><code>C#</code> <code>Python</code> <code>SMAPI 4.x</code> <code>LLM Agent</code> · <a href="https://github.com/PoetHeart/farmguard-stardew/releases/latest">v1.0.0 正式版</a></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/PoetHeart/GPT-Assistant">GPT-Assistant · 小龙娘桌面伴侣</a></h4>
      <p><b>跟随 Codex 工作状态的 macOS 原生 60fps 桌宠</b><br/>
      任务执行时持续敲键、等待回答时托腮抬眼、闲时自然互动；包含原版、舰装版与 Q 版各 30 组 Retina 高清动作图集。</p>
      <p><code>Swift</code> <code>Core Animation</code> <code>Desktop Companion</code></p>
    </td>
  </tr>
</table>

- **轻量 Web 工具**：[**501busweb**](https://github.com/PoetHeart/501busweb) — 香港城巴 B3A（山景邨 → 深圳湾口岸）零依赖实时到站看板，直连香港政府开放数据 ETA 接口。

---

### ✦ Design Philosophy · 工程偏好

- **Native & Zero-Bloat**：优先使用 Apple 原生系统框架（`AppKit`、`SwiftUI`、`ScreenCaptureKit`、`Vision`、`Translation`、`Speech`）构建轻量、省电、零第三方依赖的桌面软件。
- **Strict Concurrency & Testability**：坚持核心领域逻辑与系统 UI/采集框架解耦，在严格并发隔离（Swift 6 `actor` / `Sendable`）与自动化单测之上打磨流畅的桌面交互细节。
