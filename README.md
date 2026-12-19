# BadRotations（TCX 解锁器适配版）

BadRotations（简称 **BR**）是一款免费、开源的《魔兽世界》全版本战斗循环自动化框架。它能够实时感知周围的战斗环境（敌方目标、小队血量、技能冷却与角色资源）并自动执行职业输出/治疗/防御循环；角色移动与走位完全由玩家自主掌控，BR 默认不会擅自移动或转向你的角色。

本仓库已针对 **TCX 解锁器（同时支持 `TCX-Omni` 与 `TCX-Retail` 两个版本）** 完成深度原生适配，由于两个版本的底层 Lua API 规范一致，直接通过 TCX 的 `.toc` 多文件目录加载机制即可开箱即用。

## 支持的游戏版本与 TCX 适配特性

BR 采用分层客户端架构（`Expansions/`），全面支持 **正式服（Retail 12.x Midnight）、熊猫人之谜怀旧服（MOP）、燃烧的远征（TBC）、经典旧世（Classic Era）以及时光服（Forever）**。

**TCX 解锁器（TCX-Omni / TCX-Retail）专属适配特性：**
- **原生 `.toc` 多文件自动引导**：无需额外外部加载器（Loader），放入 `scripts/BadRotations` 目录即可由 `TCX-Omni` 或 `TCX-Retail` 自动识别并按序加载。
- **UI 材质与字体自动部署**：首次启动自动检测并将 `3rd Party Files/Media` 中的 35 个图标与字体同步至客户端 `Interface/AddOns/Media` 目录。
- **12.x Midnight 秘密值与抗 Taint 保护**：全面兼容暴雪 12.x 的 Secret Value 内存解密（`Omni.Unwrap`）、抗第三方插件（如 BugSack）Taint 特权通道（`Omni.Unlock`）以及底层战斗日志内存直读（`Omni.GetCurrentEventInfo`）。
- **中英文多语言客户端无缝兼容**：自动将中文等非英语客户端的本地化专精名称映射为标准专精键名，确保全职业技能表、天赋与配置文件正常加载。
- **零污染多态单位交互与交通工具坐标还原**：基于 `Omni.ObjectToken` 实现无姓名板目标的多线施法且自动恢复玩家真实 `mouseover`；在飞艇、轮船、电梯等动态载具上自动还原真实 3D 世界坐标与朝向。

## 安装与更新（TCX-Omni / TCX-Retail）

1. **下载项目**：点击页面右上角绿色的 **Code → Download ZIP** 下载并解压（或使用 `git clone https://github.com/tcxcore/BadRotations.git` 克隆）。
2. **放置目录**：将文件夹重命名为严格匹配的 **`BadRotations`**（注意大小写，若从 ZIP 解压请去掉 `-master` / `-tcx` 等后缀），放入 `TCX-Omni` 或 `TCX-Retail` 运行目录下的 `scripts` 文件夹中：
   ```text
   <TCX-Omni 或 TCX-Retail 目录>/
   └── scripts/
       └── BadRotations/
           ├── BadRotations.toc
           ├── BadRotations.lua
           └── Unlockers/tcx.lua
   ```
3. **启动与加载材质**：使用 `TCX-Omni` 或 `TCX-Retail` 解锁并进入游戏。
   - **首次安装提示**：首次进入游戏时，适配器会自动将 UI 图标与字体复制到魔兽客户端的 `Interface/AddOns/Media` 目录并在聊天框提示，此时在游戏内输入一次 `/reload` 重载界面即可正常显示全部图标与字体（也可在启动游戏前手动将 `BadRotations/3rd Party Files/Media` 复制到 `World of Warcraft/<游戏版本>/Interface/AddOns/Media`）。
4. 进入游戏后，小地图边缘会出现 BadRotations 图标按钮，聊天框提示 `TCX 解锁器已加载`。

**如何更新且保留个人配置：**
使用 `git pull` 拉取更新，或将新版压缩包直接解压覆盖到现有的 `BadRotations` 文件夹上。**切勿直接删除整个 `BadRotations` 文件夹重新安装**，因为你的角色配置（`Settings/`）与运行日志（`Logs/`）均保存在该目录内部。

## 游戏内使用指南

- **小地图按钮**：
  - **左键点击**：打开主配置窗口（*Bot Options*）；
  - **右键点击**：打开专精循环配置窗口（切换循环脚本、*Base Options*、*Rotation Options*）；
  - **Shift + 左键**：显示或隐藏快捷开关栏（Toggle Bar）；
  - **Alt + Shift + 左键拖动**：移动小地图按钮位置。
- **快捷开关栏（Toggle Bar）**：用于在战斗中快速切换核心开关（总开关 Power、AOE/单体模式、爆发技能 Cooldown、减伤技能 Defensive、自动打断 Interrupt 等），鼠标悬停在按钮上即可查看各档位说明。
- **配置存储**：所有设置按游戏版本独立保存在 `BadRotations/Settings/<版本>/` 下，不同版本互不干扰。
- **常用聊天命令**：输入 `/br` 可快速开启/关闭主开关，输入 `/br help` 可查看全部命令。常用诊断命令如下：

  | 命令 | 功能说明 |
  |------|----------|
  | `/br why <技能名>` | 查询 BR 上一次拒绝施放该技能的具体原因 |
  | `/br target` | 查看周围敌方单位的评分详情以及 BR 当前的目标选择依据 |
  | `/br range` | 对比验证当前目标的距离、碰撞体积（BoundingRadius）与近战范围（CombatReach） |
  | `/br log` | 在可复制的独立窗口中查看最近的聊天调试记录 |
  | `/br pause toggle` | 临时暂停或恢复战斗循环 |

## 常见问题排查

- **进入游戏后完全没有加载**：检查文件夹名称是否为精确的 `BadRotations`（不能是 `BadRotations-master`），且位于 `TCX-Omni` 或 `TCX-Retail` 的 `scripts/BadRotations/` 路径下。
- **配置窗口没有图标或字体显示异常**：首次自动同步 `Media` 后执行一次 `/reload`（若魔兽客户端在游戏运行时锁定了新目录扫描，重启一次游戏客户端即可彻底生效）。
- **聊天框提示 `"no rotations found in ..."` 或 `"no rotation for spec ..."`**：说明当前仓库尚未内置你当前职业专精在该游戏版本下的循环脚本，可参考下方 [内置循环列表](#profiles) 查看目前已提供的职业专精。
- **某个技能始终不释放**：在聊天框输入 `/br why <技能名>` 查看拦截原因。
- **出现 Lua 报错**：详细错误堆栈与会话环境会记录在 `BadRotations/Logs/Session.log` 与 `BadRotations/Logs/Errors.log` 中。

## 问题反馈与日志隐私

如需反馈问题，请在 [Issues](https://github.com/tcxcore/BadRotations/issues) 提交说明，并附上 `BadRotations/Logs/` 目录下的 `Session.log` 和 `Errors.log`。

BR 在本地运行期间会将调试日志写入纯文本文件，**绝不会向任何外部服务器上传数据**。日志文件中会自动隐藏和脱敏其他玩家的角色名与服务器信息；你也可以在 *Bot Options → Debug Options → Write Log Files* 中随时关闭日志文件写入。各日志文件的具体用途详见 [Logs/README.md](Logs/README.md)。

## 编写自定义循环（Profile）

每个专精循环都是位于 `Rotations/<Class>/<Spec>/` 下的独立 Lua 文件，放入对应目录即可被 BR 自动扫描加载：

- 阅读 **[Writing a profile](Rotations/Writing%20a%20profile.md)** 获取从零开始的循环编写教程；
- 以 [`Rotations/sample rotation.lua`](Rotations/sample%20rotation.lua) 作为起步模板；
- 完整的 Profile API 文档请参阅 **<https://cuteone.github.io/BadRotations/>**（由 `System/API/` 源码注释自动生成）；
- `Types/` 目录为 VS Code（安装 sumneko Lua 语言服务插件）提供了全套 Profile API 代码自动补全与悬停提示；
- 框架分层架构与开发规范详见 [AGENTS.md](AGENTS.md)，解锁器适配规范详见 [Unlockers/README.md](Unlockers/README.md)。

欢迎提交 Pull Request 贡献新的职业循环与改进！

## Profiles

以下列表根据各循环文件中的 `registerRotation` 注册信息自动生成（`Starter / Initial` 为 10 级选择专精前的新手通用循环）：

<!-- rotations -->

### Retail

<table>
<tr><th>Class</th><th>Spec</th><th>Rotation</th><th>Author</th><th>Last updated</th></tr>
<tr><th rowspan="2">Death Knight</th><td>Blood</td><td>CuteOne</td><td>CuteOne</td><td>2026-11-25</td></tr>
<tr><td>Starter</td><td>Initial</td><td>CuteOne</td><td>2026-11-25</td></tr>
<tr><th rowspan="3">Demon Hunter</th><td>Havoc</td><td>CuteOne</td><td>CuteOne</td><td>2026-11-25</td></tr>
<tr><td>Vengeance</td><td>CuteOne</td><td>CuteOne</td><td>2026-11-25</td></tr>
<tr><td>Starter</td><td>Initial</td><td>CuteOne</td><td>2026-11-25</td></tr>
<tr><th rowspan="2">Druid</th><td>Feral</td><td>CuteOne</td><td>CuteOne</td><td>2026-11-17</td></tr>
<tr><td>Starter</td><td>Initial Druid</td><td>CuteOne</td><td>2026-11-25</td></tr>
<tr><th rowspan="2">Evoker</th><td>Devastation</td><td>CuteOne</td><td>CuteOne</td><td>2026-11-01</td></tr>
<tr><td>Starter</td><td>Initial</td><td>CuteOne</td><td>2026-11-01</td></tr>
<tr><th rowspan="2">Hunter</th><td>Marksmanship</td><td>CuteOne</td><td>CuteOne</td><td>2026-10-29</td></tr>
<tr><td>Starter</td><td>Initial</td><td>CuteOne</td><td>2026-11-25</td></tr>
<tr><th rowspan="2">Paladin</th><td>Retribution</td><td>CuteOne</td><td>CuteOne</td><td>2026-11-25</td></tr>
<tr><td>Starter</td><td>Initial</td><td>CuteOne</td><td>2026-11-01</td></tr>
<tr><th>Priest</th><td>Starter</td><td>Initial</td><td>CuteOne</td><td>2026-11-25</td></tr>
<tr><th>Rogue</th><td>Starter</td><td>Initial</td><td>CuteOne</td><td>2026-10-29</td></tr>
<tr><th>Warlock</th><td>Starter</td><td>Initial</td><td>CuteOne</td><td>2026-11-25</td></tr>
<tr><th>Warrior</th><td>Fury</td><td>CuteOne</td><td>CuteOne</td><td>2026-10-29</td></tr>
</table>

### Mists of Pandaria Classic

<table>
<tr><th>Class</th><th>Spec</th><th>Rotation</th><th>Author</th><th>Last updated</th></tr>
<tr><th>Death Knight</th><td>Frost</td><td>CuteOne</td><td>CuteOne</td><td>2026-10-29</td></tr>
<tr><th rowspan="2">Druid</th><td>Feral</td><td>CuteOne</td><td>CuteOne</td><td>2026-11-17</td></tr>
<tr><td>Starter</td><td>Initial Druid</td><td>CuteOne</td><td>2026-11-25</td></tr>
<tr><th>Mage</th><td>Starter</td><td>Initial</td><td>CuteOne</td><td>2026-10-29</td></tr>
<tr><th rowspan="2">Monk</th><td>Windwalker</td><td>CuteOne</td><td>CuteOne</td><td>2026-11-25</td></tr>
<tr><td>Starter</td><td>Initial</td><td>CuteOne</td><td>2026-11-25</td></tr>
<tr><th rowspan="2">Paladin</th><td>Retribution</td><td>CuteOne</td><td>CuteOne</td><td>2026-11-01</td></tr>
<tr><td>Starter</td><td>Initial</td><td>CuteOne</td><td>2026-10-29</td></tr>
<tr><th>Rogue</th><td>Subtlety</td><td>CuteOne</td><td>CuteOne</td><td>2026-11-25</td></tr>
<tr><th rowspan="2">Shaman</th><td>Enhancement</td><td>CuteOne</td><td>CuteOne</td><td>2026-11-25</td></tr>
<tr><td>Starter</td><td>Initial</td><td>CuteOne</td><td>2026-11-01</td></tr>
<tr><th rowspan="2">Warrior</th><td>Arms</td><td>CuteOne</td><td>CuteOne</td><td>2026-10-29</td></tr>
<tr><td>Starter</td><td>Initial</td><td>CuteOne</td><td>2026-11-25</td></tr>
</table>

### Burning Crusade Classic

<table>
<tr><th>Class</th><th>Rotation</th><th>Author</th><th>Last updated</th></tr>
<tr><th rowspan="2">Druid</th><td>CuteOne</td><td>CuteOne</td><td>2026-11-25</td></tr>
<tr><td>Claude</td><td>Claude</td><td>2026-11-25</td></tr>
<tr><th>Hunter</th><td>CuteOne</td><td>CuteOne</td><td>2026-11-25</td></tr>
<tr><th rowspan="2">Shaman</th><td>CuteOne</td><td>CuteOne</td><td>2026-11-25</td></tr>
<tr><td>Earthcaller</td><td>Earthcaller</td><td>2026-11-25</td></tr>
</table>

### Classic Era

<table>
<tr><th>Class</th><th>Rotation</th><th>Author</th><th>Last updated</th></tr>
<tr><th>Druid</th><td>CuteOne</td><td>CuteOne</td><td>2026-11-25</td></tr>
<tr><th>Hunter</th><td>CuteOne</td><td>CuteOne</td><td>2026-11-25</td></tr>
</table>

### World of Warcraft Forever

<table>
<tr><th>Class</th><th>Rotation</th><th>Author</th><th>Last updated</th></tr>
<tr><th>Druid</th><td>CuteOne</td><td>CuteOne</td><td>2026-12-06</td></tr>
<tr><th rowspan="2">Warrior</th><td>Claude</td><td>Claude</td><td>2026-12-18</td></tr>
<tr><td>Crono Protection Forever</td><td>Crono</td><td>2026-11-18</td></tr>
</table>

<!-- /rotations -->

## 开源许可与致谢

本项目基于 [CuteOne/BadRotations](https://github.com/CuteOne/BadRotations) 进行 TCX 解锁器（`TCX-Omni` / `TCX-Retail`）适配维护，感谢 CuteOne 及所有上游历史贡献者的付出。本项目遵循 [GNU General Public License v3.0](LICENSE) 开源协议发布；如基于本项目进行二次开发，请保留对 BadRotations 原仓库及本仓库的署名与链接。
