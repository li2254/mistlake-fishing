# 雾湖垂钓 · Mistlake Fishing

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/li2254/mistlake-fishing/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/li2254/mistlake-fishing/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

从清晨到日落，在雾湖的小船上钓满一篓。**直接打开 `game/index.html`
即可离线游玩**（单文件、零网络请求、无外部素材，桌面浏览器键盘 + 鼠标）。

## 玩法

- 一天 180 秒，太阳从清晨走到黄昏，天色随之变化；日落结算评级 S/A/B/C/D。
- 按住空格/鼠标蓄力、松开抛竿：落点决定水域——浅滩 / 中层 / 深水，
  不同水深鱼群不同。A/D 移船，1/2/3 换饵（蚯蚓 / 谷物饵 / 小鱼饵），
  饵料与水深共同决定上钩的鱼种。
- 浮漂猛沉、头顶亮起「!」时立刻提竿（约 1 秒窗口）；提早了惊鱼，
  提晚了吐钩。
- 收线是张力博弈：按住收线拉近距离但张力上涨，鱼会周期性发力冲刺；
  张力进红区还不松手，鱼线会崩断；一直松手，鱼会拖线钻进深水脱钩。
  耗尽鱼的体力、把距离拉到船边即可钓获。
- 10 种鱼图鉴：鲫鱼、鳑鲏、泥鳅、鲤鱼、草鱼、黄颡鱼、鳜鱼、乌鳢、
  鲶鱼，以及只在深水现身的传说「月鳞龙鲤」。重量随机，越重分越高，
  图鉴记录每种的最大重量，历史最佳分本地保存。
- 暂停 P、静音 M、重开 R；音效全部 WebAudio 合成，美术全部 Canvas 手绘。

## 设计要点

- 抛竿力度 = 水深选择，换饵 = 鱼种倾向，两个决策在抛竿前完成；
  提竿拼反应，收线拼节奏，一局里三种手感轮换。
- 鱼的挣扎由体力 + 周期冲刺驱动，张力、距离、体力三条信息同屏可读。
- 种子随机（`?seed=` 可复现一局），`?state=title|bite|reel|caught|end`
  可直达各画面便于截图验收。

## 目录

- `game/index.html` — 游戏本体（单文件）
- `main.ts` — Node 入口：暂存 game/ 与 screenshots/ 到
  `MAKEFUN_OUTPUT_DIR`（未设时用 dist/）并写 dossier.json；输出确定性，
  不含时间戳与随机数
- `screenshots/` — 标题 / 咬钩 / 收线 / 钓获四张画面
- `vendor/makefun-game.ts` — 官方 kit 原样文件
- `LICENSE` — MIT

## English summary

Mistlake Fishing: one day on a misty lake, dawn to dusk in 180 seconds.
Charge and release to cast — landing distance picks shallow, mid or deep
water; three baits bias the species; strike when the bobber plunges, then
work the tension: hold to reel, ease off in the red or the line snaps.
Ten species to complete the album, including a legendary moonscale dragon
carp in the deep. One static HTML file, fully offline, keyboard + mouse,
all art and sound synthesized in code.
