# 如何从 just / Make / go-task 迁移

`hire import` 把 justfile / Makefile / Taskfile.yml 转成 hire 的纯静态 `Taskfile.toml`。它不追求 100% 复刻——映射共同的部分，每一条没迁过来的特性都会在 stderr 明确警告。

## 用法

```powershell
hire import justfile              # 自动识别格式
hire import Makefile              # 或显式 --from make
hire import --from task Taskfile.yml
hire import --force justfile      # 覆盖已存在的 Taskfile.toml
```

- 产物写到**源文件所在目录**的 `Taskfile.toml`，不碰全局配置目录。
- 目标 `Taskfile.toml` 已存在时默认拒绝，`--force` 才覆盖。
- 成功后 stdout 打印 `wrote <path> (N tasks)`。

## 迁移后先验证

```powershell
hire ls                 # 任务都进来了吗？
hire <task> --help      # 参数类型对不对？
hire <task>             # 真跑一遍（先在副本或 dry-run 环境）
```

`hire import` 只做**静态转换**，不执行源任务。所以「转出来能 load」不等于「行为一致」——务必逐个跑。

## 会警告的常见项

转换器对无法映射的写法保留原文并给一条 `hire: not migrated: ...` 警告，常见的有：

- just 的某些内置函数、变量插值形式
- Make 的特殊前缀（`+`）、部分自动变量
- go-task 的平台分支、复杂 `vars` 组合

看到警告就逐条手动改写——多数情况是把它挪进 `Taskfile.py` / `Taskfile.lua` 用真代码表达。

## 迁过去之后

- 纯命令、带参数插值、简单依赖 → 留在生成的 `Taskfile.toml`，见 [TOML 参考](toml.md)。
- 需要 if / 循环 / 调用 → 把该任务搬进 Lua 或 Python，见 [多语言 how-to](howto-multi-language.md)。
- 参数校验（必填 / 类型）现在就生效：`hire <task> --bogus` 会拒绝未知参数。

## 建议的迁移顺序

1. 先 `hire import` 一口气转换，拿到一个能 `hire ls` 的文件。
2. 逐条处理 stderr 警告，能静态表达的就地改，不能的搬进脚本语言。
3. 用 `hire <task> --help` 对齐参数名和类型。
4. 删掉旧的 justfile / Makefile，把 `Taskfile.toml` 留作唯一入口。
