# 宝可梦 银 (GBC 汉化 v1.5) — AI 辅助深度改版补丁与金手指

> 用 AI 辅助对《宝可梦 银》GBC 汉化 v1.5 版进行的底层汇编深度魔改（共 156 处改动、2405 字节）。  
> 开源保存这份纯增量差量补丁、金手指、拼图参考图与完整的符号级字节变动报告，既留作纪念与长期云端备份，也方便未来的自己或其他玩家/AI 随时复盘和二次开发。

⚠️ **版权声明**：本仓库**不包含任何原版游戏 ROM（`.gbc`）、原版汉化大补丁或游戏存档**，仅提供基于「宝可梦银 汉化 v1.5」之上的纯增量 `.ips` 补丁、金手指与技术分析文档。请自行准备合法备份的基准 ROM 使用。

---

## ✨ 改版核心特性（共 156 处底层汇编改动）

1. **闪光与极品属性系统**（`CheckShininess` / `GeneratePartyMonStats` / `SendMonIntoBox`）
   - 改写闪光判定逻辑（支持满个体 `0xFFFF` 必闪），生成/存取宝可梦时自动强化个体与属性。
2. **究极精灵球捕抓 & 电脑自动换箱**（`PokeBallEffect` / `Text_GotchaMonWasCaught`）
   - 解除“无法捕获训练家宝可梦”的限制（连训练家与强敌的宝可梦也能扔球捕获）；
   - 电脑箱子满时自动遍历寻找下一个有空位的箱子存入，彻底告别手动换箱烦恼。
3. **移动与菜单体验优化**（`DoPlayerMovement` / `StartMenu` / `BillsPC_PlaceChangeBoxString`）
   - 强化主角移动手感与菜单/电脑操作。
4. **战斗与经验节奏调整**（`BattleCommand_ApplyDamage` / `GiveExperiencePoints` / `BattleMenu_Pack` / `LoadEnemyMon`）
   - 调整伤害、经验结算与战斗背包逻辑。
5. **四天王 & 冠军阵容定制**（`WillGroup` / `BrunoGroup` / `KarenGroup` / `KogaGroup` / `ChampionGroup` + 石英高原宝可梦中心与殿堂事件）
   - 定制修改四天王与冠军渡的阵容配置。
6. **阿露福遗迹未知图腾拼图辅助**（`_UnownPuzzle` / `PlaceUnownPuzzlePieceGFX` / `FillUnoccupiedPuzzleSpace`）
   - 为未知图腾拼图块加入编号显示，配套参考图见 `assets/`：
     - ![四个拼图编号预览](assets/拼图编号预览_四个拼图.png)
     - ![按编号拼好预览](assets/拼图编号预览_按编号拼好.png)
7. **配套 mGBA 金手指**（`mgba/cheats/宝可梦银_汉化v1.5.cheats`）
   - 钱 999999、神奇糖果 x99、大师球 x99、敌人 HP=1 秒杀、永久防虫喷雾（默认开启）、城都/关都全 16 徽章。

---

## 🚀 使用教程（Windows & macOS 全平台通用）

### 一、准备基准 ROM 并打上增量补丁
- **基准 ROM 要求**：《宝可梦 银》汉化 v1.5 版（MD5：`1e4933a08e73649a24b525791b71bd9a`）
- **打补丁步骤**：
  1. 打开任意 IPS 补丁工具（如网页版 RomPatcher.js、Windows 版 Lunar IPS / Flips）；
  2. 原始文件选择你的「宝可梦银 汉化 v1.5」`.gbc` 文件；
  3. 补丁文件选择本仓库的 `patches/pokesilver_v15_ai_mod.ips`；
  4. 生成的新 ROM（校验 MD5：`e85651af12cbc24d0f09d16db88e1df3`）即可在 **Windows / macOS / Linux / 手机 / 开源掌机** 的任意 GBC 模拟器（推荐 mGBA）中直接运行。

### 二、在 mGBA 中加载金手指
- 将 `mgba/cheats/宝可梦银_汉化v1.5.cheats` 复制到 ROM 同目录并改成与 ROM 同名；
- 打开 mGBA 菜单 **Tools → Cheats** 按需勾选即可。

---

## 🧠 给未来开发者与 AI 的复盘报告
本仓库附带了基于 `pokesilver.sym` 符号表自动生成的完整 156 处底层字节改动索引表：
- [docs/MOD_DIFF_REPORT.md](docs/MOD_DIFF_REPORT.md)

将本仓库与该报告交给任何 AI 助手，即可快速定位每一处汇编钩子并继续进行二次修改。
