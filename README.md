# 2026-12-24 · Daily interesting finds

每天一个小仓库，收集当天值得看的几样东西。今天是平安夜，主题是：**HLTV 年度 Top 20 第 20 名出炉、今晚函馆海上圣诞树放加强版烟花、一首在信封背面写出歌词的慢爵士、剪视频不重新编码的 LosslessCut，和每周到底练多少组。**

## 今天的内容

### 1. CS2：HLTV Top 20 第 20 名是 dem0n，今晚零点出第 19 名
北京时间今天凌晨，HLTV 公布了 2026 年度 Top 20 的第一个名字：FUT 的 19 岁乌克兰步枪手 Dmytro "dem0n" Myroshnychenko，第一次进榜就排第 20。全年 Rating 3.0 为 1.09，拿了两个 EVP——春季随队拿下 PGL Bucharest 冠军（决赛对 Astralis 的 Dust2 打出 2.64），电竞世界杯又随队进决赛输给 Spirit。他的季后赛平均 rating 有 1.13，HLTV 说第 20 名的竞争非常接近，是世界杯那个 EVP 帮他压线胜出。今晚 24:00（12 月 25 日 0 点，北京时间）公布第 19 名，之后每天零点一个，前三名 1 月 9 日在贝尔格莱德的 HLTV Awards 现场揭晓。
- 怎么看：打开 HLTV 的 dem0n 专页，里面有他全年每个赛事的数据表和入选理由；想追后续就收藏介绍页的日历，每天零点刷新。
- 来源：https://www.hltv.org/news/46300/top-20-players-of-2026-dem0n-20
- 日历页：https://www.hltv.org/news/46291/top-20-players-of-2026-introduction

### 2. 函馆圣诞幻想曲：今晚海上圣诞树 + 加强版烟花，明天就结束了
北海道函馆的「圣诞幻想曲」12 月 1 日到 25 日每晚举行：一棵北海道产的椴松圣诞树直接立在金森红砖仓库前的海面上，灯光倒映在港湾水里。点灯时间是日本时间 16:30–17:45 和 18:00–22:00，18:00 重新点亮时放烟花（北京时间 17:00），每晚 18:30、19:30、20:30 还有 15 分钟的「Premium Red Tree」整树变红。今晚（24 日）和明天是加强版烟花场次，观看免费、不用预约。提醒一句：12 月 18 日北海道东部海域地震后，主办方定了取消规则——当天中午或点灯前发布海啸注意报就取消当晚活动，函馆市也提醒警戒到 25 日 22:00，所以真在现场的话出发前先看主办方公告。
- 怎么看：先看下面的指南，里面有今年的时间表、红树时刻和取消规则；不在日本就当云看图，海上倒影那张最出片。
- 指南：https://tripguidespot.com/en/hakodate-christmas-fantasy/
- 另一份：https://traveltojp.com/guides/hakodate-christmas-fantasy-guide/

### 3. Vince Guaraldi《Christmas Time Is Here》：歌词写在信封背面，只用了十分钟
1965 年动画特别篇《A Charlie Brown Christmas》的配乐，是爵士钢琴三重奏撑起来的——在那个年代，给儿童动画配这么「成人」的慢爵士本身就很冒险。其中最慢、最忧郁的一首《Christmas Time Is Here》原本是纯器乐，制作人 Lee Mendelson 觉得旋律太美该有词，找不到作词人就自己在厨房餐桌的信封背面写了十分钟，找了教堂儿童合唱团来唱。这张原声后来卖了五百多万张，2012 年被美国国会图书馆选入国家录音登记册。平安夜听它，比任何热闹的圣诞歌都更像「夜晚」本身。
- 怎么听：在常用音乐 App 搜「Vince Guaraldi A Charlie Brown Christmas」，先听器乐版《Christmas Time Is Here》，再听儿童合唱版，最后接《Skating》和《Linus and Lucy》——一张专辑从安静到轻快，顺序别打乱。
- 背景：https://lib.cua.edu/wordpress/newsevents/9933/
- 回顾：https://www.thecurrent.org/feature/2022/12/06/npr-the-jazzy-charlie-brown-christmas-soundtrack-swings-on-after-57-years

### 4. LosslessCut：剪视频不重新编码，几秒钟出片、画质零损失
mifi/lossless-cut 是开源的「无损剪辑瑞士军刀」（今天查约 4.7 万星）：它本质上是 FFmpeg 的图形界面，剪切、合并、换封装都是直接拷贝数据流，不重新编码，所以导出快得离谱、画质和原片一模一样。长视频里截一段精彩片段、去掉头尾、把几段拼起来、抽音轨、截全分辨率截图，都不用开大型剪辑软件。要注意它的原理限制：无损剪切只能从关键帧开始，所以切点可能比你选的位置早零点几秒到几秒；实验性的 Smart Cut 能切关键帧之间，但不是所有文件都管用。需要逐帧精确的活儿，还是交给正常剪辑软件。
- 怎么用：去仓库 Releases 下载对应系统的版本，只从 GitHub 官方发布页下；拖入视频、设好起止点、导出，先拿一个大文件试试速度。功能清单在官网文档页。
- 仓库：https://github.com/mifi/lossless-cut
- 功能说明：https://losslesscut.app/docs/features

### 5. 健身小知识：每块肌肉每周 10–20 个「有效组」，新手 6–10 组就够
Schoenfeld 等人 2017 年汇总 15 项研究的荟萃分析发现，每周组数和增肌之间是剂量-反应关系：每周 10 组以上明显好于 5 组以下，每多加一组都有小幅额外收益，但越往上收益越递减。落到实操上，多数训练者每块肌肉每周 10–20 个有效组（做到离力竭还剩 1–3 次的那种组，热身组不算）是甜点区，新手 6–10 组就能长得很好；超过 20 组对股四头、肱二头没测出额外好处。还有一个细节：总量相同的情况下，把组数拆到一周两次练，通常比一次堆完更容易保质保量。
- 怎么用：数一下自己这周每块肌肉实际做了几个有效组，低于 6 的先补到 6–10，超过 20 还没进步的先想想是不是恢复跟不上，而不是继续加量。
- 来源：https://www.issaonline.com/blogs/training-tips/the-science-of-muscle-hypertrophy
- 另一份：https://www.foggoapps.com/blog/sets-per-muscle-per-week

## 说明
本仓库只放链接和自己的点评，不放受版权保护的完整作品。选品理由见 [REPORT.md](REPORT.md)。
