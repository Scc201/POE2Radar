# POE2Radar

一个面向《Path of Exile 2》的外部、以只读为主的**地图/雷达覆盖层**。

程序附加到 PoE2 客户端，直接从目标进程内存读取游戏状态（不注入、不挂钩），在游戏地图上绘制地形和实体覆盖层，并提供可选的自动喝药功能。

> ⚠️ **使用风险由你自行承担。** 本程序会读取其他进程的内存，并且可以向游戏发送按键。自动化输入可能违反《Path of Exile》的服务条款，也可能导致账号风险。本项目仅供个人使用和学习研究，使用责任由你自行承担。

## 功能

- **地图覆盖层**：打开游戏内地图时，绘制可行走地形遮罩和实体点，并以玩家为中心投影到游戏地图上。
- **实体雷达**：显示存活敌人（红色）、NPC、箱子、区域传送点、其他玩家以及带有小地图图标的**兴趣点（POI）**，并以环形标记突出显示。可选在怪物上方显示世界空间生命条。设置中的 **Distant entities** 可以读取休眠实体表，用于实验性显示远处的怪物、箱子和深渊标记；**Remember Abyss markers** 会在当前区域记住已观察到的深渊位置和完成状态。
- **地形地标**：从地形瓦片数据中读取 Boss 区域、区域出口等静态特征，进入区域后即可显示，并使用社区整理的友好名称。剧情数据覆盖 Act 5–6，包含从已安装游戏提取的精确瓦片锚点、批量地形读取和实时小地图图标匹配。可选的 **Room landmarks** 使用 AreaGraph 房间几何数据发现更多剧情目标；**Community landmarks** 支持按区域配置瓦片别名和实时实体目标，并可在进入区域时自动选择。**Partial navigation routes** 会在无法完全到达时引导到最近的可达网格。静态标记会吸附到附近可行走地形，已确认的房间目标优先于装饰性候选，目标实体被发现或完成后，目标标记会同步更新。
- **Atlas 覆盖层**：高亮地图及其内容，包括 Deadly Map Boss、Citadel、征服者城堡、可用 Recruitment Outpost 和玩家藏身处。路线从可进入的地图开始；城堡和前哨站匹配使用实时区域代码和状态。批量读取和有边界的画布扫描降低了 Atlas 平移时的内存读取开销。
- **货币交易**：按游戏中的 **I Want / I Have** 顺序显示库存和整批成交估算，也支持反向市场为空的情况。
- **战利品估价**：通过 poe.ninja 估算掉落物价格，并在掉落物或拾取标签上显示价值，包括识别未鉴定传奇物品的名称。传奇变体在可用时使用基础类型；供应量过少的价格会标记 `?`。可以按类别和价值下限筛选。可选的 **Gear inspection** 会显示鼠标悬停装备的物品等级、插槽数量和显式词缀数量。Item Value 页还提供商店/仓库高亮、本地传奇装备构筑适配提示以及按货币相对价值着色。繁体中文物品名称可以匹配英文市场条目。可选的 **Stash & Inventory Value** 会估算当前打开仓库页和背包中每堆物品的价值、总值以及高价值物品；部分扫描会在面板中明确标记。
- **联赛奖励估价**：按堆叠总值估算 Ritual、War Spoils 和 War Provisions 奖励，也通过 poe.ninja 支持 Forgemarks 和 Bloodmarks。Expedition monolith 和 Runeforge 估价使用恢复出的 1.0 符文布局。**Monolith Rewards** 开关控制此功能，并会保存设置；无法确认锚点时不会生成配方预测。
- **Expedition 规划器**：在放置炸药前启用 Expedition dashboard 页。规划器会根据检测到的炸药数量和放置几何，在符文标记、箱子、遗物、Logbook 洞穴/Boss 以及有价格的 monolith 之间搜索路线。可以选择需要避开的遗物危险；覆盖层会绘制编号建议和爆炸范围圆，供玩家手动放置。符合条件的遭遇中可以按 F5 计算路线，也可以在 Expedition 页修改快捷键。
- **Battlefield 顾问**：在设置中启用后，根据部队特征和敌方抗性提供实验性的征服者布置建议。覆盖层显示建议的前排/后排路线和攻城预留位置，部队仍需手动在游戏中放置。
- **Trial of the Sekhemas**：根据房间图、奖励、负面效果和已观察到的荣誉值提供实验性的楼层路线建议。设置中可以选择 Balanced、Preserve honour、Rewards 或 No-hit。已揭示房间类型会直接标注在试炼地图上，推荐路线会区分已揭示房间和未揭示房间的临时路线。雷达会标记水晶、拉杆、试炼门、传送门以及 134 个已确认的奖励箱；路线完整时，还会绘制通往附近水晶或拉杆的地形路线。楼层地图几何和房间数据已经在实机一层试炼中验证，后续楼层和资源计数仍需继续验证。
- **怪物威胁检测**：标记危险的稀有/魔法怪物词缀和光环。多个词缀用 `+` 表示全部满足，用逗号表示任意一个满足。Rules 页还提供可搜索英文名称的可视化 AND/OR 规则编辑器。
- **导航**：可以把任意地标、POI 或实体设为目的地，覆盖层会绘制平滑后的 A* 路线。打开游戏地图时路线显示在地图上，关闭地图时显示为地面路标。支持多选，每条路线使用独立颜色。自动导航模式会在进入新区域后重新寻找目标，例如 Expedition 遭遇。可选的 **Campaign Auto-Radar** 会按类别自动选择出口、Boss、传送点、检查点、任务奖励和联赛机制。可以在导航组件或 dashboard 中配置；F7 会暂停当前实例的自动选择，再次切换 Auto-Radar 可以恢复。
- **可自定义图标和显示规则**：每条规则都可以单独设置图标形状、颜色、大小和透明度，并在 dashboard 中实时编辑。将自定义 `*.svg` 放入 exe 旁边的 `icons/` 文件夹即可添加或覆盖图标；普通和魔法箱子也可以使用独立样式。
- **自动喝药**：普通启动默认开启。当 PoE2 位于前台且生命或魔力低于设定阈值时，程序会按下对应药剂键，并遵守每瓶药剂的冷却时间。按 **F8** 可以切换并保存状态；使用 `--no-input` 启动可以进入只读模式。
- **Web dashboard**（`http://localhost:7777`，或游戏内按 **F12**）：提供本地控制面板，包括可搜索的实体/地标列表（点击即可导航）以及雷达显示、图标样式、怪物生命条、Atlas 跟踪、战利品估价/联赛、怪物词缀规则和自动喝药设置。右上角提供持久化的 English/简体中文切换按钮。服务仅使用同源访问，设置和导航写操作限制为 loopback 请求。只读接口包括：`GET /state`、`/entities`、`/landmarks`、`/api/icons`。

## 下载（无需编译）

从 [Releases 页面](https://github.com/Sikaka/POE2Radar/releases) 下载最新的 **`POE2Radar-vX.Y.Z-win-x64.zip`**，解压后，在 PoE2 已运行的情况下以**管理员身份**启动 `POE2Radar.Overlay.exe`。发布包是自包含版本，不需要单独安装 .NET。

注意：

- Windows SmartScreen 可能会提示 exe 未签名（社区工具的正常情况），选择“更多信息 → 仍要运行”即可。
- 杀毒软件可能会因为程序读取游戏内存以及（可选）发送按键而报警，这是该工具功能本身带来的结果。

## 从源码编译

要求：**.NET 10 SDK**、Windows x64。

```text
dotnet build POE2Radar.slnx
# 在 PoE2 已运行且角色已进入区域时启动：
src\POE2Radar.Overlay\bin\Debug\net10.0-windows\POE2Radar.Overlay.exe
```

读取其他进程通常需要以**管理员身份**运行覆盖层。

退出方式：右键点击 **POE2Radar 系统托盘图标 → Exit**，或者按 **F9**（也可以关闭控制台窗口）。

快捷键：**F8** 切换自动喝药；**F9** 退出；**F12** 打开 Web dashboard；**F6** 导航到最近的地标/POI；**F7** 清除路线；打开 Atlas 后按 **F10** 检查鼠标所在瓦片并设置路线起点/终点。其他设置都在 dashboard 中完成，没有校准快捷键，以避免误触。

## 架构

项目包含三个工程：

- `src/POE2Radar.Core`：内存访问基础设施（`OpenProcess` + `ReadProcessMemory`）、PoE2 偏移表（`Game/Poe2Offsets.cs`）以及实时读取层（`Game/Poe2Live.cs`）。
- `src/POE2Radar.Overlay`：雷达 `.exe`，负责附加进程、通过 AOB 定位游戏根对象、运行 tick 循环、使用 Direct2D 绘制覆盖层、提供 API 以及处理自动喝药输入。
- `src/POE2Radar.Research`：开发阶段的偏移发现和验证工具，包括 AOB 扫描、生命值扫描、实体/瓦片/UI 探针和区域变化监视器，不会链接进覆盖层二进制文件。

## 偏移与游戏补丁

Steam build `27464856` 的验证记录见[补丁恢复说明](docs/poe2-1.0-recovery.md)，其中包含 Atlas、交易和悬停读取检查，以及最初的启动恢复流程。

PoE2 更新后内存偏移可能发生变化。已验证的偏移保存在 `Game/Poe2Offsets.cs` 中，并用 `✓` 标记。补丁导致读取失效时，请使用 `POE2Radar.Research` 中的探针重新发现偏移。项目没有实时 oracle，验证依赖数值扫描和人工检查。

## 致谢

内存布局研究和 AOB 方法大量参考了开源项目 **GameHelper2**；PoE2 结构体形状最初也以其 `GameOffsets` 为参考。项目没有重新分发 GameHelper2，只记录了在本仓库中独立重新验证过的偏移值。

1.0 剧情瓦片补充数据来自 [mooltik/poe2-helper](https://github.com/mooltik/poe2-helper)（MIT）。[外部工具评审](docs/external-tool-review-2026-12-20.md)记录了目录来源、发布版本验证、覆盖范围缺口和后续研究方向。

[本地剧情数据流水线](docs/campaign-data-pipeline.md)说明了如何从已安装的游戏中提取数据、生成精确地形锚点和 POI，以及如何在客户端补丁后重新生成数据。

社区贡献包括 davidgao93 的 [Expedition planner](https://github.com/Sikaka/POE2Radar/pull/27)、[Atlas 性能、shrine、Expedition 和仓库估价改进](https://github.com/Sikaka/POE2Radar/pull/30)、Sunkyoku 的 [radar target catalog](https://github.com/Sikaka/POE2Radar/pull/15)、[mod rule builder](https://github.com/Sikaka/POE2Radar/pull/16) 和 [item highlights](https://github.com/Sikaka/POE2Radar/pull/17)，以及 xmrea / shanhq96 的 [Abyss、估价和稀有装备改进](https://github.com/Sikaka/POE2Radar/pull/25)。

## 许可证

MIT，详见 [LICENSE](LICENSE)。
