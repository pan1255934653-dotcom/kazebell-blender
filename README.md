# 风钟城　·　从南岸到云外

[English](README.en.md)　/　[打开工程](docs/opening.md)　/　[制作方法](docs/making.md)　/　[取景与设定](CANON.md)　/　[参与修改](CONTRIBUTING.md)

![浮城从云层中升起，沿外墙可以看到一层层回廊](docs/images/N0001.jpg)

起初，我只想试试，能不能让镜头从桥下飞过去，再抬头看见记忆里的那片天。

后来有人问，第一层的天空呢？也有人问，这个工程能不能拿回去自己改？

现在轮到你来放这台相机了。

## 先挑一个入口

**想打开整座城，下载 [Kazebell.blend](https://github.com/pan1255934653-dotcom/kazebell-blender/releases/download/v1.2.8/Kazebell.blend) 就好。** 用 Blender 5.3 打开，切到「百层合景」，输入第 **9** 帧。先用实体模式四处看看。想看钟楼上的日光，按 F12 前可以把输出比例降至 25%。

| 想做什么 | 文件 | 里面有什么 |
| --- | --- | --- |
| 改模型 | [主工程](https://github.com/pan1255934653-dotcom/kazebell-blender/releases/download/v1.2.8/Kazebell.blend) · 2.12 GB | 共享的城镇、百层结构、塔内、牧场、木屋，另有原版剪辑 |
| 换机位，改剪辑 | [配套包](https://github.com/pan1255934653-dotcom/kazebell-blender/releases/download/v1.2.8/Kazebell-Toolkit.zip) · 另需主工程 | 22 个取景预设、分镜机位、补光库、57 镜剪辑与场记。解压到主文件旁 |
| 看广场上空 | [第一层的天光](https://github.com/pan1255934653-dotcom/kazebell-blender/releases/download/v1.2.8/Kazebell-Daylight-1080p.mp4) · 46.56 秒 | 从钟楼下升起，看南廊的云 |
| 看风车和北塔 | [四点以后的谷地](https://github.com/pan1255934653-dotcom/kazebell-blender/releases/download/v1.2.8/Kazebell-Valley-1080p.mp4) · 25.44 秒 | 从风车报时到牧场窗外，日落时回望塔肩 |
| 看整趟旅程 | [从南岸到云外](https://github.com/pan1255934653-dotcom/kazebell-blender/releases/download/v1.2.8/Kazebell-Estuary-1080p.mp4) · 2 分 31.68 秒 | 47 镜，1080p，含原声 |
| 检查下载 | [SHA256SUMS](https://github.com/pan1255934653-dotcom/kazebell-blender/releases/download/v1.2.8/SHA256SUMS) | 五项下载的校验值，方法见[打开说明](docs/opening.md) |

大文件在 [Releases](https://github.com/pan1255934653-dotcom/kazebell-blender/releases/tag/v1.2.8)。「Code → Download ZIP」只包含这页的图文、表格和许可。配套包中的 **57 镜** 为可编辑的三维场景条带与混音，共 4,776 帧，尚未整片重渲。上表的三条影片可直接看。

## 同一座城，两个方向

| 南边，朝外周看 | 北边，朝塔看 |
| --- | --- |
| ![南廊钟尖和天空](docs/images/Clock-Sky.jpg) | ![托尔巴纳与塔](docs/images/Valley-Sky.jpg) |
| `Kazebell-Sky.blend` · 第 52 帧 | `Kazebell-Valley.blend` · 第 12 帧 |

广场正上方保留了二层底板。向南转，光从层板边缘照进来。向北看，风车镇尽头的迷宫塔正好接上二层。我们把原著中能核对的部分、观众的问题和自己做的选择，分开写在了[取景笔记](CANON.md)里。

## 从一处细节开始

| 百层外沿 | 二十二层 |
| --- | --- |
| ![浮城的外廊和云层](docs/images/N0610.jpg) | ![湖岸边的木屋](docs/images/N0006.jpg) |
| 「百层合景」第 610 帧，近看外廊的窗框和支撑 | 「林间草庭」第 3 帧，近看窗下的木柴和落雨的石盂 |

- 想重走一次镜头，可以对照 [47 镜场记](readings/edit.csv) 或 [57 镜场记](readings/skylight.csv)。
- 想看看塔里怎么走，有 [西翼平面图](docs/west-plan.svg) 和 [塔内二十层](docs/tower.md)。
- 想核对尺寸，可以翻 [楼层、地点与视线](readings/README.md) 和 [模型检查笔记](docs/models.md)。

这里有一百层的外形和层间结构，详细建模集中在取景区域。上层仍有大片地方等人来做。工程没有战斗系统，也没有为每一层制作完整内景。

## 留一盏灯给下一位

如果你只想把窗边那盏灯调暖一点，也欢迎把前后两张图贴到 [Issues](https://github.com/pan1255934653-dotcom/kazebell-blender/issues)。告诉我从哪一层、哪台相机看，为什么那样更像你记得的地方。[怎么参与](CONTRIBUTING.md)

独立同人创作，灵感来自川原砾的《刀剑神域》，与原作权利方无隶属关系。作者有权许可的原创部分按 [CC BY-NC 4.0](LICENSE) 供非商业分享与改编。再发布时请注明作者、来源、许可和改动，保留[素材署名与原许可](CREDITS.txt)。

**风钟城**　·　[pan1255934653-dotcom](https://github.com/pan1255934653-dotcom)
