# 吴思彤 · 交互作品集

我在福州大学学习数字媒体技术。这里收录了我参与制作的两款游戏、一款移动应用和一款浏览器端 3D 编辑器。每个项目都附有实机画面和我的具体分工。

[End of Shift](#end-of-shift)　/　[The Last Signal](#the-last-signal)　/　[PenPair](#penpair)　/　[SceneForge](#sceneforge)

## End of Shift

**第一人称解谜游戏 · Unity / Blender**　｜　[下载 Windows 试玩版 · 182 MB](https://github.com/NANN-nn/project-showcase/releases/download/v1.0/EndOfShift-Windows.zip)

夜班开始时，控制室的三台监视器同时显示不同房间。对照日常照片发现异样后，玩家需要离开监控台，到现场确认原因，决定该带什么工具、怎样处理。

![控制室的三路监控](media/shift0.png)

**我负责主要玩法设计与制作**

- 设计 5 类异常的识别线索、触发条件和处置步骤。比如气阀失常时，玩家要根据指针位置交替加压和减压，让三个通道都保持稳定。
- 在 Unity 中搭建控制室，接入三路实时画面，整合 Blender 场景、道具交互和设备面板，让玩家能从现场的操作结果判断异常是否解除。

<details><summary>查看员工手册与气阀操作界面</summary>

<img src="media/shift2.png" width="49%" alt="员工手册"> <img src="media/shift1.png" width="49%" alt="气阀面板">

</details>

## The Last Signal

**3D 叙事解谜游戏 · Unity**　｜　[下载 Windows 试玩版 · 136 MB](https://github.com/NANN-nn/project-showcase/releases/download/v1.0/TheLastSignal.zip)

在失联的 ECHO-7 空间站，玩家只能通过摄像头观察环境，向机器人 PICO 输入文字指令。看清它的位置、判断它能到达哪里，是解开谜题的第一步。

<img src="media/signal1.png" width="49%" alt="机器人 PICO"> <img src="media/signal2.png" width="49%" alt="空间站房间视角">

**我独立完成策划与制作**

- 编写故事和任务流程，把寻找电源核心、激活中继设备等目标拆成连续的场景事件，安排玩家获得线索的时机。
- 在 Unity 中搭建空间站，连接文字指令、机器人动作和任务状态。通过画面变化和文字反馈，让玩家判断上一条指令是否生效，再决定下一步行动。

[查看游戏标题画面](media/signal0.png)

## PenPair

**植物养护移动应用 · React Native / Expo / Node.js / SQLite**

新手选好一盆植物后，可以先了解它的生长习性，再查看今天需要做的事。准备出门时，还能提前安排离家期间的养护。

<img src="media/plant0.png" width="31%" alt="种植教学"> <img src="media/plant1.png" width="31%" alt="日常养护"> <img src="media/plant2.png" width="31%" alt="养护日历">

**我负责产品设计与开发**

- 围绕用户当前选中的植物，串联种植教学、当日任务和养护日历。用户完成任务后，可以回到日历核对养护记录。
- 实现从上传植物照片到查看可能原因和养护建议的流程。接入图片分析与文字建议服务，完成云端部署，并用示例图片和文字请求验证返回结果。

## SceneForge

**浏览器端 3D 场景搭建工具 · 团队项目**

用户可以从空白项目开始，挑选模型、布置场景并保存。团队成员可以把意见直接标在对应物体上，减少反复描述位置的沟通成本。

![模型库、庭院场景和属性面板](media/scene0.png)

**我负责网站整体搭建与模块整合**

- 设计项目列表、模型库和编辑器之间的操作流程，串联新建项目、选取素材、保存和重新打开场景的过程。
- 把模型库、3D 视口和属性面板接入同一编辑器，支持在场景中放置模型、调整位置、旋转和缩放。

<img src="media/scene2.png" width="49%" alt="选中模型进行编辑"> <img src="media/scene1.png" width="49%" alt="团队功能展示：对象批注">

---

**试玩说明**　请在 Windows 上完整解压游戏压缩包，保留同目录的运行库和数据文件，再运行 `EndOfShift.exe` 或 `The Last Signal.exe`。PenPair 与 SceneForge 可点击截图查看原图。
