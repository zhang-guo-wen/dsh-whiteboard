---
description: "Create, search and edit .drawio whiteboards inside DeepSeek Harness; the files stay open and editable in draw.io"
kind: "plugin-readme"
---

# @guowenzhang/dsh-whiteboard

English | [中文](<README.md>)

## Background

**Somewhere to sketch first.**

Thinking often needs a place to jot drafts, and documents are not flexible enough. This plugin puts a whiteboard inside DeepSeek Harness for quick ideas and process sketches; boards use the open `.drawio` format, so draw.io and other compatible tools can keep editing them.

## Screenshots

**Gallery**: each card previews the first page, with search by name above.

![Whiteboard gallery with name search](<docs/images/gallery.png>)

**Editor** (older screenshot): the current version keeps the gallery beside the editor.

![Whiteboard editor](<docs/images/editor.png>)

## Install

Install the editor dependency first, then the whiteboard:

```sh
npx @deepseek-ai/dsh plugin --profile web add @guowenzhang/dsh-drawioedit
npx @deepseek-ai/dsh plugin --profile web add @guowenzhang/dsh-whiteboard
```

Restart DSH Web, open **Whiteboards** in the left navigation, and click **New whiteboard** to start.

## Features

1. **A name is all it asks**: the browser proposes a timestamp-based name and the host creates the `.drawio` file only after you confirm.
2. **Autosaved**: the drawio editor saves your drawing, so there is no manual save step.
3. **Open format**: a `.drawio` file opens and keeps editing in draw.io and other compatible tools.
4. **Fixed location**: boards live in the plugin's `files/` directory, not the workspace, so back it up before updating or uninstalling.
