# awk

```
--field-separator, -F, --assign, -v, --file, -f, --source, -e, --include, -i, --load, -l, --posix, -P, --traditional, -c, --lint, -L, --lint-old, -t, --sandbox, -S, --profile, -p, --pretty-print, -o, --dump-variables, -d, --characters-as-bytes, -b, --bignum, -M, --non-decimal-data, -n, --use-lc-numeric, -N, --re-interval, -r, --gen-pot, -g, --debug, -D, --version, -V, --help, -h, --optimize, -O, --exec, -E
```

## --field-separator / -F

**功能：** 指定输入字段分隔符，取值直接成为 `FS` 变量的初始值。

**基本语法：**
```bash
awk -F: '{print $1, $3}' /etc/passwd
awk -F '\t' '{print $2}' report.tsv
```

**说明：**
- 赋值发生在读取第一条记录之前；如果 BEGIN 规则里再次给 `FS` 赋值，以 BEGIN 中的赋值为准。
- 单个字符按字面处理，多个字符按正则表达式处理，因此 `-F '[ :]'` 可用空格或冒号中的任意一个切分字段。
- 只影响输入字段的切分，输出字段之间的分隔符由 `OFS` 决定，默认仍是空格。
- `-F` 是 POSIX 标准选项，`--field-separator` 这种长形式是 GNU 扩展。
- gawk 手册把它列为历史遗留：在文件名位置写 `FS=:` 也能设置字段分隔符，区别是那种赋值要到 BEGIN 之后才生效。

---

## --assign / -v

**功能：** 在程序开始执行前给变量赋值，使该值在 BEGIN 规则中即可使用。

**基本语法：**
```bash
awk -v n=3 -v sep=- '{print sep $n}' data.txt
awk -v threshold=100 '$3 > threshold' sales.txt
```

**说明：**
- 赋值在 BEGIN 规则之前完成，这与命令行上 `var=val` 形式的赋值相反，后者要到 BEGIN 之后才生效。
- 值按字符串处理，其中的转义序列（如 `\t`）会被解释；命令行赋值形式不会解释转义。
- 可以重复出现，按出现顺序依次生效；只能给标量变量赋值，不能指定数组元素。
- `-v` 是 POSIX 选项，`--assign` 长形式为 gawk 扩展。
- 与 `-F` 的关系：`-v FS=,` 同样能设置输入字段分隔符。

---

## --file / -f

**功能：** 从文件读取 awk 程序源码，而不从命令行的第一个操作数取程序文本。

**基本语法：**
```bash
awk -f report.awk access.log
awk -f common.awk -f report.awk access.log
```

**说明：**
- 可以重复给出，多个源文件按命令行上的先后顺序拼接成一个完整程序。
- 文件名含 `/` 时不做路径搜索；不含 `/` 时按 `AWKPATH` 查找，首次查找失败会补上 `.awk` 后缀再试一次。
- 由 `-f` 读入的内容被视为以 `@namespace "awk"` 开头。
- 与 `-e`、`-i` 混用时，所有源码片段按出现顺序拼接，`-f` 的内容属于主程序源码。
- `-f` 是 POSIX 选项，`--file` 长形式为 gawk 扩展；省略 `-f` 和 `-e` 时程序文本取自第一个非选项参数。

---

## --source / -e

**功能：** 在命令行上直接给出一段程序源码，可与其他源码来源组合使用。

**基本语法：**
```bash
awk -e '{print NR, $0}' -e 'END {print "done"}' notes.txt
```

**说明：**
- 可以重复出现，各片段与 `-f` 指定的文件按命令行顺序拼接成一个程序。
- 每个片段被视为以 `@namespace "awk"` 开头，与 `-f` 的处理一致。
- `-e` 属于 gawk 扩展，POSIX awk 只规定用 `-f` 或第一个操作数提供程序。
- 便于把程序片段分散在包装脚本的多处，或从变量里传入一段程序。

---

## --include / -i

**功能：** 加载一个 awk 源码库文件，等价于源码里的 `@include` 指令。

**基本语法：**
```bash
awk -i lib.awk -f main.awk data.txt
```

**说明：**
- 按 `AWKPATH` 搜索文件，首次失败后补 `.awk` 后缀重试。
- 同一个文件只会加载一次，重复的 include 会被去重，不会重复定义函数。
- 被包含的代码不算主程序源码，因此通常还要用 `-f` 或 `-e` 另外提供主程序。
- 与 `-f` 的区别：`-i` 的内容是可去重的库代码，`-f` 的内容参与主程序拼接。
- 属于 gawk 扩展，POSIX awk 没有该选项。

---

## --load / -l

**功能：** 加载 gawk 扩展共享库，把库中实现的函数引入程序。

**基本语法：**
```bash
awk -l filefuncs 'BEGIN {stat("/etc/passwd", st); print st["size"]}'
```

**说明：**
- 按 `AWKLIBPATH` 搜索共享库，首次失败后补上平台的默认共享库后缀重试。
- 扩展库的初始化函数名应为 `dl_load()`。
- 与源文件里的 `@load` 指令等价。
- 只提供扩展函数，不提供 awk 源码；在 `--sandbox` 沙箱模式下会被禁用。
- 短选项是 `-l`，`-L` 是 `--lint`，两者只差大小写。

---

## --posix / -P

**功能：** 以严格的 POSIX 模式运行，关闭 gawk 的 GNU 扩展。

**基本语法：**
```bash
awk --posix '{print length($0)}' data.txt
```

**说明：**
- 与 `--traditional` 不同：`--posix` 只承认 POSIX 规定的行为，`--traditional` 对齐的是 BWK awk，会承认其非 POSIX 特性。
- 会关闭一批 GNU 扩展，例如 `**` 幂运算符、`\x` 十六进制转义、`|&` 双向管道、间接函数调用等。
- 命令行上出现目录时，默认的“警告并跳过”会变成致命错误。
- 覆盖 `--characters-as-bytes`；环境变量 `POSIXLY_CORRECT` 存在时等同于指定了本选项。
- 按 POSIX 习惯也可以写成 `-W posix`。

---

## --traditional / -c

**功能：** 以 BWK awk 兼容模式运行，不识别 GNU 扩展。

**基本语法：**
```bash
awk --traditional '{print substr($0, 1, 10)}' data.txt
```

**说明：**
- 行为与 Brian Kernighan 维护的 awk 一致，比 `--posix` 宽松，保留 BWK awk 有而 POSIX 未规定的特性。
- 该模式下所有 GNU 扩展都会被关闭，与 `--posix` 在这一点上效果相同。
- 正则表达式的区间表达式在此模式下默认不可用，需要额外加上 `--re-interval`。
- 命令行上的目录参数会变成致命错误。
- 属于 gawk 扩展选项，POSIX awk 没有对应写法。

---

## --lint / -L

**功能：** 对可疑或不可移植到其他 awk 实现的写法给出警告。

**基本语法：**
```bash
awk --lint -f report.awk access.log
```

**说明：**
- 警告写到标准错误，不会改变程序的执行结果，也不会因此中止运行。
- 可带一个可选值限定警告类别：`fatal` 把警告升级为致命错误，`invalid` 只报告确实非法的用法，`no-ext` 关闭针对 gawk 扩展的警告。
- 短选项是 `-L`，与本机的 `-l`（`--load`）只差大小写。
- 与 `--lint-old` 相互独立，可以同时使用。

---

## --lint-old / -t

**功能：** 对无法移植到原始 UNIX awk 的写法给出警告。

**基本语法：**
```bash
awk --lint-old -f legacy.awk data.txt
```

**说明：**
- 检查基准是原始 UNIX awk，比 `--lint` 更严格也更“老派”。
- 同样只输出警告，不影响程序的执行结果。
- 两个 lint 选项可以并用，一次拿到两类警告。
- 属于 gawk 扩展，POSIX awk 没有该选项。

---

## --sandbox / -S

**功能：** 以沙箱模式运行，禁用执行外部命令、重定向与加载动态扩展等能力。

**基本语法：**
```bash
awk --sandbox -f untrusted.awk input.txt
```

**说明：**
- 被禁用的能力包括 `system()`、`getline` 的输入重定向、`print`、`printf` 的输出重定向、通过管道执行命令，以及加载动态扩展。
- 适合运行来源不明的 awk 程序，普通文件读取和数值计算仍然可用。
- 与 `--posix`、`--traditional` 不冲突，可以叠加使用。
- 短选项是 `-S`，`-s` 是关闭优化的 `--no-optimize`。

---

## --profile / -p

**功能：** 运行程序并收集执行统计，把带计数的程序文本写入 profile 文件。

**基本语法：**
```bash
awk --profile=prof.out -f report.awk access.log
```

**说明：**
- 默认写入当前目录的 `awkprof.out`，可用 `--profile=FILE` 指定其他位置。
- 输出是美化后的程序文本，每条语句左侧标注执行次数，用户自定义函数另标注调用次数。
- 隐含 `--no-optimize`，因此开启后运行速度会变慢。
- 程序照常执行，profile 文件只是额外的输出。

---

## --pretty-print / -o

**功能：** 把程序按统一格式重新排版后写入文件。

**基本语法：**
```bash
awk --pretty-print=pretty.awk -f report.awk access.log
```

**说明：**
- 默认写入当前目录的 `awkprof.out`，与 `--profile` 的默认文件同名，同一次运行中同时使用而不指定文件名时会互相覆盖。
- 只输出格式化后的程序，不含执行计数，这是与 `--profile` 的主要区别。
- 隐含 `--no-optimize`。
- 程序仍会正常执行，标准输出与不加该选项时相同。
- 短选项是 `-o`，`-O` 是重新打开优化的 `--optimize`。

---

## --dump-variables / -d

**功能：** 把全局变量、它们的类型和最终值写入文件。

**基本语法：**
```bash
awk --dump-variables=vars.out -f report.awk access.log
```

**说明：**
- 默认写入当前目录的 `awkvars.out`，可用 `--dump-variables=FILE` 指定。
- 内容按变量名排序，记录全局变量的类型与最终值，数组不会展开成元素。
- 在程序执行结束（包括 END 规则）之后写出，是排查变量被意外改写的常用手段。
- 目标文件已存在时会被覆盖。

---

## --characters-as-bytes / -b

**功能：** 把所有输入按单字节字符处理，关闭多字节字符支持。

**基本语法：**
```bash
awk -b '{print length($0)}' legacy.dat
```

**说明：**
- 开启后 `length()`、`substr()`、`index()` 等都按字节计数，不再按字符计数。
- 适用于非 UTF-8 的旧编码数据，或按字节统计大小的二进制数据。
- 只改变字符处理的粒度，不影响记录与字段的分隔规则。
- `--posix` 会覆盖本选项。

---

## --bignum / -M

**功能：** 强制使用任意精度算术。

**基本语法：**
```bash
awk -M 'BEGIN {print 2^100}'
```

**说明：**
- 需要 gawk 在编译时链接 GMP 与 MPFR；没有链接该选项无效，gawk 只给出警告。
- 开启后整数运算不受双精度浮点位数限制，`2^100` 会输出完整整数。
- gawk 5.2 手册注明该特性处于“假释”状态：主要维护者不再积极支持，将来可能被移除。
- 属于 gawk 扩展，POSIX 标准没有对应能力。

---

## --non-decimal-data / -n

**功能：** 把输入数据中的八进制和十六进制字面量识别为数字。

**基本语法：**
```bash
awk --non-decimal-data '{print $1 + 0}' hex.txt
```

**说明：**
- 默认情况下输入里的 `0x1f` 只会被解析成 `0`，`017` 按十进制的 17 处理。
- 只作用于输入数据，程序源码里的十六进制和八进制常量本身始终有效，与该选项无关。
- 手册对它的原文提示是“use with great caution”，因为它会改变所有隐式数值转换的结果。
- 属于 gawk 扩展，POSIX awk 没有该选项。

---

## --use-lc-numeric / -N

**功能：** 解析输入数据时使用当前 locale 规定的小数点字符。

**基本语法：**
```bash
awk --use-lc-numeric '{print $1 + 0}' preise.txt
```

**说明：**
- 默认即使 locale 使用逗号作小数点，gawk 在输入数据中仍只认 `.`。
- 开启后 `1,5` 这类写法会按本地小数点解析成 1.5。
- POSIX 标准要求这种本地化解析，`--posix` 生效时 gawk 已自动采用，本选项用于非 POSIX 模式。
- 只影响输入解析，源码中数字常量的写法不受影响。

---

## --re-interval / -r

**功能：** 启用正则表达式中的区间表达式。

**基本语法：**
```bash
awk --traditional --re-interval '/^[0-9]{4}-[0-9]{2}/ {print}' dates.txt
```

**说明：**
- 从 gawk 4.0 起区间表达式（`{n}`、`{n,m}`）默认已启用，本选项只为向后兼容而保留。
- 在 `--traditional` 模式下区间表达式默认关闭，需要显式加上本选项才能使用。
- 属于 gawk 扩展选项，其他 awk 实现未必提供。

---

## --gen-pot / -g

**功能：** 扫描并解析程序，把其中可本地化的字符串输出成 GNU .pot 模板。

**基本语法：**
```bash
awk --gen-pot -f messages.awk > messages.pot
```

**说明：**
- 模板写到标准输出，需要重定向才能保存成文件。
- 只解析程序、提取字符串，不执行任何规则。
- 通常配合用 `_()` 或 `dcgettext()` 标记的字符串，接入 gettext 翻译流程。
- 属于 gawk 扩展，POSIX awk 没有该选项。

---

## --debug / -D

**功能：** 启动 awk 层级的调试器，交互式地执行和检查程序。

**基本语法：**
```bash
awk --debug=cmds.txt -f report.awk access.log
```

**说明：**
- 默认从键盘（标准输入）读取调试命令；`--debug=FILE` 从文件读取命令，从而实现非交互调试。
- 只能调试通过 `-f` 或 `--include` 提供的源码，直接写在命令行上的程序文本无法调试。
- 进入调试模式后 gawk 先加载源码，再等待调试命令。
- 属于 gawk 扩展，调试命令的完整说明见官方手册。

---

## --version / -V

**功能：** 打印 gawk 的版本信息后立即成功退出。

**基本语法：**
```bash
awk --version
```

**说明：**
- 按 GNU 编码标准，信息类选项打印完就退出，不会执行任何 awk 程序。
- 输出包含版本号与版权信息，报告 bug 时应当一并附上。
- 短选项 `-V` 便于在包装脚本里快速判断当前 awk 是否为 gawk。

---

## --help / -h

**功能：** 打印可用选项的简短摘要后立即成功退出。

**基本语法：**
```bash
awk --help
```

**说明：**
- 摘要只列出常用选项，完整说明需要查看 `man gawk` 或官方手册。
- 与 `--version` 一样属于信息类选项，不会读取任何输入文件。
- 属于 gawk 扩展，POSIX awk 没有该选项。

---

## --optimize / -O

**功能：** 打开 gawk 对程序内部表示的默认优化。

**基本语法：**
```bash
awk -O -f report.awk access.log
```

**说明：**
- 优化默认就是开启的，本选项主要用于撤销先前给出的 `-s` 或 `--no-optimize`。
- 优化只作用于内部表示，不改变程序的语义和输出。
- `--profile` 与 `--pretty-print` 隐含 `--no-optimize`，需要优化时可在其后显式加回本选项。
- 属于 gawk 扩展，POSIX awk 没有该选项。

---

## --exec / -E

**功能：** 从文件读取程序源码，并把该选项作为最后一个选项处理。

**基本语法：**
```bash
awk -E report.awk access.log
```

**说明：**
- 与 `-f` 类似，但 `-E` 是最后被处理的选项，其后的参数不再按选项解析。
- 专为 `#!` 开头的可执行脚本设计，可避免通过 URL 等方式向命令行注入选项甚至源码。
- 会禁用命令行上的变量赋值。
- 属于 gawk 扩展，POSIX awk 没有该选项。
