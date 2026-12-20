# Free Bilingual Web Page Translation: Userscript or Desktop Browser Extension

There are two common ways to read a foreign-language web page with the original text kept in place: a userscript that runs inside a userscript manager, or a full browser extension installed from a browser store. This guide compares the two using the free Inkline Translate userscript and the official Inkline Translate desktop extension, and explains which one fits a phone browser and which one fits a desktop browser. This repository is maintained by the developer of Inkline Translate.

## The two options

**Userscript: Inkline Translate - Bilingual Web Translator (version 1.0.1).** A free, open-source userscript (MIT license) published on Greasy Fork. It needs a userscript manager, such as Tampermonkey, Violentmonkey or ScriptCat. It translates a whole page and puts the translation under each original paragraph, translates selected text in a small card, and translates the text in an input box with Alt+T. It needs no account.

**Desktop extension: Inkline Translate.** The official browser extension for Chrome, Microsoft Edge and Firefox on a computer. Besides side-by-side page translation and selected-text translation, it adds dual subtitles for supported videos, image translation, bilingual PDF reading, and chat translation on the web versions of WhatsApp, Telegram and Messenger. The extension is free to install, and AI translation models are part of its paid Pro version.

## Comparison

| | Userscript (lite) | Desktop extension (official) |
|---|---|---|
| Where it runs | Any browser that can run a userscript manager, including some phone browsers and Safari with a userscript app | Chrome, Microsoft Edge and Firefox on a computer |
| Setup | Install a userscript manager, then install the script from Greasy Fork | Install the extension from the browser store |
| Bilingual page translation | Yes | Yes |
| Selected-text translation | Yes | Yes |
| Input-box translation (Alt+T) | Yes | Yes |
| Dual subtitles on supported videos | No | Yes |
| Image translation | No | Yes |
| Bilingual PDF reading | No | Yes |
| Chat translation on WhatsApp, Telegram and Messenger web | No | Yes |
| AI translation models | No | Yes, in the paid Pro version |
| Account | Not needed | Not needed for the basic translation features |
| Cost | Free | Free to install; Pro is paid |

## On a phone or in Safari

The official extension is made for desktop browsers. Phone apps, phone browsers and TV apps are not supported by the extension. If you want bilingual page translation in a phone browser, a userscript is one option, as long as the browser can run userscripts:

- **Via** and **Kiwi Browser** on Android can run userscripts with a built-in or added userscript manager.
- **Stay** is another browser that supports userscripts.
- On **iPhone and iPad**, Safari can run userscripts through a userscript app such as Userscripts.
- On a **Mac**, Safari can also use a userscript manager.

Support differs between browsers and versions, so check that your browser can install and run userscripts before you rely on it. Phone layouts of the userscript were checked in a desktop browser with a phone-sized window; behavior can differ on a real phone.

## Which one to choose

- Choose the **userscript** if you read on a phone browser or in Safari, if you cannot install extensions, or if you only need page, selection and input-box translation.
- Choose the **desktop extension** if you use Chrome, Edge or Firefox on a computer and also want dual subtitles, image translation, bilingual PDF reading or chat translation.

The two can be used side by side, for example the extension on a work computer and the userscript on a phone.

## Limits to keep in mind

- Both options send the text to be translated to Google Translate only when you ask for a translation.
- The userscript depends on a public Google Translate endpoint. If that endpoint is blocked on your network, translation fails and the script shows an error.
- Built-in browser translation usually replaces the original text, while both Inkline options keep the original and show the translation under it.

## Links

- Userscript on Greasy Fork (version 1.0.1): https://greasyfork.org/en/scripts/612064-inkline-translate-bilingual-web-translator
- Inkline Translate website: https://translate.inklinelabs.com/
- Side-by-side page translation guide: [webpage-side-by-side-guide.md](webpage-side-by-side-guide.md)
- Inkline Translate overview: [README.md](README.md)
- Contact: support@inklinelabs.com

## Disclaimer

Safari, Via, Kiwi Browser, Stay, Userscripts, Tampermonkey, Violentmonkey, ScriptCat, WhatsApp, Telegram, Messenger, YouTube, Netflix and Google Translate are mentioned only to describe where these tools can be used or which service they use. Inkline Translate is an independent product and is not affiliated with, endorsed by, or an official product of Apple, Google, Microsoft, Meta, YouTube, Netflix or the makers of these browsers and userscript managers.

[简体中文版](userscript-mobile-bilingual-guide.zh-CN.md)

Last checked: 2026-12-20
