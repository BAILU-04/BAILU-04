# 你好，我是柴佳丽 👋

<a href="https://bailu-04.github.io/"><picture><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/BAILU-04/BAILU-04/01634db77a26f2616a58d4b071ffdacf47a803ce/assets/terminal-mobile.svg"><img width="100%" src="https://raw.githubusercontent.com/BAILU-04/BAILU-04/01634db77a26f2616a58d4b071ffdacf47a803ce/assets/terminal.svg" alt="柴佳丽 BAILU · 深圳 · AI 产品经理。点击打开作品集，体验 CinePilot、MioBot、AIPM Workbench 和暮钟食堂。"></picture></a>

<p>我围绕 AIGC 内容创作、AI 陪伴与 Agent 工作流做产品设计。<br>
近期在做漫剧创作工具和个人助手，重点打磨单镜改稿、跨会话记忆和对话提醒。<br>
从用户反馈和失败案例出发，把方案做成<a href="https://bailu-04.github.io/#works">可以上手体验的原型</a>，再用同一组任务对比改动前后的效果。</p>

## 交互案例 <sub>Selected work</sub>

点击动图，进入作品集亲自体验。推荐先试 **[《海岸列车》](https://bailu-04.github.io/#case-cinepilot)**，改一句旁白，再连播四个镜头。

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <p><strong>CinePilot</strong><br><sub>漫剧工作台 · AI 产品经理</sub></p>
      <p><a href="https://bailu-04.github.io/#case-cinepilot"><img width="100%" src="https://raw.githubusercontent.com/BAILU-04/BAILU-04/main/assets/demos/cinepilot.gif" alt="CinePilot 操作录屏。修改《海岸列车》第一句字幕，再连播四个镜头查看效果。点击亲自体验。"></a></p>
      <p align="left">为避免改一句字幕就重做整段视频，我把字幕和画面分开，支持逐镜修改和撤销。</p>
      <p align="left"><strong>样片实测</strong>　《午后的窗边》改字幕后，复用原画面导出 1080p 视频。</p>
      <a href="https://bailu-04.github.io/#case-cinepilot"><strong>试改一句字幕 ↗</strong></a>
    </td>
    <td width="50%" align="center" valign="top">
      <p><strong>MioBot</strong><br><sub>AI 助手 · 产品负责人</sub></p>
      <p><a href="https://bailu-04.github.io/#case-miobot"><img width="100%" src="https://raw.githubusercontent.com/BAILU-04/BAILU-04/01634db77a26f2616a58d4b071ffdacf47a803ce/assets/demos/miobot.gif" alt="MioBot 操作录屏。用对话补充提醒时间，暂停、恢复任务并模拟通知送达。点击亲自体验。"></a></p>
      <p align="left">助手答应了却没设提醒。我让它先核对时间，建好任务再回复“已设置”。</p>
      <p align="left"><strong>功能交付</strong>　同一条提醒能在电脑和手机上查看，重连也不会重复创建。</p>
      <a href="https://bailu-04.github.io/#case-miobot"><strong>设置对话提醒 ↗</strong></a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <p><strong>AIPM</strong><br><sub>研发工作台 · 项目发起人</sub></p>
      <p><a href="https://bailu-04.github.io/#case-aipm"><img width="100%" src="https://raw.githubusercontent.com/BAILU-04/BAILU-04/01634db77a26f2616a58d4b071ffdacf47a803ce/assets/demos/aipm.gif" alt="AIPM Workbench 操作录屏。比较两种缺失信息处理规则，核对待办并完成 PRD 验收。点击亲自体验。"></a></p>
      <p align="left">AI 写好初稿，团队还要判断能否交付。我把运行结果和人工验收分开记录，标出待复核项。</p>
      <p align="left"><strong>产品交付</strong>　梳理 17 条需求，明确六个研发阶段的交付物和验收条件。</p>
      <a href="https://bailu-04.github.io/#case-aipm"><strong>验收一份 PRD ↗</strong></a>
    </td>
    <td width="50%" align="center" valign="top">
      <p><strong>暮钟食堂</strong><br><sub>经营游戏 · 玩法设计</sub></p>
      <p><a href="https://bailu-04.github.io/#case-duskbell"><img width="100%" src="https://raw.githubusercontent.com/BAILU-04/BAILU-04/main/assets/demos/duskbell.gif" alt="暮钟食堂 操作录屏。给肋排翻面、装盘，对比等候 10 秒和 50 秒的结账收益。点击亲自体验。"></a></p>
      <p align="left">少赚了钱，是火候不对还是上菜太慢？我把顾客评价与账本明细关联，让玩家查清原因。</p>
      <p align="left"><strong>单桌练习</strong>　火候不变，肋排晚送 40 秒，小费和奖金合计少了 25 铜钱。</p>
      <a href="https://bailu-04.github.io/#case-duskbell"><strong>试烤一份肋排 ↗</strong></a>
    </td>
  </tr>
</table>

<p align="center">
  <strong><a href="https://bailu-04.github.io/#works">浏览作品集 ↗</a></strong> &nbsp;·&nbsp; <a href="https://bailu-04.github.io/#notes">设计笔记</a> &nbsp;·&nbsp; <a href="https://bailu-04.github.io/#tools">工具箱</a>
</p>

## 设计取舍 <sub>Design decisions</sub>

**信息不全时，AI 该先问，还是先做？** 我会先看出错的代价。提醒时间猜错了，用户可能错过约定，所以助手要先问清楚。访谈里没提负责人，AI 可以先整理纪要，把缺项标出来。

<details>
<summary><strong>CinePilot</strong>　先做局部改稿，暂缓多人协作</summary>

编导已经选好镜头，只想改一句旁白。重新生成视频既要多花钱，又可能让角色的动作和上一镜接不上。

我按**返工范围和恢复难度**排优先级。改稿会直接影响交片，哪怕一个人创作也绕不开。所以首版先让创作者试做单镜小样，确认后再批量生成。改字幕沿用原视频，改画面只重做受影响的镜头。

**怎么验收**　我关注人工改稿用时和单个合格镜头的生成成本。在《午后的窗边》5 秒样片测试中，**改字幕没有触发新的图片或视频生成任务**，最终导出了 1080p 成片。

在《海岸列车》里，可以连改两镜字幕，再只撤销第一镜。第二镜的改稿应该保留，四个镜头的画面和时长都不变。

**[给《海岸列车》改字幕 →](https://bailu-04.github.io/#case-cinepilot)** · [实机界面](https://bailu-04.github.io/CinePilot/) · [导出验证](https://github.com/BAILU-04/CinePilot/blob/main/docs/verification.md) · [项目仓库](https://github.com/BAILU-04/CinePilot)

</details>

<details>
<summary><strong>MioBot</strong>　用任务记录核对助手的承诺</summary>

助手说“好的，明天提醒你”，后台却没建任务。用户可能直到错过提醒才发现问题。

我把首版的提醒功能限定为一次性任务，要求助手**根据工具执行结果回复**。任务建好后，用户能在「安排」里核对时间和内容。我用同一个喝水提醒，测试助手能否分清三种情况。

| 用户怎么说 | 助手应该怎么做 |
| --- | --- |
| 明天提醒我喝水 | 保留事项和日期，只追问几点。 |
| 两分钟后提醒我喝水 | 直接创建，在「安排」里显示执行时间。 |
| 每天提醒我喝水 | 说明暂不支持重复提醒，不创建任务。 |

**怎么验收**　任务创建和通知送达要分开验证。暂停后，任务记录仍在，「模拟到点」应停用。恢复后才能模拟送达。作品集演示不会发送系统通知。

**[用对话设置提醒 →](https://bailu-04.github.io/#case-miobot)** · [运行说明](https://github.com/BAILU-04/MioBot#readme) · [功能边界](https://github.com/BAILU-04/MioBot/blob/main/docs/FEATURES.md) · [项目仓库](https://github.com/BAILU-04/MioBot)

</details>

<details>
<summary><strong>AIPM Workbench</strong>　让团队确认任务归属</summary>

“周五前小林要交新版原型。登录页文案也要改。”第二句没提负责人和截止日。沿用上一句，就可能把文案误派给小林。直接删掉，又会漏掉需求。

我让 AI 提取原话里明确的信息，再由验收人根据**文档的用途**决定第二条待办的去向。

| 文档用途 | 我的选择 |
| --- | --- |
| 需求评审 | 选「保留并标记」，两条都列出，文案的负责人和截止日标为「待确认」。 |
| 开发排期 | 选「暂存到待确认区」，只有原型任务进入执行清单，文案任务等信息补齐后再排期。 |

**怎么验收**　用同一段访谈切换两种规则，核对两条待办的去向。再改写验收标准，系统应取消「验收标准符合我的要求」这一项的勾选，防止新版本沿用旧结论。

**[验收一份 PRD →](https://bailu-04.github.io/#case-aipm)** · [任务回放](https://bailu-04.github.io/AIPM-Workbench/) · [版本验证](https://github.com/BAILU-04/AIPM-Workbench/blob/main/docs/EVIDENCE.md) · [项目仓库](https://github.com/BAILU-04/AIPM-Workbench)

</details>

<details>
<summary><strong>暮钟食堂</strong>　用两次结账找出收入差距</summary>

一份肋排卖出去，收入却比上一单低。只显示总分，玩家很难判断下一单该盯紧火候，还是先给等得久的客人上菜。

我让玩家上菜时看到客人的反应，打烊时再从账本里看清每笔得失。为了验证等待时间的影响，我把肋排都烤到两面金黄，菜价固定为 24 铜钱，**只改变上菜时间**。

| 单桌练习 | 等 10 秒 | 等 50 秒 |
| --- | ---: | ---: |
| 满意度 | 95 | 60 |
| 小费 | 6 | 0 |
| 奖金 | 23 | 4 |
| 净收益 | **53** | **28** |

晚送 40 秒，少赚的 25 铜钱里，**小费少了 6，奖金少了 19**。火候已经合适，玩家下一次可以优先调整出餐顺序。单桌练习未计入完整游戏的工资和损坏。

**[试烤一份肋排 →](https://bailu-04.github.io/#case-duskbell)** · [试玩完整游戏](https://bailu-04.github.io/duskbell-tavern/) · [版本记录](https://github.com/BAILU-04/duskbell-tavern/blob/main/RELEASE_NOTES.md) · [项目仓库](https://github.com/BAILU-04/duskbell-tavern)

</details>

## 更多作品 <sub>Explore</sub>

- [百妖牌馆 · 十三张](https://bailu-04.github.io/#case-baiyao)　怎样让玩家一眼看清三墩牌的搭配？
- [麦麦点餐挑战](https://bailu-04.github.io/#case-challenge)　先选单点或套餐，再揭晓整单价格。

<details>
<summary>运行与开发文档</summary>

- **CinePilot**　[本地运行](https://github.com/BAILU-04/CinePilot#本地运行) · [验证记录](https://github.com/BAILU-04/CinePilot/blob/main/docs/verification.md)
- **MioBot**　[开发记录](https://github.com/BAILU-04/MioBot/blob/main/docs/DEVELOPMENT.md) · [跨端连接](https://github.com/BAILU-04/MioBot/blob/main/docs/MOBILE.md)
- **AIPM Workbench**　[产品设计](https://github.com/BAILU-04/AIPM-Workbench/blob/main/docs/PRODUCT.md) · [版本验证](https://github.com/BAILU-04/AIPM-Workbench/blob/main/docs/EVIDENCE.md)
- **暮钟食堂**　[玩法介绍](https://github.com/BAILU-04/duskbell-tavern#readme) · [版本记录](https://github.com/BAILU-04/duskbell-tavern/blob/main/RELEASE_NOTES.md)

</details>
