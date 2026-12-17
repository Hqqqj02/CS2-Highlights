![集锦生成 · CS2 Highlights｜把 5E 录像剪成双视角集锦](assets/cover.png)

<p align="center">
  <a href="https://github.com/Hqqqj02/CS2-Highlights/releases/latest/download/CS2-Highlights-Windows-x64.zip"><img src="assets/download.png" alt="下载 Windows 64 位便携版 ZIP" width="248"></a>
  &nbsp;
  <a href="https://github.com/Hqqqj02/CS2-Highlights/releases/download/v2026.12.17/CS2-Highlights-Nuke-4Kills-1080p60.mp4"><img src="assets/sample.png" alt="下载 26 秒 Nuke 四杀有声样片 MP4" width="224"></a>
</p>

<p align="center">
  <a href="#快速开始">快速开始</a>　·　<a href="./使用说明.md">使用说明</a>　·　<a href="https://github.com/Hqqqj02/CS2-Highlights/releases/latest">版本与文件校验</a>
</p>

**集锦生成** 能从 5E 的 CS2 录像里找出你的每次击杀。选好想留的镜头，就能导出带游戏原声的 **1080p 60 fps MP4**。想知道对手当时看见了什么？打开「附加敌方第一视角」，每段高光后就会接上对手的回放。

## Nuke 四杀实录

第 6 回合，先用 MP9 拿下第一人，再用 AK-47 完成三次击杀。下面是最后一组镜头，先看自己的 4 秒，再看对手的 2.5 秒。

[![Nuke 四杀的最后一组镜头，主视角击杀后切到对手的第一视角](assets/nuke-replay.webp)](https://github.com/Hqqqj02/CS2-Highlights/releases/download/v2026.12.17/CS2-Highlights-Nuke-4Kills-1080p60.mp4)

首页循环预览无声。**[下载完整有声原片](https://github.com/Hqqqj02/CS2-Highlights/releases/download/v2026.12.17/CS2-Highlights-Nuke-4Kills-1080p60.mp4)** · 26 秒 · 4 次击杀 · 8 段画面 · 167.8 MiB

## 快速开始

需要 **64 位 Windows、Steam 和已安装的 CS2**。生成前登录 Steam，退出正在运行的 CS2。

1. **解压程序。** 下载 [Windows 便携版 ZIP](https://github.com/Hqqqj02/CS2-Highlights/releases/latest/download/CS2-Highlights-Windows-x64.zip)，完整解压到可写目录，双击 `集锦生成.exe`。已包含 Python 运行环境和 FFmpeg。
2. **拖入录像。** 把从 5E 下载的录像 ZIP 或 `.dem` 文件拖进窗口，也可以点「导入录像」。录像 ZIP 通常无需解压。
3. **选人，勾选片段，点「生成集锦」。** 左侧选玩家，右侧默认全选。完成后点「播放成片」，或在 `生成视频` 文件夹找到 MP4。

## 照着剪一条四杀

先点「全不选」，再勾选第 6 回合的四行，打开「附加敌方第一视角」。右下角会显示 **已选 4 段 ＋ 敌方 4 段，预计 00:26**。截图使用示例玩家和对局数据。

![集锦生成选片界面，选中第 6 回合的四次击杀并开启敌方回放](assets/studio.png)

<details>
<summary><strong>只剪某几种武器？展开看 MP9 和 AK-47 的多选示例</strong></summary>

点「全部武器」，依次勾选 MP9 和 AK-47。菜单里的数字是全场使用这把武器的击杀数，右下角才是本次选中的击杀数和预计片长。

![武器多选菜单，同时勾选 AK-47 和 MP9](assets/weapons.png)

</details>

| 想保留的画面 | 剪辑方式 |
| --- | --- |
| 开枪前的走位 | 主视角默认取击杀前 3 秒、后 1 秒。调整秒数会重新计算片段并恢复全选 |
| 对手的反应 | 开启敌方视角后，每次击杀追加对手被击杀前 2 秒、后 0.5 秒的回放 |
| 连续击杀 | 同回合重叠或首尾相接的主视角会合并。例如双杀会先播完整交火，再依次回放两位对手的视角 |
| 不同画质 | 可选 1080p 或 720p，帧率可选 60 或 30 fps |

只统计正式回合中对敌方玩家的击杀。遇到回合边界或提前阵亡，实际片段可能更短。Demo 无法还原的对手视角会在生成时提示。

## 后台录制和耗时

回放在独立的 Windows 桌面上运行。生成时可以最小化软件，继续写文档、浏览网页或聊天。程序只静音本次回放，成片按正常速度播放，保留游戏原声。桌面、麦克风和其他应用的声音不会录入成片。

**右下角的预计时长是成片长度。** 实际生成还需要加载地图、定位、录制和拼接。下面是另一场 Nuke 的实测，使用 RTX 3060 Laptop，以 1080p 60 fps 生成 19 次击杀、18 段主视角和 19 段敌方回放，成片约 2 分钟。

| 生成条件 | 从点击生成到拿到 MP4 |
| --- | ---: |
| 首次建立回放索引，录制全部 37 段 | 8 分 45 秒 |
| 已有回放索引，重新录制全部 37 段 | 8 分 25 秒 |
| 相同选片和画质，复用全部 37 段 | 26 秒 |

这是单台电脑的实测。地图、镜头数量、硬件和同时运行的程序都会影响耗时。

## 常见问题

<details>
<summary><strong>Steam、CS2 和工具可以放在不同盘吗？中文路径可以吗？</strong></summary>

可以。程序从注册表读取 Steam 的安装位置，再查找 Steam 游戏库中的 CS2。支持常见中文目录。遇到路径过长或回放组件初始化失败，可以将整个程序文件夹移到 `D:\CS2Highlights` 这样的短路径，保持 `_internal`、`runtime` 和 `集锦生成.exe` 的相对位置。

</details>

<details>
<summary><strong>导入后为什么没看到对局？</strong></summary>

手动放入文件时，程序只扫描 `放入录像` 的第一层。等下载完成后点「重新扫描」。每个 ZIP 应包含一份未加密的 DEM。若有多份录像或其中的 DEM 超过 2 GiB，请先解压，再单独导入 `.dem` 文件。

</details>

<details>
<summary><strong>录制时要保持什么状态？为什么有时会补录？</strong></summary>

保持电脑唤醒和 Steam 登录，等生成完成后再打开 CS2。录制仍会占用显卡、CPU 和磁盘资源。需要停止时点「取消生成」，等待回放退出。

程序优先使用可用的 NVIDIA 硬件编码，也支持 CPU 编码。直录失败时会尝试在后台用兼容方式补录缺少的镜头，并提示耗时可能增加。录像、游戏版本、画质、视角和时间范围相同的合格镜头可以复用。

</details>

<details>
<summary><strong>哪里能找到选片清单、生成记录和组件说明？</strong></summary>

点「导出清单」可将选片结果保存到 `生成视频/剪辑清单`。每次生成的 `生成视频/_tasks/任务编号/clips.json` 会记录录制方式、缓存命中和遗漏镜头。最近一次错误见 `data/last-error.log`。

程序使用 demoparser2 解析 Demo，CS Demo Manager 调度回放，HLAE 采集游戏画面，FFmpeg 编码并合成 MP4。详见[使用说明](./使用说明.md)。

</details>
