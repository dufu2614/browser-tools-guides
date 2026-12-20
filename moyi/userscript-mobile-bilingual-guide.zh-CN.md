# 免费双语网页翻译：油猴脚本还是电脑浏览器插件

想在外语网页上同时看到原文和译文，常见有两种做法：一是在脚本管理器里运行油猴脚本，二是从浏览器商店安装完整的浏览器插件。本篇以免费的墨译油猴脚本和墨译官方电脑插件为例，客观比较两者，并说明哪种适合手机浏览器、哪种适合电脑浏览器。本库由墨译的开发方维护。

## 两种方案

**油猴脚本：墨译 - 网页双语翻译（轻量油猴版），版本 1.0.1。** 发布在 Greasy Fork 上的免费开源脚本（MIT 许可证），需要配合脚本管理器使用，例如 Tampermonkey（篡改猴）、Violentmonkey 或 ScriptCat（脚本猫）。它可以翻译整页并在每段原文下方显示译文，选中文字后在小卡片里显示译文，还可以在输入框中按 Alt+T 翻译已输入的内容。无需注册账号。

**电脑插件：墨译（Inkline Translate）。** 面向电脑上 Chrome、Microsoft Edge 和 Firefox 的官方浏览器插件。除了网页原文对照翻译和划词翻译，还支持视频双语字幕、图片翻译、双语 PDF 阅读，以及 WhatsApp、Telegram、Messenger 网页版的聊天翻译。插件可免费安装，AI 翻译模型属于付费的 Pro 版。

## 对比

| | 油猴脚本（轻量版） | 电脑插件（官方版） |
|---|---|---|
| 运行环境 | 能运行脚本管理器的浏览器，包括部分手机浏览器，以及配合脚本 App 使用的 Safari | 电脑上的 Chrome、Microsoft Edge 和 Firefox |
| 安装方式 | 先安装脚本管理器，再从 Greasy Fork 安装脚本 | 从浏览器商店安装插件 |
| 网页双语对照翻译 | 支持 | 支持 |
| 划词翻译 | 支持 | 支持 |
| 输入框翻译（Alt+T） | 支持 | 支持 |
| 视频双语字幕 | 不支持 | 支持 |
| 图片翻译 | 不支持 | 支持 |
| 双语 PDF 阅读 | 不支持 | 支持 |
| WhatsApp、Telegram、Messenger 网页版聊天翻译 | 不支持 | 支持 |
| AI 翻译模型 | 不支持 | Pro 版支持 |
| 账号 | 不需要 | 基础翻译功能不需要 |
| 费用 | 免费 | 可免费安装；Pro 版付费 |

## 在手机或 Safari 上使用

官方插件面向电脑浏览器，不支持手机 App、手机浏览器和电视 App。如果想在手机浏览器里做网页双语翻译，只要该浏览器能运行油猴脚本，就可以考虑脚本方案：

- Android 上的 **Via** 和 **Kiwi 浏览器** 可以通过内置或另行添加的脚本管理器运行油猴脚本。
- **Stay 浏览器** 也支持油猴脚本。
- 在 **iPhone 和 iPad** 上，Safari 可以通过 Userscripts 这类脚本 App 运行油猴脚本。
- 在 **Mac** 上，Safari 也可以配合脚本管理器使用。

各浏览器及版本的支持情况不同，使用前请先确认你的浏览器能安装并运行油猴脚本。脚本的手机布局是在电脑浏览器中用手机尺寸窗口检查的，真实手机上的表现可能有所不同。

## 怎么选

- 如果你在手机浏览器或 Safari 上阅读，或者无法安装插件，或者只需要网页、划词和输入框翻译，可以选**油猴脚本**。
- 如果你在电脑上使用 Chrome、Edge 或 Firefox，并且还需要视频双语字幕、图片翻译、双语 PDF 阅读或聊天翻译，可以选**电脑插件**。

两者也可以搭配使用，例如电脑上用插件，手机上用脚本。

## 需要注意的限制

- 两种方案都只在你主动发起翻译时，才把要翻译的文字发送给 Google 翻译。
- 油猴脚本依赖 Google 翻译的公开接口。如果该接口在你的网络中无法访问，翻译会失败并提示错误。
- 浏览器自带的翻译通常会用译文替换原文，而墨译的这两种方案都会保留原文，把译文显示在原文下方。

## 链接

- Greasy Fork 上的油猴脚本（版本 1.0.1）：https://greasyfork.org/en/scripts/612064-inkline-translate-bilingual-web-translator
- 墨译官网：https://translate.inklinelabs.com/ （中文页：https://translate.inklinelabs.com/zh/ ）
- 墨译概览（英文）：[README.md](README.md)
- 联系邮箱：support@inklinelabs.com

## 声明

文中提到 Safari、Via、Kiwi 浏览器、Stay、Userscripts、Tampermonkey、Violentmonkey、ScriptCat（脚本猫）、WhatsApp、Telegram、Messenger、YouTube、Netflix 和 Google 翻译，仅用于说明这些工具可以在哪里使用或使用了哪项服务。墨译是独立开发的产品，与 Apple、Google、Microsoft、Meta、YouTube、Netflix 以及上述浏览器和脚本管理器的开发方没有关联，也不是其官方产品。

[English version](userscript-mobile-bilingual-guide.md)

最后核对日期：2026-12-20
