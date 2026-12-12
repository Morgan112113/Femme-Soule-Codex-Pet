# 梵醺儿 · Femme Soule for Codex

《酒鬼女神的酒诡》（Drunken Goddess Reflux）的非官方二次创作。为支持 V3 自定义伙伴的 Codex 桌面版制作。

梵醺儿会在你工作时敲敲手指，等你确认时歪头合掌，打招呼时举起一杯酒水。

![梵醺儿的举杯、跳跃、日常动作、八方向跑动和注视预览](preview.gif)

## 安装

1. 打开本仓库的 **Releases**，在最新版的 **Assets** 下下载 `femme-soule-codex-pet-v1.0.0.zip`。
2. 解压后，将整个 `femme-soule` 文件夹复制到下方的伙伴目录。如果已有同名文件夹，请先备份。
3. 在 Codex 设置的智能伙伴列表中选择 **梵醺儿**。如果列表没有更新，刷新自定义伙伴或重启 Codex。

| 系统或配置 | 伙伴目录 |
| --- | --- |
| Windows | `%USERPROFILE%\.codex\pets\` |
| macOS / Linux | `~/.codex/pets/` |
| 自定义 CODEX_HOME | 该目录下的 `pets` 文件夹 |

复制后，确认目录层级如下。也可以直接从本仓库复制 [femme-soule](femme-soule/) 文件夹。

```text
pets/
└── femme-soule/
    ├── pet.json
    └── spritesheet.webp
```

## 动作与格式

- 日常动作包括待机眨眼、举杯问候、跳跃、失误、等待、工作和检查。
- 八方向跑动，左右分别绘制。另有 16 个注视方向和一个正视格。
- 透明无损 WebP 图集为 1536 × 3536 像素，每格 192 × 208 像素。15 组四帧动画加上注视和正视，共占用 77 格。

## 创作说明与版权声明

本项目是《酒鬼女神的酒诡》（Drunken Goddess Reflux）的个人非官方二次创作，供同好免费交流与分享。项目与游戏开发商、发行商及 OpenAI 均无隶属关系，也未获得上述各方的官方背书。

### 制作方式

制作时，将角色设定图和从动作 GIF 中选取的关键帧作为参考图输入 ImageGen，生成像素角色与动画素材。随后在 Codex 中完成分帧、对齐、图集组装和适配检查。

制作过程中未自行训练或微调生成式 AI 模型，也未制作角色专属 LoRA。

### 权利归属

- 原作《酒鬼女神的酒诡》（Drunken Goddess Reflux）
- 原角色设计由 odyk 担任
- 原作角色及相关知识产权归 Alliance Arts Inc. 及相应权利人所有

本仓库仅提供像素伙伴、配置文件、动作预览及说明，不分发原作数字画集、官方设定图或原始动画 GIF。公开本项目不代表授予任何原作相关知识产权许可。

有关二次创作与再利用，请参阅 [Alliance Arts 官方二次创作指南](https://alliance-arts.co.jp/zh-CN/news-detail/2795/)。如有权利相关问题，欢迎通过 [GitHub Issues](https://github.com/Morgan112113/Femme-Soule-Codex-Pet/issues) 联系，我会配合处理。
