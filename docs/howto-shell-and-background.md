# 如何用持久 shell 与后台任务

两个最容易踩坑的能力：**持久 shell 实例**（`cd`/`export` 跨命令保留）和**后台任务**（关终端也继续）。这份指南给每一种语言的最小写法。

## 持久 shell：为什么需要

普通地一条条起子进程，`cd /tmp` 下一条就失效了。hire 的持久实例是**一个存活到任务结束的 shell 进程**：命令按顺序喂进去，状态保留。

各语言写法：

**Lua** —— `x.sh` 默认就走持久实例：

```lua
run = function()
  x.sh("cd build")
  x.sh("export JOBS=4")
  x.sh("make -j$JOBS")        -- 仍在 build/ 里，$JOBS 还在
  x.sh("echo other", { instance = 2 })  -- 2 号实例，与 1 号隔离
end
```

**C++（函数形式）** —— `hire::sh` 同语义：

```cpp
void build() {
  hire::sh("cd build");
  hire::sh("export JOBS=4");
  hire::sh("make -j$JOBS");
}
```

**Python / Node（v2.3 SDK）**：

```python
from hire import Shell
with Shell() as sh:
    sh.run("cd build")
    sh.run("export JOBS=4")
    sh.run("make -j$JOBS")
    sh.run("echo isolated", 2)   # instance=2
```

```js
const { Shell } = require("./hire.js");
const sh = new Shell();
sh.run("cd build");
sh.run("export JOBS=4");
sh.run("make -j$JOBS");
```

**TOML** —— `cmds` 数组共享同一个持久实例 1，所以 `cd`/`export` 跨行保留：

```toml
[tasks.build]
cmds = ["cd build", "export JOBS=4", "make -j$JOBS"]
```

## 一次性命令：shell: 前缀

有时你**不想**复用实例，只想在一个干净的 shell 里跑一条：

```lua
x.sh("bash:echo hi")      -- 强制一次性，用 bash
```

内置名（`pwsh`/`bash`/`sh`）+ `名字:` 前缀 = 一次性；`C:\path` 这种不会被误当前缀。

## 导出模式：给你的 shell 用

想让任务「产出」一组命令，交给**你的** shell `eval`（比如切目录、导环境变量）：用 `instance = 0`。

```lua
env-setup = task {
  run = function()
    x.sh("export PATH=$HOME/bin:$PATH", { instance = 0 })
    x.sh("cd $HOME/work", { instance = 0 })
  end,
}
```

```powershell
iex (hire env-setup)                  # PowerShell
eval "$(hire env-setup)"              # bash/zsh
```

`instance = 0` 的命令**只收集不执行**，任务成功时一起刷出；任务失败则丢弃。

## 后台任务

任何任务都能脱离终端：

```powershell
hire bstart dev-server                # 启动，立即返回
hire ls-running                       # dev-server#1  pid ...  running
hire watch dev-server                 # 实时 tail 日志（Ctrl+C 只退查看）
hire stop dev-server                  # 结束进程树
hire clean --older-than=7d            # 清理已结束实例和日志
```

- 关掉终端，后台任务继续跑。
- 多实例用 `name#N` 区分（`hire stop dev-server#2`）。
- 外部语言任务同样支持——后台子进程会重新加载同一份 taskfile 列表。

## 常见问题

- **Python/Node 的 `cd` 不生效**：如果不是用 `Shell`，每条 `subprocess`/`execSync` 都是新进程。用 `Shell`，或串成一条 `cd x && ...`。
- **Node 命令失败没被 catch**：Windows 管道无同步 fd，非零退出是**未捕获错误 → exit 1**，调用方不能 try/catch；已排队命令仍会执行。见 [契约](contract.md)。
- **导出模式没输出**：检查任务是否成功退出——失败会丢弃收集的命令。
- **后台任务找不到**：`hire ls-running` 默认只看近期窗口，`clean` 可能已清理，看 `display.ls_running.time` 配置。
