# Academic-PPT-Prompt

一份用于论文精读、组会和科研答辩的中文 PPT 提示词。上传研究材料和版式参考图，按需修改 **【】中的内容**，即可向 AI 描述你需要的学术汇报。

**[复制完整提示词](prompts/academic-ppt-zh.md)** · [查看参考效果图](#参考效果图) · [浏览 ResNet 全部 12 页](examples/ResNet/README.md) · [获取 PPTX 示例](examples/ResNet/ResNet.pptx)

## 效果预览

以下四页来自同一份 ResNet 论文汇报。点击图片可查看大图。

| 研究背景与原始曲线 | 残差块与数学表达 |
| :---: | :---: |
| [![第 2 页，普通网络加深后的训练误差](examples/ResNet/preview/slide-02.png)](examples/ResNet/preview/slide-02.png) | [![第 3 页，残差块的两条路径与残差函数](examples/ResNet/preview/slide-03.png)](examples/ResNet/preview/slide-03.png) |
| **三种捷径连接的对照** | **单模型与集成模型的评估** |
| [![第 7 页，三栏比较恒等捷径与投影捷径](examples/ResNet/preview/slide-07.png)](examples/ResNet/preview/slide-07.png) | [![第 8 页，区分验证集与测试集的错误率](examples/ResNet/preview/slide-08.png)](examples/ResNet/preview/slide-08.png) |

## 快速使用

1. **准备内容。** 整理自己的大纲、论文 PDF、数据或实验图片，按实际需要上传。
2. **上传版式参考。** 下载并上传[参考图 1](references/style-01.jpg)和[参考图 2](references/style-02.jpg)，也可以换成自己喜欢的效果图。标明哪些图片只供排版参考。
3. **复制提示词。** 打开[完整提示词](prompts/academic-ppt-zh.md)，复制代码块，替换需要调整的 `【】` 内容。满意的默认值可以直接保留。
4. **生成并核对。** 将提示词和附件发给支持读取附件、导出 PPTX 的 AI 工具。打开文件，核对数字、图表、引用和投影时的字号。

无需安装插件或运行脚本。不同工具对 PDF 原图提取、可编辑图表和逐页检查的支持程度不同。

## 如何修改【】中的内容

| 想调整的项目 | 默认值 | 修改示例 |
| --- | --- | --- |
| 研究材料 | 【大纲、文档、论文、数据和图片】 | 【附件中的论文 PDF 和汇报大纲】 |
| 版式参考 | 【图片】 | 【style-01.jpg 和 style-02.jpg】 |
| 主题色与画幅 | 【#003F9C】、【16:9】 | 【#004080】、【4:3】 |
| 主色与正文颜色 | 【白色】、【深蓝色】、【淡蓝色】、【黑色】 | 可按学校或课题组的配色修改 |
| 字体、字号与行距 | 【黑体加粗24-26号字体】、【宋体18-22号】、【times new roman】、【1.5】 | 将正文字号改为【宋体20-22号】 |
| 重点词数量与颜色 | 每页不超过【5】个，白底用【红色】，深蓝底用【黄色】 | 将重点词上限改为【3】个 |

改变画幅时，请同步修改「可编辑性」中的 `16:9`。改变重点词上限时，请同步修改「最终检查」中的 `5`。文献格式里的 `[文献类型]` 由实际来源决定，例如期刊用 `[J]`，会议论文用 `[C]`。

### 用 ResNet 试一次

下载 [CVPR 正式版论文 PDF](https://openaccess.thecvf.com/content_cvpr_2016/papers/He_Deep_Residual_Learning_CVPR_2016_paper.pdf)，与两张参考图一起上传。将提示词首句中的材料和图片分别改为【附件中的 ResNet 论文 PDF】和【style-01.jpg、style-02.jpg】，再在末尾补充以下要求。

```text
请制作一份用于计算机视觉组会的中文论文汇报，共 12 页，含封面。
重点解释普通网络的训练退化、残差块与捷径连接，比较 ImageNet 和 CIFAR-10 上的实验结果，并说明目标检测实验的发现。
请区分单模型与集成模型、验证集与测试集，逐页标明引用图表在 PDF 中的位置。
```

上面是针对这篇论文的使用示范。仓库保留了提示词定稿前生成的 [ResNet 示例](examples/ResNet/README.md)，便于对照。新版允许按大纲省略总结栏，页面拥挤时应删除总结栏。

## 参考效果图

两张长图各含三页，适合一起上传。图中的课题、姓名、单位、实验结果和参考文献均不作为新汇报的内容来源。

| [参考图 1 · 封面、双栏与三栏](references/style-01.jpg) | [参考图 2 · 对比、论文解读与数据布局](references/style-02.jpg) |
| :---: | :---: |
| [![深蓝封面、研究背景与相关研究的三页版式参考](references/style-01.jpg)](references/style-01.jpg) | [![三栏对比、论文介绍和图表数据的三页版式参考](references/style-02.jpg)](references/style-02.jpg) |

## 素材来源

示例依据 He 等人发表于 CVPR 2016 的 [Deep Residual Learning for Image Recognition](https://doi.org/10.1109/CVPR.2016.90) 制作。[逐页索引](examples/ResNet/README.md)列出各页对应的原论文图表和 PDF 页码。

参考效果图由项目创建者提供。论文原图保留原始配色和标注。相关素材的权利归各自权利人所有，转载或改编前请确认相应授权。
