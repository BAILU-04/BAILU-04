# 你好，我是柴佳丽 👋

<a href="https://bailu-04.github.io/"><picture><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/BAILU-04/BAILU-04/874aeb5761a941e309045a0f420b3524d4fc952c/assets/terminal-mobile.svg"><img width="100%" src="https://raw.githubusercontent.com/BAILU-04/BAILU-04/874aeb5761a941e309045a0f420b3524d4fc952c/assets/terminal.svg" alt="柴佳丽 BAILU · 深圳 · AI 产品经理。点击打开作品集，体验 CinePilot、MioBot、AIPM Workbench 和暮钟食堂。"></picture></a>

我在深圳，正在寻找 **AI 产品经理** 的机会。我设计 AI 创作工具、个人助手和研发工作台，希望用户能保留 AI 做对的部分，只改出错的那一步。

**[个人作品集 ↗](https://bailu-04.github.io/)** · [项目案例](https://bailu-04.github.io/#works) · [工具箱](https://bailu-04.github.io/#tools) · [设计笔记](https://bailu-04.github.io/#notes)

## 交互案例 <sub>Selected work</sub>

点「展开」可以直接在这里对比结果。点项目图进入三步演示，跟着高亮提示操作。

<a href="https://bailu-04.github.io/#case-cinepilot"><img align="right" width="29%" src="https://raw.githubusercontent.com/BAILU-04/BAILU-04/main/assets/coast.webp" alt="《海岸列车》四张分镜，点击试改字幕"></a>

### [CinePilot](https://github.com/BAILU-04/CinePilot) <sub>AIGC 漫剧工作台</sub>

画面里已经有海、有列车，旁白还要交代地点吗？我把字幕和镜头分开编辑，方便创作者来回试几种语气，单独撤销其中一句。

**[给《海岸列车》改字幕 →](https://bailu-04.github.io/#case-cinepilot)** · [实机界面](https://bailu-04.github.io/CinePilot/) · [导出验证](https://github.com/BAILU-04/CinePilot/blob/main/docs/verification.md)

<details>
<summary>展开《海岸列车》第一镜，比较两句旁白</summary>

| 版本 | 字幕 | 留给观众的信息 |
| --- | --- | --- |
| 原句 | 我赶上了海边的末班车。 | 地点和时间 |
| 改稿 | 还好，赶上了。 | 一路赶车后终于松了口气 |

改这一句时，四张分镜和每镜两秒的时长都保留。打开演示，点「编辑字幕」就能试自己的版本。

</details>

<br clear="right">

<a href="https://bailu-04.github.io/#case-miobot"><img align="right" width="29%" src="https://raw.githubusercontent.com/BAILU-04/BAILU-04/main/assets/miobot.webp" alt="MioBot 桌面端聊天与安排，点击设置模拟提醒"></a>

### [MioBot](https://github.com/BAILU-04/MioBot) <sub>个人 AI 助手</sub>

“明天提醒我整理访谈纪要。”助手知道要做什么，却不知道几点提醒。我让它只追问缺少的时间，用户不用重说一遍。

**[用对话设置提醒 →](https://bailu-04.github.io/#case-miobot)** · [运行说明](https://github.com/BAILU-04/MioBot#readme) · [功能边界](https://github.com/BAILU-04/MioBot/blob/main/docs/FEATURES.md)

<details>
<summary>展开对话，看看哪条提醒可以直接创建</summary>

| 你说 | 助手的处理 |
| --- | --- |
| 明天提醒我整理访谈纪要 | 追问「明天几点提醒你？」 |
| 两分钟后提醒我喝水 | 创建一条一次性提醒 |
| 每天提醒我开会 | 说明演示仅支持一次性提醒 |

在「安排」里暂停任务后，「模拟到点」会停用。恢复任务后可以再次测试，页面不会发送系统通知。

</details>

<br clear="right">

<a href="https://bailu-04.github.io/#case-aipm"><img align="right" width="29%" src="https://raw.githubusercontent.com/BAILU-04/BAILU-04/main/assets/aipm-workbench.webp" alt="AIPM Workbench 蓝图库，点击体验 PRD 验收"></a>

### [AIPM Workbench](https://github.com/BAILU-04/AIPM-Workbench) <sub>AI 产品研发工作台</sub>

“周五前小林要交新版原型。登录页文案也要改。”第二条没说谁负责，我把决定权留给验收人，确认处理规则后再导出需求文档。

**[验收一份 PRD →](https://bailu-04.github.io/#case-aipm)** · [任务回放](https://bailu-04.github.io/AIPM-Workbench/) · [版本验证](https://github.com/BAILU-04/AIPM-Workbench/blob/main/docs/EVIDENCE.md)

<details>
<summary>展开验收预览，对比两种处理规则</summary>

| 处理规则 | 导出结果 |
| --- | --- |
| 保留并标记 | 导出两条。第二条的负责人和截止日均为「待确认」。 |
| 暂存到待确认区 | 只导出小林的原型任务，登录页文案等补齐信息再导出。 |

验收时要核对两条待办的去向。改写验收标准之后，工作台会要求重新确认。

</details>

<br clear="right">

<a href="https://bailu-04.github.io/#case-duskbell"><img align="right" width="29%" src="https://raw.githubusercontent.com/BAILU-04/BAILU-04/main/assets/duskbell-live.webp" alt="暮钟食堂第二夜营业实机画面，点击试烤肋排"></a>

### [暮钟食堂](https://github.com/BAILU-04/duskbell-tavern) <sub>狩猎与餐厅经营</sub>

同一份烤肋排，晚送 40 秒会少赚多少？我把客人当下的评价和打烊账本连起来，让玩家能看出下一单该先顾火候还是上菜速度。

**[试烤一份肋排 →](https://bailu-04.github.io/#case-duskbell)** · [试玩完整游戏](https://bailu-04.github.io/duskbell-tavern/) · [版本记录](https://github.com/BAILU-04/duskbell-tavern/blob/main/RELEASE_NOTES.md)

<details>
<summary>展开打烊账本，对比两次上菜的收益</summary>

两次都把肋排烤到两面金黄，菜价同为 24 铜钱。

| 客人等了 | 满意度 | 小费 | 奖金 | 净收益 |
| --- | ---: | ---: | ---: | ---: |
| 10 秒 | 95 | 6 | 23 | 53 |
| 50 秒 | 60 | 0 | 4 | 28 |

晚送 40 秒，少赚 **25 铜钱**。小费少了 6，奖金少了 19。这里按作品集的单桌练习计算，未计入完整游戏的工资和损坏。

</details>

<br clear="right">

## 更多作品 <sub>Explore</sub>

- [百妖牌馆 · 十三张](https://bailu-04.github.io/#case-baiyao)　怎样让玩家一眼看清三墩牌的搭配？
- [麦麦点餐挑战](https://bailu-04.github.io/#case-challenge)　先选单点或套餐，再揭晓整单价格。
- [六篇设计笔记](https://bailu-04.github.io/#notes)　从字幕时间轴到打烊账本，记录每个决定背后的取舍和验证方法。

<details>
<summary>运行与开发文档</summary>

- **CinePilot**　[本地运行](https://github.com/BAILU-04/CinePilot#本地运行) · [验证记录](https://github.com/BAILU-04/CinePilot/blob/main/docs/verification.md)
- **MioBot**　[开发记录](https://github.com/BAILU-04/MioBot/blob/main/docs/DEVELOPMENT.md) · [跨端连接](https://github.com/BAILU-04/MioBot/blob/main/docs/MOBILE.md)
- **AIPM Workbench**　[产品设计](https://github.com/BAILU-04/AIPM-Workbench/blob/main/docs/PRODUCT.md) · [版本验证](https://github.com/BAILU-04/AIPM-Workbench/blob/main/docs/EVIDENCE.md)
- **暮钟食堂**　[玩法介绍](https://github.com/BAILU-04/duskbell-tavern#readme) · [版本记录](https://github.com/BAILU-04/duskbell-tavern/blob/main/RELEASE_NOTES.md)

</details>
