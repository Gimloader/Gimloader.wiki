# Building Gimloader

If you want to build Gimloader from source to make changes, it's pretty easy.

## Setup

Before you do this, make sure you have [Node.js](https://nodejs.org/), [Bun](https://bun.sh/), and [Git](https://git-scm.com/) installed.

1. Open a terminal to wherever you want the folder to be
2. Run `git clone https://github.com/TheLazySquid/Gimloader.git`
3. Run `cd gimloader`
4. Run `bun i`

## Building

Running `npm run build` will build Gimloader and output it in build/bundle.user.js.

If you want to have automatic builds when you make changes, run `npm run watch`. This only outputs the bundle, not the userscript.

## Before committing

Please run both `npm run buildTypes` before committing. This will generate the types for the Gimloader object, which is used for typescript.

## Easily using your built file

I recommend that rather than copying the built userscript into your userscript manager every time you instead set up a script to import it. While I recommend using Violentmonkey for typical Gimloader use, I've only managed to get a userscript like that working with Tampermonkey. You will need to enable Tampermonkey's access to local file URLs.

Here's what a debug userscript might look like:

<details>
<summary>Gimloader Debug Userscript</summary>

```
// ==UserScript==
// @name        Gimloader Debug
// @description Loads in the local Gimloader script
// @namespace   https://www.github.com/TheLazySquid/Gimloader
// @match       https://www.gimkit.com/*
// @match       https://thelazysquid.github.io/gimloader*
// @run-at      document-start
// @iconURL     https://www.gimkit.com/favicon.png
// @author      TheLazySquid
// @version     1.0.0
// @license     MIT
// @grant       GM_getValue
// @grant       GM_setValue
// @grant       GM_deleteValue
// @grant       GM_listValues
// @grant       unsafeWindow
// @grant       GM.registerMenuCommand
// @grant       GM.xmlHttpRequest
// @require     file://[complete path to your build folder]/bundle.user.js
// ==/UserScript==
```
</details>