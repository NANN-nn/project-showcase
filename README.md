# 吴思彤 · 交互作品集

我在福州大学学习数字媒体技术。这里收录了我参与制作的两款游戏、一款移动应用和一款浏览器端 3D 编辑器。每个项目都附有实机画面和我的具体分工。

[End of Shift](#end-of-shift)　/　[The Last Signal](#the-last-signal)　/　[PenPair](#penpair)　/　[SceneForge](#sceneforge)

## End of Shift

**第一人称解谜游戏 · Unity / Blender · 含 AI 辅助制作的界面插图**　｜　[下载 Windows 试玩版 · 188 MiB](https://github.com/NANN-nn/project-showcase/releases/download/v1.0/EndOfShift-AI-Latest.zip)

夜班开始时，控制室的三台监视器同时显示不同房间。对照日常照片发现异样后，玩家需要离开监控台，到现场确认原因，决定该带什么工具、怎样处理。

![游戏开始界面](media/shift0.png)

**我负责主要玩法设计与制作**

- 设计 5 类异常的识别线索、触发条件和处置步骤。比如气阀失常时，玩家要根据指针位置交替加压和减压，让三个通道都保持稳定。
- 在 Unity 中搭建控制室，接入三路实时画面，整合 Blender 场景、道具交互和设备面板，根据当前任务显示气阀、电闸或粉碎机的方向提示。进入监控或操作面板时，收起相应引导，避免遮挡关键画面。

<details><summary>查看员工手册与气阀操作界面</summary>

<img src="media/shift2.png" width="49%" alt="员工手册"> <img src="media/shift1.png" width="49%" alt="气阀面板">

</details>

## The Last Signal

**3D 叙事解谜游戏 · Unity**　｜　[下载 Windows 试玩版 · 135 MiB](https://github.com/NANN-nn/project-showcase/releases/download/v1.0/TheLastSignal-Windows.zip)

在失联的 ECHO-7 空间站，玩家只能通过摄像头观察环境，向机器人 PICO 输入文字指令。看清它的位置、判断它能到达哪里，是解开谜题的第一步。

<img src="media/signal1.png" width="49%" alt="机器人 PICO"> <img src="media/signal2.png" width="49%" alt="空间站房间视角">

**我独立完成策划与制作**

- 编写故事和任务流程，把寻找电源核心、激活中继设备等目标拆成连续的场景事件，安排玩家获得线索的时机。
- 在 Unity 中搭建空间站，连接文字指令、机器人动作和任务状态。通过画面变化和文字反馈，让玩家判断上一条指令是否生效，再决定下一步行动。

[查看游戏标题画面](media/signal0.png)

## PenPair

**植物养护移动应用 · React Native / Expo / Node.js / SQLite**

刚学养花时，用户可能看懂了教程，却不知道眼前这盆植物该怎么处理。我把问答入口做成一片贴在屏幕边缘的叶子。点开后，藤蔓伙伴会在当前页面展开，用户可以边看养护记录边提问。

<img src="media/plant0.png" width="31%" alt="收起时的叶片入口"> <img src="media/plant1.png" width="31%" alt="藤蔓伙伴与页内问答示例"> <img src="media/plant2.png" width="31%" alt="小屏手机上的对话布局">

*从左到右依次为叶片入口、页内问答和小屏手机布局。对话使用演示数据。*

**我负责产品设计与开发**

- 设计并实现植物伙伴的拖动、贴边收起和展开交互。切换页面时保留本次会话，根据用户正在查看的植物、课程或养护日期补充提问背景。
- 串联种植教学、日常任务、养护日历和离家计划。接入图片分析与文字建议服务，支持上传植物照片，查看可能的原因和养护建议。

## SceneForge

**浏览器端 3D 场景搭建工具 · Vue / Three.js · 团队项目**

用户可以从空白项目开始，挑选模型、布置场景并保存。团队成员可以把意见直接标在对应物体上，减少反复描述位置的沟通成本。

![庭院场景和属性面板](media/scene0.jpg)

[查看庭院示例的场景数据](SceneForge-Courtyard.json) · 17 个对象，包括平台、廊柱和台阶，可查看各对象的位置、角度和尺寸。

**我负责网站整体搭建与模块整合**

- 设计项目列表、模型库和编辑器之间的操作流程，串联新建项目、选取素材、保存和重新打开场景的过程。
- 把模型库、3D 视口和属性面板接入同一编辑器，支持在场景中放置模型、调整位置、旋转和缩放。

<img src="media/scene2.jpg" width="49%" alt="场景版本历史"> <img src="media/scene1.jpg" width="49%" alt="团队功能展示：对象批注">

*以上为演示项目界面，依次展示场景编辑、版本历史与对象批注。*

---

**试玩说明**　请在 Windows 上完整解压游戏压缩包，保留同目录的运行库和数据文件，再运行 `EndOfShift.exe` 或 `The Last Signal.exe`。PenPair 与 SceneForge 可点击截图查看原图。





