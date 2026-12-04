# po po｜课间五分钟

「课间五分钟」是一个校园主题的中文单页网站。页面展示三个五分钟内能做的小活动：出门走一圈、找三样同色物、慢慢喝口水。点击「帮我选一个」，网页会显示推荐结果并高亮对应的卡片，连续两次不会推荐同一个活动。

## 本地运行

1. 在 GitHub 仓库页面点击 **Code → Download ZIP**，下载并解压。
2. 保持 `index.html` 和 `assets/` 在同一级目录，双击 `index.html` 即可在浏览器中打开。
3. 点击「帮我选一个」，也可以用 Tab 聚焦按钮，再按 Enter 或空格。网页主体、图标和随机推荐均可离线使用，无需安装依赖、启动服务器或构建项目。

## 制作说明

- **页面结构：** 使用 HTML 编写首屏标题、推荐按钮、三张活动卡片和页脚。CSS 和 JavaScript 直接写在 `index.html` 中。
- **视觉与布局：** 用米白背景、深绿文字、淡绿卡片和暖橙按钮营造校园手账风；首屏的两个圆泡泡用 CSS 绘制。宽屏显示三列卡片，窄屏切换为单列。
- **交互实现：** JavaScript 记录上一次选中的卡片，每次抽取时排除该项，再同步更新结果文字和卡片高亮。结果区会向屏幕阅读器播报，无需刷新或跳转。

## 文件说明

| 文件或目录 | 用途 |
| --- | --- |
| `index.html` | 网页入口，包含样式与交互 |
| `assets/` | 三个本地 SVG 图标 |
| [提示词.md](提示词.md) | 原始制作需求 |
| `.nojekyll` | 让 GitHub Pages 直接发布静态文件 |

## GitHub Pages 部署方式

在 GitHub 仓库的 **Settings → Pages** 中，将 **Source** 设为 **Deploy from a branch**，选择 `main` 分支和 `/ (root)` 目录并保存。待部署成功后，点击 **Visit site** 打开网页。

## 素材来源

页面图标来自 [OpenMoji](https://openmoji.org/)，按 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 授权。原始图标：[脚印](https://openmoji.org/data/color/svg/1F463.svg)、[眼睛](https://openmoji.org/data/color/svg/1F440.svg)、[茶杯](https://openmoji.org/data/color/svg/1F375.svg)。网页使用仓库内的 SVG 文件，不从外部加载图标。
