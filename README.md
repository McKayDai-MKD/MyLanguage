# MyLanguage

用 C# 手写的一门玩具语言：词法分析 → 语法分析（生成语法树）→ 解释执行。

A tiny hand-written language in C#: lexer → rule-based parser → AST → tree-walking interpreter. Built to learn how compilers work.

## 它是什么

把一行文本（例如 `a=100+200-600;`）一路变成符号表里的值。整个流水线都是手写的，没有用任何解析器生成工具：

| 环节 | 位置 | 做什么 |
|---|---|---|
| 词法分析 | `Code/MyLanguage/Tokens/Lexers/` | 把字符流切成 Token（`Lexer`、`LexerProcessor`），类型定义在 `TokenType.cs` |
| 语法分析 | `Tokens/Parsers/Rules/` | 每种语句一条规则：赋值、`if` / `else`、`while`、代码块、函数调用；匹配失败可回溯到保存的位置再试下一条规则 |
| 语法树 | `ASTrees/` | 规则匹配成功后生成 AST 节点 |
| 解释执行 | `Tokens/Interpreters/DefaultInterpreter.cs` | 遍历 AST 执行，变量写进 `RuntimeEnviroment/SymbolTable.cs` |

## 怎么跑

1. 用 Visual Studio 打开 `Code/MyLanguage.sln`，把 `MyLanguage` 设为启动项目。
2. 直接运行。`Program.Main` 会依次跑四组自测：分词、语法校验、构造语法树、解释器执行，每个环节把结果打印到控制台。
3. 解释器示例 `a=100+200-600;` 执行后，符号表里 `a` 的值是 `-300`。

测试代码在 `Code/MyLanguage/Tests/`，以静态方法的形式写在控制台工程里（不是独立的测试框架）。

## 已知局限

- 语言本身很小：只有整数、字符串字面量、变量赋值、四则运算、比较、`if` / `else`、`while`、代码块和函数调用语句；没有函数定义，也没有类型系统。
- 没有从文件读取源码的入口，示例代码写死在测试里。
- 目标框架是旧版 .NET Framework，没有在新环境验证过能否直接编译。
> **状态**：个人早期项目，已停止维护，代码原样保留，仅供参考。
> **许可证**：仓库未声明许可证（默认保留所有权利），如需使用请先联系作者。
