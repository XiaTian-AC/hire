# 教程：从零到多语言任务

本教程带你从安装走到一个**真正能用**的任务集：带参数、带依赖、前台后台都能跑，并且用上 hire 的两种语言。跟着敲，大约十分钟。

你会得到：一个 `Taskfile.lua` + 一个 `Taskfile.py`，`hire ls` 能列出两个文件的任务，`hire release --tag v1` 能跑通。

## 你会需要

- hire 已安装（`scoop install hire` / `brew install hire`，或从源码 `go build -o hire .`）
- 一个空目录
- 想用 Python 任务的话：`python` 在 PATH 上

---

## 第 1 步：生成第一个任务文件

在空目录里：

```powershell
hire init
```

它写出一个带注释的 `Taskfile.lua`。立刻跑：

```powershell
hire hello
# → hello from hire
```

到这一步你已经看到结果了。`hire ls` 会列出任务，`hire help hello` 看详情。

> 任务是**全局变量**，不是 YAML 里的键。`hello = task { ... }` 就是注册一个名为 `hello` 的任务。

## 第 2 步：给任务加参数和 shell

编辑 `Taskfile.lua`，加一个带参数的任务：

```lua
release = task {
  desc = "打 tag 并推送",
  args = {
    tag   = req "git tag, 例如 v1.1.0",   -- 必填 string
    force = bool "强制推送",               -- bool 开关
  },
  run = function(args)
    x.sh("git tag " .. args.tag)
    if args.force then
      x.sh("git push --force --tags")
    else
      x.sh("git push --tags")
    end
    x.echo("released " .. args.tag)
  end,
}
```

跑：

```powershell
hire release --tag v1.0.0
hire help release          # 看 desc + 类型化参数表
hire release --bogus       # 未知参数直接报错，列出允许的参数
```

`x.sh` 在**同一个持久 shell** 里执行——`cd`、`export` 会跨命令保留。

## 第 3 步：加一个 Python 任务，混在同一个目录

```powershell
hire init --lang python
```

它写出 `hire.py`（SDK）和瘦 `Taskfile.py`。编辑 `Taskfile.py`：

```python
from hire import task, opt
import subprocess

@task("notify", desc="发送通知", args={"msg": opt("内容")})
def notify(a):
    subprocess.run(["echo", "notify:", a.msg or "done"], check=True)

import hire
if __name__ == "__main__":
    hire.dispatch()
```

把 Python 运行时告诉 hire（写 `~/.config/hire/config.lua`）：

```lua
return {
  runtimes = { python = "python" },
}
```

现在：

```powershell
hire ls            # 同时列出 hello / release（来自 Lua）和 notify（来自 Python）
hire notify --msg hi
```

**同一个目录里的多个 taskfile 会全部加载**，任务级别混用无碍；同名任务以工作目录的为准。

## 第 4 步：后台跑

任何任务都能丢到后台，关掉终端也继续：

```powershell
hire bstart notify --msg bg
hire ls-running            # notify#1  pid ...  running
hire watch notify          # 实时看日志；Ctrl+C 只退出查看，不杀任务
hire stop notify           # 结束进程树
```

## 你完成了什么

- 一个 Lua 任务（参数 + 持久 shell + 条件逻辑）
- 一个 Python 任务（同一目录、同一 `hire ls`）
- 后台启动、查看、停止

接下来按需阅读：

- 想换语言、混用多文件：[多语言 how-to](howto-multi-language.md)
- 想从 just / Make / go-task 迁过来：[迁移 how-to](howto-migrate.md)
- 想看 CLI 全貌：[CLI 参考](reference-cli.md)
- 想理解它为什么这么设计：[设计说明](explain-design.md)
