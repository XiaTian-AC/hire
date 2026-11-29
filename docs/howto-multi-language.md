# 如何在同一仓库混用多种语言

hire 允许多个 taskfile 在同一个目录共存，任务级别混用；每个任务用它所在语言的长处写。这份指南说清加载顺序、冲突规则和每种语言的接入方式。

## 什么时候用哪种语言

| 你的任务 | 建议 |
|---|---|
| 纯命令拼装、带参数插值 | **TOML**（纯静态，零逻辑，最直白） |
| 需要 if / 循环 / 变量 / 调别人 | **Lua**（原生，零样板，最灵活） |
| 已经在用 Python 生态（脚本、库） | **Python**（装饰器 SDK） |
| 前端 / Node 生态 | **Node**（`hire.js` SDK） |
| 已有 C++ 代码或要极致性能 | **C++**（函数形式，自配 clang） |

各语言的完整写法见 [Lua 参考](lua.md)、[TOML 参考](toml.md)、[契约](contract.md)。

## 一个目录放多个任务文件

`hire ls` 会加载工作目录下的 `Taskfile.{toml,lua,py,js,cpp}`，再加载全局配置目录（`~/.config/hire/`）里的同名族文件。

```powershell
hire init                 # Taskfile.lua
hire init --lang python   # hire.py + Taskfile.py
hire init --lang node     # hire.js + Taskfile.js
hire init --lang cpp      # Taskfile.cpp
```

全部放在同一目录，`hire ls` 一次列出所有任务。**同名任务**：工作目录的覆盖全局配置目录的（并打一条警告）。

> 顺序是「全局先、工作目录后」，后者赢。`--taskfile <path>` 则**只**用那一个文件，不与其它合并。

## 外部语言要先登记运行时

Python / Node / C++ 是**契约程序**，hire 需要知道怎么启动它们。在 `~/.config/hire/config.lua` 写：

```lua
return {
  runtimes = {
    python = "python",                 -- 或 python3
    node   = "node",
    cpp    = { build = "g++ -std=c++20 -O2 -o {out} {src}" },  -- 编译型，结果缓存
  },
}
```

- `python`/`node` 只需命令名（hire 按名探测 PATH）。
- `cpp` 是编译型：给了 `build` 模板，hire 用 `{out}`/`{src}` 编译并缓存编译产物。
- 预设语言不写 config 也能跑（内置默认探测）；config 里的同名项是**覆盖**。

## 任务级混用

不需要「一个目录一种语言」。典型布局：

```
Taskfile.toml     # 简单命令：clean、fmt
Taskfile.lua      # 复杂编排：release（带条件、调 x.run）
Taskfile.py       # 调用你们 Python 工具链的任务
Taskfile.cpp      # 性能敏感的构建步骤
```

`hire build` 只关心任务名，不关心它来自哪个文件。跨文件**不能**用 `x.run`（只在同文件内），跨文件复用就写同名调用或把逻辑放同一文件。

## 每任务指定 shell

```powershell
hire build --shell bash                  # 本次运行用 bash
```

或任务里用 `bash:cmd` 前缀（该命令走一次性 shell，机制见 [Lua 参考 §4](lua.md)）。

## 验证

```powershell
hire ls                     # 所有任务都在？
hire help <task>            # 参数类型对不对？
hire config                 # 实际生效的 runtimes/shells 是什么？
```

## 常见问题

- **Python/Node/C++ 任务没出现**：多半是 `config.lua` 少了 `runtimes` 条目，或解释器不在 PATH。`hire config` 看实际值。
- **同名任务「消失」**：工作目录的覆盖了全局的，检查是否重名。
- **只想跑一个文件**：`hire --taskfile ./dev/Taskfile.py <task>`。
