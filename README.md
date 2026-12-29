# 我的小游戏合集 🎮

这是 Kai 一边玩、一边学习编程做的小游戏合集。

- 🐍 [贪吃蛇](https://hdudgoa-dotcom.github.io/my-first-game/)（`index.html`）
- ✈️ [飞机大战](https://hdudgoa-dotcom.github.io/my-first-game/plane/)（`plane/index.html`）
- 🌴 [洛圣都小城 · 开放世界](https://hdudgoa-dotcom.github.io/my-first-game/city/)（`city/index.html`）——3D 城市自由探索：走路、上车驾驶、车流、路人、小地图、通缉星。手机用摇杆+按钮，电脑用 WASD + E 上车。
- 🥷 [忍者格斗场](https://hdudgoa-dotcom.github.io/my-first-game/ninja/)（`ninja/index.html`）——横版忍者对决：连击、影分身、替身术、查克拉、奥义螺旋丸。
- 🌸 [花海飞行](https://hdudgoa-dotcom.github.io/my-first-game/fly/)（`fly/index.html`）——骑扫帚在海岛上自由飞行，没有终点：粉紫色花海、小镇、瀑布、灯塔，藏着 12 颗星星宝藏。手机用左摇杆+升降/加速按钮，电脑用 A/D 转向、W/S 升降、Shift 加速。

- 📼 [94号街区](https://hdudgoa-dotcom.github.io/my-first-game/level94/)（`level94/index.html`）——横屏第一人称恐怖探索：黄昏空镇、VHS 录像滤镜，进屋搜集 5 盘录像带去巴士站逃离；笑魇怕手电筒光，塑料模特没人看着时才会动。手机左摇杆+右半屏滑动转视角，电脑 WASD+鼠标、E 互动、F 手电。

## 贪吃蛇 🐍

## 怎么玩

打开 `index.html`，点「开始游戏」。

- 手机：点屏幕上的方向按钮，或者在游戏画面上滑动
- 电脑：用键盘的方向键控制
- 吃掉红苹果得 10 分，蛇会变长，也会慢慢加速
- 撞到墙或咬到自己，游戏结束

## 这个游戏是怎么做的

整个游戏只有 `index.html` 一个文件，里面有三部分：

| 部分 | 负责什么 | 打个比方 |
| --- | --- | --- |
| HTML | 游戏里有什么：标题、分数、画布、按钮 | 房子的骨架 |
| CSS | 游戏长什么样：颜色、大小、排版 | 房子的装修 |
| JavaScript | 游戏规则：蛇怎么动、吃苹果、撞墙判定 | 房子的水电和开关 |

代码里有很多中文注释，打开 `index.html` 就能一段一段看懂。

## 以后可以加的功能

- [ ] 换蛇和苹果的皮肤
- [ ] 加音效
- [ ] 加暂停按钮
- [ ] 排行榜
