<p align="center">
  <a href="https://poetheart.github.io/"><img src="https://raw.githubusercontent.com/PoetHeart/PoetHeart/main/assets/alec-skyrail-lime.jpg" width="100%" alt="打开 Alec 的作品站 · Open Alec’s portfolio · Native macOS Apps and AI Agents" /></a>
</p>

I’m **Alec**, a master’s student at Lingnan University in Hong Kong. I build native macOS apps in Swift and AI teammates in Python and C#.

[**作品与演示 · Portfolio**](https://poetheart.github.io/)　·　[**反馈与交流 · Issues**](https://github.com/PoetHeart/PoetHeart/issues)

## 旅途作品录 · Selected Works

点击示意动画，查看原始界面和项目素材。 · _Select a preview to see screenshots and project artwork._

### [Transter](https://github.com/PoetHeart/transter) · macOS 翻译工具

Look up a word without leaving the document, translate a region of the screen, or follow a video with live bilingual subtitles.

读文档时，鼠标悬停就能查词。Transter 优先读取应用中的文字，遇到图片再用 Vision OCR 识别。在 [v1.2.0 的一项测试](https://github.com/PoetHeart/transter/releases/tag/v1.2.0)中，对同一张合成截图连续查词 6 次，只调用了 1 次 OCR。

<p align="center">
  <a href="https://poetheart.github.io/#transter-preview"><img src="https://raw.githubusercontent.com/PoetHeart/PoetHeart.github.io/main/assets/previews/plates/transter.svg" width="720" alt="Transter · 悬停查词与双语字幕示意 / Word lookup and bilingual subtitles" /></a>
</p>

[Download DMG](https://github.com/PoetHeart/transter/releases/latest) · [English guide](https://github.com/PoetHeart/transter/blob/main/README.en.md) · [界面预览](https://poetheart.github.io/#transter)

### [FarmGuard](https://github.com/PoetHeart/farmguard-stardew) · 星露谷 AI 队友

Ask your Stardew Valley teammate to buy seeds. Before spending any gold, it checks whether the shop is open, the seeds are in stock, and you can afford them.

「帮我买 20 包防风草种子。」C# 模组读取游戏状态，语言模型提出计划，Python 后端在执行前[核对购买条件](https://github.com/PoetHeart/farmguard-stardew/blob/b5d92cad02da12f0993668ecd5063c6cdbaeb24e/brain/world_state.py#L364-L412)。如果计划不符合条件，模型可以再试一次。仍未通过就跳过这笔交易。

<p align="center">
  <a href="https://poetheart.github.io/#farmguard-preview"><img src="https://raw.githubusercontent.com/PoetHeart/PoetHeart.github.io/main/assets/previews/plates/farmguard.svg" width="720" alt="FarmGuard · 大肥鱼在农场行走与采购对话示意 / A walk on the farm and a sample seed order" /></a>
</p>

[Download ZIP](https://github.com/PoetHeart/farmguard-stardew/releases/latest) · [Validation tests](https://github.com/PoetHeart/farmguard-stardew/blob/b5d92cad02da12f0993668ecd5063c6cdbaeb24e/brain/test_brain.py#L136-L143) · [动作与流程](https://poetheart.github.io/#farmguard)

## 其他作品 · More Projects

- <a href="https://github.com/PoetHeart/MacIsland"><img src="https://raw.githubusercontent.com/PoetHeart/MacIsland/main/docs/assets/macisland-icon.png" width="26" height="26" align="center" alt="" /> <strong>MacIsland</strong></a> — Snap windows at the top of your screen and manage Wi-Fi and Bluetooth from the menu bar. [分屏与连接面板](https://poetheart.github.io/#macisland) · [下载 DMG](https://github.com/PoetHeart/MacIsland/releases/latest)
- **[GPT-Assistant](https://github.com/PoetHeart/GPT-Assistant)** — A desktop pet that types while Codex works and looks up when it needs your input. [桌宠动作预览](https://poetheart.github.io/#gpt-assistant)
- **[501busweb](https://github.com/PoetHeart/501busweb)** — Live arrivals for Hong Kong’s B3A bus to Shenzhen Bay Port. [查看接下来三班车](https://poetheart.github.io/501busweb/)

<details>
  <summary>展开三项演示 · View three illustrated demos</summary>

  <p align="center">
    <a href="https://poetheart.github.io/#macisland-preview"><img src="https://raw.githubusercontent.com/PoetHeart/PoetHeart.github.io/main/assets/previews/plates/macisland.svg" width="720" alt="MacIsland · 拖动窗口贴合左半屏 / Drag a window to snap it left" /></a>
  </p>
  <p align="center">
    <a href="https://poetheart.github.io/#gpt-assistant-preview"><img src="https://raw.githubusercontent.com/PoetHeart/PoetHeart.github.io/main/assets/previews/plates/gpt-assistant.svg" width="720" alt="GPT-Assistant · Codex 工作时桌宠敲键 / Chibi typing loop" /></a>
  </p>
  <p align="center">
    <a href="https://poetheart.github.io/#501busweb-preview"><img src="https://raw.githubusercontent.com/PoetHeart/PoetHeart.github.io/main/assets/previews/plates/501busweb.svg" width="720" alt="501busweb · B3A 往深圳湾口岸，三班到站时间为示例 / Three sample B3A arrival times" /></a>
  </p>
</details>
