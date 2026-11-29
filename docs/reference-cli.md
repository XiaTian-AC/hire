# CLI 参考

`hire` 的全部命令、旗标、退出码与查找规则。面向查手册，不面向学习——学习看[教程](tutorial-getting-started.md)。

## 命令

| 命令 | 作用 |
|---|---|
| `hire <task> [args]` | 前台运行一个任务 |
| `hire bstart <task> [args]` | 后台（脱离终端）运行 |
| `hire ls` | 列出任务（含 desc、参数类型） |
| `hire help [task]` / `hire <task> --help` | 总帮助 / 单任务详情 |
| `hire init [--lang <lang>]` | 生成可运行样例（`lua` 默认，或 `python`/`node`/`cpp`） |
| `hire import [--from just\|make\|task] [--force] <file>` | 把 justfile/Makefile/Taskfile.yml 转成 `Taskfile.toml` |
| `hire run <task> [args]` | 强制运行（任务名与内建命令撞名时的逃生口） |
| `hire ls-running` | 列出后台实例（受 `display.ls_running.time` 过滤） |
| `hire watch <name>[#N]` | 实时 tail 后台实例日志 |
| `hire stop <name>[#N]` | 停止后台实例（进程树） |
| `hire clean [--all\|--older-than <dur>]` | 清理已结束实例与日志 |
| `hire config [all\|display\|shells]` | 打印生效配置 |
| `hire version` | 打印版本 |

## 旗标

| 旗标 | 作用 |
|---|---|
| `--shell <name>` | 本次运行选用某个 shell（内建名或 `config.lua` 里注册的） |
| `--taskfile <path>` | 只用指定的一个 taskfile（任意受支持扩展名），不与其它合并 |

`--shell` / `--taskfile` 也可放在任务名之后。

## 退出码

| 码 | 含义 |
|---|---|
| `0` | 成功 |
| `1` | 任务失败 / 加载失败 / 运行期错误 |
| `2` | 用法错误（未知 `--lang`、`hire import` 参数错误等） |

## taskfile 查找规则

1. 工作目录下的 `Taskfile.{toml,lua,py,js,cpp}`（全部探测，存在即加载）。
2. 再加载全局配置目录（`~/.config/hire/`，遵循 `XDG_CONFIG_HOME`）里的同名族文件。
3. **同名任务**：工作目录的覆盖全局的（后者加载，赢），并打一条警告。
4. `--taskfile <path>`：隔离到那一个文件，不合并。

外部语言（py/js/cpp）需要 `config.lua` 里有对应 `runtimes` 条目。

## 配置项（`~/.config/hire/config.lua`）

| 键 | 作用 |
|---|---|
| `shells` | 自定义 shell 名 → 可执行路径（例如注册一个 git-bash） |
| `display.ls_running.time` | `hire ls-running` 的时间窗（`"0"` 只看运行中；`30m`/`1h`/`2d`/`1w`） |
| `display.ls_running.running_first` | 运行中的排在前面 |
| `display.ls_running.newest_first` | 新的在前 |
| `runtimes` | 外部语言运行时：`python = "python"`、`node = "node"`、`cpp = { build = "...", parser = "clang++" }`、自定义扩展名 `ts = { cmd = "node", ext = ".ts" }` |

`hire config` 打印实际生效值（内置默认 + 你的覆盖）。

## 文件位置

| 文件 | 位置 |
|---|---|
| taskfile | 工作目录或 `~/.config/hire/` |
| 配置 | `~/.config/hire/config.lua`（遵循 `XDG_CONFIG_HOME`） |
| 编译/解析缓存 | `XDG_CACHE_HOME/hire/<runtime>/`（C++ 编译产物、AST 解析结果） |

## 相关

- [Lua 参考](lua.md) · [TOML 参考](toml.md) · [契约](contract.md)
- [多语言 how-to](howto-multi-language.md) · [迁移 how-to](howto-migrate.md) · [shell 与后台 how-to](howto-shell-and-background.md)
