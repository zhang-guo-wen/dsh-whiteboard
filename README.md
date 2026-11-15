---
description: "在 DeepSeek Harness 里新建、搜索和编辑 .drawio 白板，文件开放，可在 draw.io 里继续改"
kind: "plugin-readme"
---

# @guowenzhang/dsh-whiteboard

[English](<README.en.md>)

## 背景

**先画下来再说。**

思考时常需要一块地方记草稿，而文档不够灵活。这个插件把白板直接放进 DeepSeek Harness，适合随手记想法、梳理流程；文件用开放的 `.drawio` 格式，也能在 draw.io 等兼容工具里继续编辑。

## 截图

**白板列表**：卡片显示首页预览，顶部可按名称搜索。

![白板列表与名称搜索](<docs/images/gallery.png>)

**编辑器**（旧版截图）：当前版本在编辑器旁保留白板列表。

![白板编辑器](<docs/images/editor.png>)

## 安装

先装编辑器依赖，再装白板：

```sh
npx @deepseek-ai/dsh plugin --profile web add @guowenzhang/dsh-drawioedit
npx @deepseek-ai/dsh plugin --profile web add @guowenzhang/dsh-whiteboard
```

装完重启 DSH Web，打开左侧 **白板**，点 **新建白板** 即可开始。

## 特点

1. **新建只问名字**：浏览器先提议一个带时间戳的名称，确认后才在插件目录建 `.drawio` 文件。
2. **自动保存**：绘图由 drawio 编辑器自动保存，不用手动存盘。
3. **开放格式**：`.drawio` 文件可用 draw.io 等兼容工具打开并继续编辑。
4. **存放位置固定**：白板在插件的 `files/` 目录，不在工作区，更新或卸载前先备份。
