目前仅支持 Windows. 主要测试过原版, 尚未测试 DE 战锤.

**请给竞技场单独取名.** 重新创建时会替换同名测试存档和测试地图. 创建前请先退出该测试存档, 否则可能卡住. 打开其他存档不受影响.

## 安装

### 使用 Windows 可执行文件

将同一版本的 `Dom6Arena.exe` 和 `Dom6ArenaBuild.exe` 放在同一目录, 例如 `Dominions6.exe` 所在的目录, 然后双击 `Dom6Arena.exe`. 前者显示配置界面, 后者在控制台创建测试存档并处理交互提示.

首次运行时, 程序会在可执行文件旁生成缺失的 `arena_config.json`, 并将缺失的内置地图和模组放入游戏用户目录. 如果找不到游戏, 请将 `game_dir` 设为游戏安装目录或 `Dominions6.exe` 的完整路径.

如果下载的 [dist 目录](dom6arena_standalone/dist/) 只有一个可执行文件, 可以直接运行源码, 或按下面的方法自行生成两个文件.

### 运行源码

安装带有 Tkinter 的 Python. 将 `dom6arena_standalone` 放在游戏安装目录下, 或自行设置 `game_dir`. 将 `resources/maps` 和 `resources/mods` 中的内容分别复制到 `%APPDATA%\Dominions6\maps` 和 `%APPDATA%\Dominions6\mods`, 保留子目录. 请保留项目中的 `resources/pretender_placeholder.2h`.

在 `dom6arena_standalone` 目录下打开 PowerShell, 启动图形界面:

```powershell
python -m dom6arena.arena_gui
```

已有配置文件时, 也可以直接在控制台创建测试存档:

```powershell
python -m dom6arena.arena_build "arena_config.json"
```

### 自行打包 (可选)

在同一目录下运行:

```powershell
python -m pip install pyinstaller
python build_exe.py
```

两个可执行文件都会生成在 `dist` 目录下. 如果项目放在游戏安装目录中, 可以使用 `python build_exe.py --deploy` 将两个文件复制到游戏目录. 重新打包和部署都会保留目标目录中已有的配置文件. 如需使用新模板, 请先另存自己的配置.

## 从战报创建测试存档

1. 在左栏选择源存档, 确认要读取的 `.trn` 文件, 填写省份编号, 选择战报、攻守方和战前或战后的布置.
2. 右栏留空存档名即可使用同一个存档, 也可以选择另一个存档. 要复盘同一场战斗, 在两栏选择同一份战报, 分别选攻方和守方. 只要观察者的回合文件中有相应战报, 就不要求交战双方各自提供回合文件.
3. 检查测试地图、两方的出生省份和部队放置位置. 点击“启动”后, 留意控制台提示. 如果只想保存设置, 点击“只保存配置”.

战报复制用于重建测试条件. 重新结算时, 战斗结果可能不同.

## 参数说明

配置保存在 [arena_config.json](dom6arena_standalone/arena_config.json). 各字段旁有对应的说明.

- `arena.save` 是左栏源存档名. 如指定 `arena.path`, 则优先从该目录读取. `enemy.save` 和 `enemy.path` 用于右栏.
- `arena.name` 是测试存档名. 留空时默认在源存档名后加 `Arena`.
- `mods` 默认为 `[]`, 自动读取左栏源存档的模组. 如需手动指定, 按加载顺序填写 JSON 数组, 例如 `["MyMod/MyMod.dm", "Other.dm"]`. 程序会另行安排内置 OneAge 和所选的调试模组.
- `player.start_province` 和 `enemy.start_province` 是双方在测试地图上的出生省份. 水下国家需要合适的水省. `target_province` 可以另行指定部队放置位置.
- 使用战报时, 程序根据所选一方确定国家. 手写配置按省份复制兵力时, 核对 `arena.own_nation` 和 `arena.enemy_nation`, 在 `player.provinces` 或 `enemy.provinces` 中填写省份编号数组, 例如 `[12, 15]`. 如有多场战斗, 按控制台提示选择战报或跳过.
- `player.extra_units` 和 `enemy.extra_units` 用于补充自定义单位, 默认可以留空.

## 配置模板

有时无法从当前存档复制敌方伪神, 可以手动填写 `enemy.pretender`:

```json
{"id": 3368, "magic_paths": {"F": 4, "A": 4, "W": 2, "E": 2, "S": 4, "D": 2, "N": 3, "B": 2, "H": 0}}
```

在 `extra_units` 中添加额外单位:

```json
[
  {"id": 1256, "count": 1, "magic_paths": {"F": 4, "A": 4, "W": 2, "E": 2, "S": 4, "D": 2, "N": 3, "B": 2, "H": 3}},
  {"id": 211, "count": 50, "as_commander": false}
]
```

## 注意事项

侦察报告中的敌军数量和构成只是估计. 开荒时可以用来粗略测试, 对付其他玩家时尽量使用战报.

不要等到首都被压几回合后才想到测试. 敌人一出现就可以测试, 有条件的话也可以在每次开荒前先测一下.
