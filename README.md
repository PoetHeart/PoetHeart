<p align="center">
  <a href="https://poetheart.github.io/"><img src="https://raw.githubusercontent.com/PoetHeart/PoetHeart/main/assets/alec-field-notebook.jpg" width="100%" alt="Alec · @PoetHeart · Native macOS Apps and AI Agents" /></a>
</p>

I’m **Alec**, a master’s student at Lingnan University in Hong Kong. I build native macOS apps in Swift and AI teammates in Python and C#.

[**作品与演示 · Portfolio**](https://poetheart.github.io/)　·　[**反馈与交流 · Issues**](https://github.com/PoetHeart/PoetHeart/issues)

## 旅途作品录 · Selected Works

### [Transter](https://github.com/PoetHeart/transter) · macOS 翻译工具

Look up a word without leaving the document, translate a region of the screen, or follow a video with live bilingual subtitles.

读文档时，鼠标悬停就能查词。Transter 优先读取应用中的文字，遇到图片再用 Vision OCR 识别。在 [v1.2.0 的一项测试](https://github.com/PoetHeart/transter/releases/tag/v1.2.0)中，对同一张合成截图连续查词 6 次，只调用了 1 次 OCR。

<p align="center">
  <a href="https://poetheart.github.io/#transter"><img src="https://raw.githubusercontent.com/PoetHeart/PoetHeart.github.io/main/assets/previews/transter-settings.jpg" width="540" alt="Transter · 翻译引擎与 macOS 权限设置预览 / Translation engine and permissions" /></a>
</p>

[Download DMG](https://github.com/PoetHeart/transter/releases/latest) · [English guide](https://github.com/PoetHeart/transter/blob/main/README.en.md) · [界面预览](https://poetheart.github.io/#transter)

### [FarmGuard](https://github.com/PoetHeart/farmguard-stardew) · 星露谷 AI 队友

Ask your Stardew Valley teammate to buy seeds. Before spending any gold, it checks whether the shop is open, the seeds are in stock, and you can afford them.

「帮我买 20 包防风草种子。」C# 模组读取游戏状态，语言模型提出计划，Python 后端在执行前[核对购买条件](https://github.com/PoetHeart/farmguard-stardew/blob/b5d92cad02da12f0993668ecd5063c6cdbaeb24e/brain/world_state.py#L364-L412)。如果计划不符合条件，模型可以再试一次。仍未通过就跳过这笔交易。

<p align="center">
  <a href="https://poetheart.github.io/#farmguard"><img src="https://raw.githubusercontent.com/PoetHeart/PoetHeart.github.io/main/assets/previews/farmguard-anim.gif" width="540" alt="FarmGuard · 大肥鱼的行走动画与采购对话 / Walking animation and in-game shopping dialogue" /></a>
</p>

[Download ZIP](https://github.com/PoetHeart/farmguard-stardew/releases/latest) · [Validation tests](https://github.com/PoetHeart/farmguard-stardew/blob/b5d92cad02da12f0993668ecd5063c6cdbaeb24e/brain/test_brain.py#L136-L143) · [动作与流程](https://poetheart.github.io/#farmguard)

## 其他作品 · More Projects

- **[MacIsland](https://github.com/PoetHeart/MacIsland)** — Drag a window to the top of your Mac display to snap it into place. [分屏与连接面板](https://poetheart.github.io/#macisland)
- **[GPT-Assistant](https://github.com/PoetHeart/GPT-Assistant)** — A desktop pet that types while Codex works and looks up when it needs your input. [桌宠动作预览](https://poetheart.github.io/#gpt-assistant)
- **[501busweb](https://github.com/PoetHeart/501busweb)** — Live arrivals for Hong Kong’s B3A bus to Shenzhen Bay Port. [查看接下来三班车](https://poetheart.github.io/501busweb/)
