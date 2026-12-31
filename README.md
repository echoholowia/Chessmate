# Chessmate · 雾港

**Holowia（[echoholowia@gmail.com](mailto:echoholowia@gmail.com)）**

[打开 Chessmate](https://echoholowia.github.io/Chessmate/) · 5.3.1（219）· 第六辑

在旧站找人下一盘棋，或带一份自己的棋谱来复盘。

- **故事与养成**　走进维尔港，认识镇民、找工作、约棋，在手记里留个书签。
- **赛事**　翻阅选手图鉴，观看马拉松和锦标赛。
- **分析**　在棋盘上试走，或导入 PGN，逐步查看局势、推荐着法和战术。主界面也可以直接打开百科。

## 开始试玩

推荐使用电脑上的新版 Chrome、Edge、Safari 或 Firefox。无需安装或填写内测码。首次打开会分段加载约 18.6 MB 的程序，插画、选手棋谱和小说会按需下载。下载中断时可点「继续下载」。

存档保存在当前浏览器。换设备、换网址或清除站点数据后，原存档不会自动出现。这个版本不使用桌面版的外接引擎和本机自训练功能。主动查询七子残局库时，浏览器会向 Lichess 发送当前棋盘的 FEN。

## 反馈

请附上浏览器、操作系统、发生问题的模式和复现步骤。棋局问题可以附上回合数、FEN 或一小段 PGN。请先遮掉个人信息，涉及故事剧透的内容请单独标明。

## 组件与署名

- [Stockfish.js v19.0.2 对应源码](https://github.com/nmrugg/stockfish.js/tree/v19.0.2) · [Stockfish](https://github.com/official-stockfish/Stockfish) · [GPLv3 许可全文](third-party/Stockfish-COPYING.txt)。本版使用原 WebAssembly 模块，[适配后的 Worker](third-party/stockfish-worker.js) 从浏览器传入的字节加载模块。
- [chess.js](https://github.com/jhlywa/chess.js) · Jeff Hlywa。[BSD 许可及原始声明](third-party/chess-js-license.txt)随网页保留。
- 开局学习数据改编自 Stefan Zipproth 的 [Cerebellum Light 3Merge (200916)](https://www.zipproth.de/BrainFish/)，用于个人开局谱、局面模板和后续着法。改编数据依照 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 共享。

本仓库发布网页试玩版。第三方代码和数据适用各自的许可。关于原创剧本、角色和美术素材的使用，请联系作者。
