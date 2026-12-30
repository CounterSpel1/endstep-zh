# Endstep 汉化

把 [endstep.cc](https://endstep.cc)（浏览器端万智牌对战平台）的界面换成简体中文的油猴脚本。

当前版本：**1.2**（`endstep-zh.user.js`）

界面文案、赛制名、阶段栏、对局日志与提示、个人主页，以及**卡牌的名称、类型、规则文本、风味文字**都会显示为中文。

## 效果

| 位置 | 原文 | 汉化后 |
| --- | --- | --- |
| 阶段栏 | `Upkeep` / `End Step` | 维持 / 结束 |
| 开局提示 | `You have won the coin toss, player. Would you like to play or draw?` | 你掷硬币赢了，player。你想先手还是后手？ |
| 悬停说明 | `Auto-pass priority to the end step of the turn right before yours. (B, Esc to cancel)` | 自动让过优先权，直到你回合之前的那个结束阶段（你重置前的最后一个窗口）。（B，Esc 取消） |
| 卡面 | `Llanowar Elves / Creature — Elf Druid / {T}: Add {G}.` | 罗堰妖精 / 生物～妖精／德鲁伊 / {T}：加{G}。 |
| 赛制 | `Modern` / `Pauper` / `Commander` / `Duel Commander` | 摩登 / 纯铁 / 官禁 / 法禁 |
| 对局日志 | `player cast Show and Tell → Each player may put an artifact, creature, enchantment, or land card from their hand onto the battlefield.` | `player 施放 谆谆教诲 → 每位牌手均可以将一张神器、生物、结界或地牌从其手上放进战场。` |
| 中文卡图（可选） | 英文原版卡图 | 在设置面板开启「中文卡图（mtgch）」后，站内卡图替换为大学院废墟的中文卡图；没有中文版或下载失败时保持英文原图 |

法术力符号（`{T}`、`{G}`）在卡面上仍显示为原图形，不会变成字母。

**中文卡图替换**：在设置面板开启「中文卡图（mtgch）」（默认关闭）即可把站内卡图换成中文卡图；因站点 CSP 限制，脚本通过自身请求取回图片并转为本地 data URL 显示，卡图缓存在浏览器本地（`localStorage`，键前缀 `eszh:art1:`），开关状态保存在 Tampermonkey 存储中，可随时用「重新应用汉化」刷新或「清空卡牌 / 卡图缓存」重置。关闭「界面汉化」后刷新页面即恢复英文原版界面；面板按 Esc、点右上角 × 或点空白处可关闭，页面不会显示任何常驻按钮。

### 效果演示

![开桌与赛制名称](docs/demo-3.jpg)

![对局界面、阶段栏与日志](docs/demo-1.jpg)

![卡面名称与规则文本](docs/demo-2.jpg)

![中文卡图与中文规则文本](docs/demo-5.jpg)

![设置面板：界面汉化与中文卡图开关](docs/demo-4.png)

## 安装

**👉 [点这里一键安装](https://raw.githubusercontent.com/CounterSpel1/endstep-zh/main/endstep-zh.user.js)**

详细步骤、镜像地址、更新与卸载说明见 [INSTALL.md](INSTALL.md)。

装好后可以在 Tampermonkey 面板查看版本号；当前发布版本为 `1.2`。

## 常见问题

**卡面还是英文？**

首次查看某张牌需要联网查询，约 0.2 秒，之后会缓存。若始终不生效：

- 确认 Tampermonkey 里脚本版本号是最新版
- 在网址后面加 `#eszh-debug` 打开自检浮层，会显示「卡面容器 / 类型行命中 / 查询成功」的计数

**日志里有英文？**

日志由整行模板 + 卡牌规则文本对齐处理；部分引擎自动生成的消息（如 `Copy game log` 导出的纯文本）不经过页面 DOM，脚本无法改写。浏览器本地缓存的句对与卡面数据可用 `#eszh-debug` 观察命中情况。

**会不会影响搜索或复制牌表？**

不会。牌表里的卡名、聊天内容、输入框都保持英文原样——搜索和导出依赖英文名。

**数据存在哪？**

查过的卡面缓存在浏览器本地（`localStorage`，键前缀 `eszh:card7:`）。清除站点数据后会重新下载。

## 工作原理

- **界面文案**：内置约 4300 条词表 + 380 条句式规则（处理带玩家名、数字、阶段名的句子），只就地改写页面文本节点，不增删元素、不改站点代码、不拦截输入与聊天。
- **对局日志**：事件行、阶段标题、客户端 notice、施放/触发聚合行及箭头后的异能正文，先经整行模板匹配，失败时按候选卡对齐中文规则文本；带原文守卫与请求限流，避免 React 复用节点或动态新增行导致漏译、重复请求。
- **卡面文字**：卡牌数据不属于界面文案，改为按需查询中文卡库（[mtgch.com](https://mtgch.com) 优先，[Scryfall](https://scryfall.com) 中文印刷版兜底），按卡面高优先级串行队列加载。

## 数据来源与致谢

- 中文卡牌数据来自 **[大学院废墟 mtgch.com](https://mtgch.com)** 与 **[Scryfall](https://scryfall.com)**
- 万智牌相关名称与牌面文字版权归 Wizards of the Coast 所有
- 本项目仅替换界面显示，不提供、不托管任何卡牌数据

## 许可

脚本本身以 [MIT](LICENSE) 许可发布。第三方数据（卡牌中文文本）不在此许可范围内。

## 免责

非官方项目，与 Endstep、Wizards of the Coast 均无关联。使用第三方脚本存在风险，请自行判断；因使用造成的账号或数据问题由使用者承担。
