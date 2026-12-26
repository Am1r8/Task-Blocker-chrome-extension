# WEBBLO

A small Chrome extension that blocks the sites and words that keep you from working. From July 2021.

<img src="webblo.png" width="96" alt="The WEBBLO icon">

## Install it

1. [Download the zip](https://github.com/Am1r8/Task-Blocker-chrome-extension/archive/refs/heads/main.zip) and unpack it.
2. In Chrome, open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and choose the unpacked folder.

## Choose what it blocks

There is no settings page. Open `content.js` and change these lines:

| Line | What it does |
|---|---|
| `findString("WordToBlock");` | Blocks every page that contains this word |
| `findURL("https://www.quora.com/");` | Sends this exact address to Google |
| `findAllURL("https://www.facebook.com/");` | Blocks every page on this site |

Copy a line to add another word or site. Save the file, then click the reload arrow on the extension in `chrome://extensions`.

The three blocking functions are the same as in LaserFocus by Sak1sham, from 2020.

It wasn't loaded in a current Chrome in December 2026.

Amir Soleimanian
