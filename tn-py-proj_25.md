# 附录。使用 argparse

| 通常，将正确数据输入到你的程序中是一项真正的苦差事。`argparse` 模块使得验证用户输入的参数以及在他们提供错误输入时生成有用的错误信息变得容易得多。它就像你程序的“保安”，只允许正确的值进入程序。使用 `argparse` 正确定义参数是使本书中的程序正常工作的关键第一步。例如，第一章讨论了一个非常灵活的程序，它可以向一个可选命名的实体（如“世界”或“宇宙”）发出热情的问候： | ![](img/A-unnumb-1.png)  |
| --- | --- |

```
$ ./hello.py                      ①
Hello, World!
$ ./hello.py --name Universe      ②
Hello, Universe!
```

① 当程序在没有输入值的情况下运行时，它将使用“World”作为问候的实体。

② 程序可以接受一个可选的 --name 值来覆盖默认值。

程序将对 `-h` 和 `--help` 标志做出有助的文档响应：

```
$ ./hello.py -h                                             ①
usage: hello.py [-h] [-n str]                               ②

Say hello                                                   ③

optional arguments:
  -h, --help          show this help message and exit       ④
  -n str, --name str  The name to greet (default: World)    ⑤
```

① 程序的参数是 -h，这是请求帮助的“短”标志。

② 这一行显示了程序接受的所有选项的摘要。括号 [] 中的参数表明它们是可选的。

③ 这是程序的描述。

④ 我们可以使用“短”名 -h 或“长”名 --help 来请求程序关于如何运行的帮助。

⑤ 可选的“name”参数也有短名 -n 和长名 --name。

所有这些都可以通过 hello.py 程序中的两行代码实现：

```
parser = argparse.ArgumentParser(description='Say hello')                   ①
parser.add_argument('-n', '--name', default='World', help='Name to greet')  ②
```

① 解析器将为我们解析参数。如果用户提供了未知参数或错误的参数数量，程序将显示用法语句并停止运行。

② 此程序唯一的参数是一个可选的 --name 值。

注意：您不需要定义 `-h` 或 `--help` 标志。这些是由 `argparse` 自动生成的。实际上，您永远不应该尝试使用这些值，因为它们几乎是通用的选项，大多数用户都会期望。

`argparse` 模块帮助我们定义参数解析器并生成帮助信息，节省了我们大量时间，并使我们的程序看起来更专业。本书中的每个程序都在不同的输入上进行测试，所以你将真正理解如何使用此模块。我建议你查看 `argparse` 文档 ([`docs.python.org/3/library/argparse.html`](https://docs.python.org/3/library/argparse.html))。

现在，让我们进一步探讨这个模块能为我们做什么。在本附录中，你将

+   学习如何使用 `argparse` 处理位置参数、选项和标志

+   为选项设置默认值

+   使用 `type` 强制用户提供数值或文件等值

+   使用 `choices` 限制选项的值

## A.1 参数类型

命令行参数可以按以下方式分类：

+   *位置参数* ——参数的顺序和数量决定了它们的含义。一些程序可能期望，例如，第一个参数是文件名，第二个参数是输出目录。位置参数通常是必需的（非可选）参数。使它们成为可选的是困难的——你将如何编写一个接受两个或三个参数的程序，其中第二个和第三个参数是独立的和可选的？在第一章 hello.py 的第一个版本中，问候的名称作为位置参数提供。

+   *命名选项* ——大多数命令行程序定义一个*短*名称，如`-n`（一个短横线和单个字符），以及一个*长*名称，如`--name`（两个短横线和单词），后面跟一些值，如 hello.py 程序中的名称。命名选项允许以任何顺序提供参数——它们的*位置*并不重要。这使得它们在用户不需要提供它们时成为正确的选择（毕竟它们是*选项*）。为选项提供合理的默认值是很好的。当我们将 hello.py 中必需的位置`name`参数更改为可选的`--name`参数时，我们使用了“World”作为默认值，这样程序就可以在没有用户输入的情况下运行。请注意，某些其他语言，如 Java，可能使用单个短横线定义长名称，如`-jar`。

+   *标志* ——类似于“是”/“否”或`True`/`False`的布尔值，通过看起来像命名选项的东西表示，但名称后面没有值；例如，用于开启调试的`-d`或`--debug`标志。通常，标志的存在表示参数的值为`True`，其不存在则表示`False`，所以`--debug`会开启*调试*，而其不存在则表示关闭。

## A.2 使用模板启动程序

记住使用`argparse`定义参数的所有语法并不容易，所以我为你创建了一种方法，让你可以从一个模板开始编写新程序，该模板包括这些以及其他一些将使你的程序更容易阅读和运行的结构。

开始一个新程序的一种方法是通过使用 new.py 程序。从存储库的顶层，你可以执行以下命令：

```
$ bin/new.py foo.py
```

或者，你可以复制模板：

```
$ cp template/template.py foo.py
```

生成的程序将与你创建它的方式无关，并且它将包含如何声明上一节中概述的每种参数类型的示例。此外，你可以使用`argparse`来验证输入，例如确保一个参数是数字，而另一个参数是文件。

让我们看看我们新程序生成的帮助信息：

```
$ ./foo.py -h                                                         ①
usage: foo.py [-h] [-a str] [-i int] [-f FILE] [-o] str               ②

Rock the Casbah                                                       ③

positional arguments:                                                 ④
  str                   A positional argument

optional arguments:                                                   ⑤
  -h, --help            show this help message and exit               ⑥
  -a str, --arg str     A named string argument (default: )           ⑦
  -i int, --int int     A named integer argument (default: 0)         ⑧
  -f FILE, --file FILE  A readable file (default: None)               ⑨
  -o, --on              A boolean flag (default: False)               ⑩
```

① 每个程序都应该对-h 和--help 做出响应，显示帮助信息。

② 这是对下面更详细描述的选项的简要总结。

③ 这是整个程序的描述。

④ 该程序定义了一个位置参数，但你可以有更多。你很快就会看到如何定义这些参数。

⑤ 可选参数可以省略，因此你应该为它们提供合理的默认值。

⑥ 当您使用 argparse 时，`-h` 和 `--help` 参数总是存在的；您不需要定义它们。

⑦ `-a` 或 `--arg` 选项接受一些文本，这通常被称为“字符串”。

⑧ `-i` 或 `--int` 选项必须是一个整数值。如果用户提供了“one”或“4.2”，这些将被拒绝。

⑨ `-f` 或 `--file` 选项必须是一个有效、可读的文件。

⑩ `-o` 或 `--on` 是一个标志。注意 `-f FILE` 描述指定“FILE”值应跟在 `-f` 之后，但对此标志没有值跟随选项。标志要么存在，要么不存在，因此它分别对应于布尔值 True 或 False。

## A.3 使用 argparse

生成前面用法的代码位于一个名为 `get_args()` 的函数中，其代码如下：

```
def get_args():
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Rock the Casbah',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('positional',
                        metavar='str',
                        help='A positional argument')

    parser.add_argument('-a',
                        '--arg',
                        help='A named string argument',
                        metavar='str',
                        type=str,
                        default='')

    parser.add_argument('-i',
                        '--int',
                        help='A named integer argument',
                        metavar='int',
                        type=int,
                        default=0)

    parser.add_argument('-f',
                        '--file',
                        help='A readable file',
                        metavar='FILE',
                        type=argparse.FileType('r'),
                        default=None)

    parser.add_argument('-o',
                        '--on',
                        help='A boolean flag',
                        action='store_true')

    return parser.parse_args()
```

您可以将此代码放在您喜欢的任何地方，但定义和验证参数有时可能会相当长。我喜欢将此代码分离到一个我称为 `get_args()` 的函数中，并且我总是在程序中首先定义此函数。这样，当我阅读源代码时，我就可以立即看到它。

`get_args()` 函数定义如下：

```
def get_args():                         ①
    """Get command-line arguments"""    ②
```

① `def` 关键字定义了一个新函数，函数的参数列在括号中。即使 `get_args()` 函数没有参数，括号仍然是必需的。

② 函数定义之后的三个引号行是“文档字符串”，它作为函数的一点点文档。文档字符串不是必需的，但它们是良好的风格，如果遗漏了它们，Pylint 会提出警告。

### A.3.1 创建解析器

以下代码片段创建了一个`parser`，该`parser`将处理命令行中的参数。在这里，“解析”意味着从提供的作为参数的文本片段的顺序和语法中推导出一些含义：

```
parser = argparse.ArgumentParser(                             ①
    description='Argparse Python script',                     ②
    formatter_class=argparse.ArgumentDefaultsHelpFormatter)   ③
```

① 调用 `argparse.ArgumentParser()` 函数来创建一个新的解析器。

② 您程序的用途的简要总结。

③ `formatter_class` 参数告诉 `argparse` 在用法中显示默认值。

您应该阅读 `argparse` 的文档，以查看您可以使用来定义 `parser` 或参数的所有其他选项。在 REPL 中，您可以从 `help(argparse)` 开始，或者您可以在互联网上查找[`docs.python.org/3/library/argparse.html`](https://docs.python.org/3/library/argparse.html)上的文档。

### A.3.2 创建位置参数

以下行将创建一个新的 *位置* 参数：

```
parser.add_argument('positional',                      ①
                    metavar='str',                     ②
                    help='A positional argument')      ③
```

① 缺少前导破折号使得这是一个位置参数，而不是名为“位置”的参数。

② 向用户提供数据类型的提示。默认情况下，所有参数都是字符串。

③ 参数用法的简要描述

记住，参数不是位置参数，因为其 *名称* 是“位置”。那只是为了提醒你它 *确实是* 一个位置参数。`argparse` 将字符串 `'positional'` 解释为位置参数，因为其 *名称* 没有以任何破折号开头。

### A.3.3 创建可选字符串参数

以下行创建了一个短名称为`-a`和长名称为`--arg`的*可选*参数。它将是一个默认值为`''`（空字符串）的`str`。

```
parser.add_argument('-a',                              ①
                    '--arg',                           ②
                    help='A named string argument',    ③
                    metavar='str',                     ④
                    type=str,                          ⑤
                    default='')                        ⑥
```

① 简短名称

② 长名称

③ 用作使用的简要描述

④ 用作使用说明的类型提示

⑤ 实际的 Python 数据类型（注意`str`周围没有引号）

⑥ 默认值

注意：你可以在自己的程序中省略短名称或长名称，但提供两者是良好的做法。本书中的大多数测试都将使用短名称和长名称选项来测试你的程序。

如果你想要将其作为一个必需的命名参数，你应该移除`default`并添加`required=True`。

### A.3.4 创建可选数字参数

以下行创建了一个名为`-i`或`--int`的选项，它接受一个默认值为`0`的`int`（整数）。如果用户提供的任何内容都不能被解释为整数，`argparse`模块将停止处理参数，并打印一条错误消息和简短的使用说明。

```
parser.add_argument('-i',                               ①
                    '--int',                            ②
                    help='A named integer argument',    ③
                    metavar='int',                      ④
                    type=int,                           ⑤
                    default=0)                          ⑥
```

① 简短名称

② 长名称

③ 使用说明的简要描述

④ 用作使用说明的类型提示

⑤ 必须将字符串转换为的 Python 数据类型。你也可以使用`float`来表示浮点值（带有小数部分的数字，如 3.14）。

⑥ 默认值

在这种方式下定义数字参数的一个主要原因是`argparse`会将输入转换为正确的类型。所有来自命令行的值都是字符串，程序的任务是将每个值转换为实际的数值。如果你告诉`argparse`该选项应该是`type=int`，那么当你从`parser`请求值时，它已经转换成了实际的`int`值。

如果用户提供的值不能转换为`int`，该值将被拒绝。请注意，你也可以使用`type=float`来接受并转换输入为浮点值。这可以节省你大量的时间和精力。

### A.3.5 创建可选文件参数

以下行创建了一个名为`-f`或`--file`的选项，它只接受有效的、可读的文件。这个参数本身就物有所值，因为它将为你节省大量验证用户输入的时间。请注意，几乎每个有文件作为输入的练习都将有测试，这些测试会传递*无效*的文件参数以确保你的程序拒绝它们。

```
parser.add_argument('-f',                           ①
                    '--file',                       ②
                    help='A readable file',         ③
                    metavar='FILE',                 ④
                    type=argparse.FileType('r'),    ⑤
                    default=None)                   ⑥
```

① 简短名称

② 长名称

③ 简短的使用说明

④ 类型建议

⑤ 表示该参数必须命名一个可读的（'r'）文件

⑥ 默认值

运行程序的人负责提供文件的地址。例如，如果你在存储库的顶层创建了 foo.py 程序，那里将有一个 README.md 文件。我们可以将其用作程序的输入，并且它将被接受为有效的参数：

```
$ ./foo.py -f README.md foo
str_arg = ""
int_arg = "0"
file_arg = "README.md"
flag_arg = "False"
positional = "foo"
```

如果我们提供一个无效的`--file`参数，如“blargh”，我们将得到一个错误消息：

```
$ ./foo.py -f blargh foo
usage: foo.py [-h] [-a str] [-i int] [-f FILE] [-o] str
foo.py: error: argument -f/--file: can't open 'blargh': \
[Errno 2] No such file or directory: 'blargh'
```

### A.3.6 创建标志选项

标志选项略有不同，因为它不接收像字符串或整数这样的值。标志要么存在，要么不存在，并且它们通常表示某个想法是 `True` 或 `False`。

你已经看到了 `-h` 和 `--help` 标志。它们后面没有跟随任何值。它们要么存在，在这种情况下程序应该打印一个“用法”语句，要么不存在，在这种情况下程序不应该打印。在本书的所有练习中，我使用标志来表示当它们存在时为 `True` 值，否则为 `False`，我们可以使用 `action='store_true'` 来表示。

例如，new.py 展示了这种名为 `-o` 或 `--on` 的标志的示例：

```
parser.add_argument('-o',                     ①
                    '--on',                   ②
                    help='A boolean flag',    ③
                    action='store_true')      ④
```

① 短名称

② 长名称

③ 简要使用说明

④ 当此标志存在时应该做什么。当它存在时，我们为 `on` 使用 True 值。当标志不存在时，默认值将是 False。

并非所有像这样的“标志”都应该在存在时解释为 `True`。你可以使用 `action='store_false'` 来代替，在这种情况下，当标志存在时，`on` 将是 `False`，默认值将是 `True`。你还可以在标志存在时存储一个或多个常量值。

读取 `argparse` 文档，了解你可以定义此参数的各种方式。就本书的目的而言，我们将仅使用标志来开启某些行为。

### A.3.7 从 get_args 返回

`get_args()` 函数中的最后一个语句是 `return`，它返回 `parser` 对象解析参数的结果。也就是说，调用 `get_args()` 的代码将接收到这个表达式的结果：

```
return parser.parse_args()
```

这个表达式可能会失败，因为 `argparse` 发现用户提供了无效的参数，例如当它期望一个 `float` 值时提供了一个字符串值，或者可能是一个拼写错误的文件名。如果解析成功，我们将能够从我们的程序内部访问用户提供的所有值。

此外，参数的值将是我们在其中指定的 *类型*。也就是说，如果我们指定 `--int` 参数应该是一个 `int`，那么当我们请求 `args.int` 时，它已经是一个 `int`。如果我们定义一个文件参数，我们将得到一个 *打开的文件句柄*。这可能现在看起来并不令人印象深刻，但它实际上非常有帮助。

如果你参考我们生成的 foo.py 程序，你会看到 `main()` 函数调用了 `get_args()`，因此 `get_args()` 的 `return` 将返回到 `main()`。从那里，我们可以使用位置参数的名称或可选参数的长名称来访问我们刚刚定义的所有值：

```
def main():
    args = get_args()
    str_arg = args.arg
    int_arg = args.int
    file_arg = args.file
    flag_arg = args.on
    pos_arg = args.positional
```

## A.4 使用 argparse 的示例

本书中的许多程序测试可以通过学习如何有效地使用`argparse`来验证程序的参数来满足。我认为命令行是程序的边界，你需要明智地决定允许什么进入你的程序。你应该始终预期并防御每个参数可能出错的情况。1 第一章的 hello.py 程序是一个单位置参数和一个单可选参数的例子。让我们看看更多关于如何使用`argparse`的例子。

### A.4.1 单个位置参数

这是第一章 hello.py 程序的第一版，它需要一个参数来指定问候的名字：

```
#!/usr/bin/env python3
"""A single positional argument"""

import argparse

# --------------------------------------------------
def get_args():
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='A single positional argument',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('name', metavar='name', help='The name to greet')  ①

    return parser.parse_args()

# --------------------------------------------------
def main():
    """Make a jazz noise here"""

    args = get_args()
    print('Hello, ' + args.name + '!')                                     ②

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① 名称参数不以连字符开头，因此这是一个位置参数。metavar 将在帮助信息中显示，以使用户知道这个参数应该是什么。

② 程序的第一个位置参数提供的任何内容都将可在`args.name`槽中访问。

如果程序没有接收到恰好一个参数，它将不会打印“Hello”行。如果没有提供任何参数，它将打印一条简短的用法说明，关于如何正确调用程序的方法：

```
$ ./one_arg.py
usage: one_arg.py [-h] name
one_arg.py: error: the following arguments are required: name
```

如果我们提供多个参数，它将再次抱怨。这里“Emily”和“Bronte”是两个参数，因为命令行上的参数由空格分隔。程序抱怨收到了一个未定义的第二个参数：

```
$ ./one_arg.py Emily Bronte
usage: one_arg.py [-h] name
one_arg.py: error: unrecognized arguments: Bronte
```

只有当我们向程序提供一个参数时，它才会运行：

```
$ ./one_arg.py "Emily Bronte"
Hello, Emily Bronte!
```

虽然使用`argparse`来处理这样一个简单的程序可能显得有些过度，但它表明`argparse`可以为我们做大量的错误检查和参数验证。

### A.4.2 两个不同的位置参数

假设你想要两个不同的位置参数，比如要订购的物品的*颜色*和*大小*。颜色应该是一个`str`类型，大小应该是一个`int`类型的值。当你按位置定义它们时，你声明它们的顺序就是用户必须提供参数的顺序。在这里，我们首先定义`color`，然后是`size`：

```
#!/usr/bin/env python3
"""Two positional arguments"""

import argparse

# --------------------------------------------------
def get_args():
    """get args"""

    parser = argparse.ArgumentParser(
        description='Two positional arguments',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('color',                     ①
                        metavar='color',
                        type=str,
                        help='The color of the garment')

    parser.add_argument('size',                      ②
                        metavar='size',
                        type=int,
                        help='The size of the garment')

    return parser.parse_args()

# --------------------------------------------------
def main():
    """main"""

    args = get_args()
    print('color =', args.color)                     ③
    print('size =', args.size)                       ④

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① 这将是第一个位置参数，因为它首先被定义。注意，metavar 已被设置为'color'而不是'str'，因为它更能描述我们期望的字符串类型——一个描述服装“颜色”的字符串。

② 这将是第二个位置参数。这里 metavar='size'，它可以是像 4 这样的数字，也可以是像'small'这样的字符串，所以它仍然是不确定的。

③ 通过颜色参数的名称访问“color”参数。

④ 通过大小参数的名称访问“size”参数。

再次，用户必须提供恰好两个位置参数。不输入任何参数将触发一条简短的用法说明：

```
$ ./two_args.py
usage: two_args.py [-h] color size
two_args.py: error: the following arguments are required: color, size
```

只输入一个参数也不行。我们被告知“size”缺失：

```
$ ./two_args.py blue
usage: two_args.py [-h] color size
two_args.py: error: the following arguments are required: size
```

如果我们提供两个字符串，比如“blue”用于颜色和“small”用于大小，大小值将被拒绝，因为它需要是一个整数值：

```
$ ./two_args.py blue small
usage: two_args.py [-h] color size
two_args.py: error: argument size: invalid int value: 'small'
```

| 如果我们给出两个参数，第二个参数可以解释为 `int`，那么一切正常：

```
$ ./two_args.py blue 4
color = blue
size = 4
```

记住，来自命令行的所有参数都是字符串。命令行不需要像 Python 那样在 `blue` 或 `4` 周围加上引号来将它们转换为字符串。在命令行中，一切都是字符串，所有参数都以字符串的形式传递给 Python。 | ![图片](img/A-unnumb-2.png)  |

当我们告诉 `argparse` 第二个参数需要是一个 `int` 时，`argparse` 将尝试将字符串 `'4'` 转换为整数 `4`。如果你提供 `4.1`，它也会被拒绝：

```
$ ./two_args.py blue 4.1
usage: two_args.py [-h] str int
two_args.py: error: argument int: invalid int value: '4.1'
```

| ![图片](img/A-unnumb-3.png)  | 位置参数要求用户记住参数的正确顺序。如果我们错误地将 `str` 和 `int` 参数调换顺序，`argparse` 将检测到无效值：

```
$ ./two_args.py 4 blue
usage: two_args.py [-h] COLOR SIZE
two_args.py: error: argument SIZE: invalid int value: 'blue'
```

|

然而，想象一下，有两个字符串或两个数字代表两个 *不同* 的值的情况，比如汽车的制造商和型号，或者一个人的身高和体重。你如何检测参数是否被反转？

一般而言，我只创建接受恰好一个位置参数或一个或多个相同参数的程序，比如要处理的文件列表。

### A.4.3 使用选择选项限制值

在我们之前的示例中，没有任何阻止用户提供 *两个整数值* 的东西：

```
$ ./two_args.py 1 2
color = 1
size = 2
```

`1` 是一个字符串。它可能看起来像数字，但实际上它是 *字符* `'1'`。这是一个有效的字符串值，所以我们的程序接受它。

我们的程序也会接受“size”为 `-4`，这显然不是一个有效的尺寸：

```
$ ./two_args.py blue -4
color = blue
size = -4
```

我们如何确保用户提供了有效的 `color` 和 `size`？假设我们只提供原色衬衫。我们可以使用 `choices` 选项传递一个有效值的列表。

在以下示例中，我们将 `color` 限制为“red”、“yellow”或“blue”。此外，我们可以使用 `range(1,` `11)` 生成一个从 1 到 10 的数字列表（不包括 11！）作为衬衫的有效尺寸：

```
#!/usr/bin/env python3
"""Choices"""

import argparse

# --------------------------------------------------
def get_args():
    """get args"""

    parser = argparse.ArgumentParser(
        description='Choices',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('color',
                        metavar='str',
                        help='Color',
                        choices=['red', 'yellow', 'blue'])        ①

    parser.add_argument('size',
                        metavar='size',
                        type=int,
                        choices=range(1, 11),                     ②
                        help='The size of the garment')

    return parser.parse_args()

# --------------------------------------------------
def main():
    """main"""

    args = get_args()                                             ③
    print('color =', args.color)
    print('size =', args.size)

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① 选择选项接受一个值列表。如果用户未能提供这些值之一，argparse 将停止程序。

② 用户必须从 1-10 的数字中选择，否则 argparse 将因错误而停止。

③ 如果我们的程序到达这个点，我们知道 `args.color` 一定是这些值之一，而 `args.size` 是一个介于 1-10 之间的整数值。除非两个参数都有效，否则程序永远不会到达这个点。

列表中没有的任何值都将被拒绝，并且用户将看到有效的选择。再次强调，没有值被拒绝：

```
$ ./choices.py
usage: choices.py [-h] color size
choices.py: error: the following arguments are required: color, size
```

如果我们提供“purple”，它将被拒绝，因为它不在我们定义的 `choices` 中。`argparse` 生成的错误信息会告诉用户问题（“无效选择”），并列出可接受的颜色：

```
$ ./choices.py purple 1
usage: choices.py [-h] color size
choices.py: error: argument color: \
invalid choice: 'purple' (choose from 'red', 'yellow', 'blue')
```

![图片](img/A-unnumb-4.png)

同样，对于负的 `size` 参数：

```
$ ./choices.py red -1
usage: choices.py [-h] color size
choices.py: error: argument size: \
invalid choice: -1 (choose from 1, 2, 3, 4, 5, 6, 7, 8, 9, 10)
```

只有当两个参数都有效时，我们才能继续：

```
$ ./choices.py red 4
color = red
size = 4
```

这实际上是非常多的错误检查和反馈，你永远不需要编写。最好的代码是你不需要编写的代码！

### A.4.4 同一位置参数的两个

如果我们正在编写一个加法两个数字的程序，我们可以将它们定义为两个位置参数，如`number1`和`number2`。但由于它们是相同类型的参数（我们将要相加的两个数字），使用`nargs`选项告诉`argparse`你想要恰好两个这样的参数可能更有意义：

```
#!/usr/bin/env python3
"""nargs=2"""

import argparse

# --------------------------------------------------
def get_args():
    """get args"""

    parser = argparse.ArgumentParser(
        description='nargs=2',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('numbers',
                        metavar='int',
                        nargs=2,              ①
                        type=int,             ②
                        help='Numbers')

    return parser.parse_args()

# --------------------------------------------------
def main():
    """main"""

    args = get_args()
    n1, n2 = args.numbers                     ③
    print(f'{n1} + {n2} = {n1 + n2}')         ④

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① `nargs=2`将要求恰好两个值。

② 每个值都必须可以被解析为整数值，否则程序将出错。

③ 由于我们定义了数字恰好有两个值，我们可以将它们复制到两个变量中。

④ 因为这些是实际的整数值，所以加号（+）的结果将是数值相加而不是字符串连接。

帮助信息表明我们想要两个数字：

```
$ ./nargs2.py
usage: nargs2.py [-h] int int
nargs2.py: error: the following arguments are required: int
```

当我们提供两个良好的整数值时，我们得到它们的和：

```
$ ./nargs2.py 3 5
3 + 5 = 8
```

| 注意，`argparse`将`n1`和`n2`的值转换为实际的整数值。如果你将`type=int`改为`type=str`，你会发现程序将打印`35`而不是`8`，因为 Python 中的`+`运算符既用于加法也用于字符串连接！

```
>>> 3 + 5
8
>>> '3' + '5'

```

| ![](img/A-unnumb-5.png)  |
| --- |

### A.4.5 同一位置参数的一个或多个

你可以将你的两个数字加法程序扩展成一个可以累加你提供的任意多个数字的程序。当你想要某个参数的“一个或多个”值时，你可以使用`nargs='+'`：

```
#!/usr/bin/env python3
"""nargs=+"""

import argparse

# --------------------------------------------------
def get_args():
    """get args"""

    parser = argparse.ArgumentParser(
        description='nargs=+',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('numbers',
                        metavar='int',
                        nargs='+',                                         ①
                        type=int,                                          ②
                        help='Numbers')

    return parser.parse_args()

# --------------------------------------------------
def main():
    """main"""

    args = get_args()
    numbers = args.numbers                                                 ③

    print('{} = {}'.format(' + '.join(map(str, numbers)), sum(numbers)))   ④

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① 加号（+）将使 nargs 接受一个或多个值。

② `int`表示所有值都必须是整数值。

③ 数字将是一个至少包含一个元素的列表。

④ 如果你不理解这一行，不要担心。你会在书的结尾理解它。

注意，这意味着`args.numbers`始终是一个`list`。即使用户只提供一个参数，`args.numbers`也将是一个包含该单个值的`list`：

```
$ ./nargs+.py 5
5 = 5
$ ./nargs+.py 1 2 3 4
1 + 2 + 3 + 4 = 10
```

你也可以使用`nargs='*'`来表示参数可以有零个或多个，而`nargs='?'`表示参数可以有零个或一个。

### A.4.6 文件参数

到目前为止，你已经看到了如何指定一个参数应该是`str`（默认类型）、`int`或`float`等类型。还有很多需要文件作为输入的练习，对于这些，你可以使用`argparse.FileType('r')`的`type`来表示参数必须是一个*可读*的*文件*（`'r'`部分）。

如果你还想要求文件必须是*文本*（而不是二进制文件），你可以添加一个`'t'`。这些选项在你阅读第五章后会有更多的意义。

这里是一个 Python 中实现`cat -n`命令的示例，其中`cat`将*连接*一个可读的文本文件，而`-n`表示要*编号*输出行：

```
#!/usr/bin/env python3
"""Python version of `cat -n`"""

import argparse

# --------------------------------------------------
def get_args():
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Python version of `cat -n`',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file',
                        metavar='FILE',
                        type=argparse.FileType('rt'),      ①
                        help='Input file')

    return parser.parse_args()

# --------------------------------------------------
def main():
    """Make a jazz noise here"""

    args = get_args()

    for i, line in enumerate(args.file, start=1):          ②
        print(f'{i:6}  {line}', end='')

# --------------------------------------------------
if __name__ == '__main__':
    main():
```

① 如果参数没有命名一个有效、可读的文本文件，它将被拒绝。

② `args.file`的值是一个打开的文件句柄，我们可以直接读取。再次提醒，如果你不理解这段代码，不要担心。我们将在章节中详细讨论文件句柄。

当我们将一个参数定义为`type=int`时，我们会得到一个实际的`int`值。在这里，我们将`file`参数定义为`FileType`，因此我们收到一个*打开的文件句柄*。如果我们把`file`参数定义为字符串，我们就必须手动检查它是否是一个文件，然后使用`open()`来获取文件句柄：

```
#!/usr/bin/env python3
"""Python version of `cat -n`, manually checking file argument"""

import argparse
import os

# --------------------------------------------------
def get_args():
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Python version of `cat -n`',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file', metavar='str', type=str, help='Input file')

    args = parser.parse_args()                          ①

    if not os.path.isfile(args.file):                   ②
        parser.error(f'"{args.file}" is not a file')    ③

    args.file = open(args.file)                         ④

    return args

# --------------------------------------------------
def main():
    """Make a jazz noise here"""

    args = get_args()

    for i, line in enumerate(args.file, start=1):
        print(f'{i:6}  {line}', end='')

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① 截获参数。

② 检查文件参数是否不是一个文件。

③ 打印错误信息并以非零值退出程序。

④ 将文件替换为打开的文件句柄。

使用`FileType`定义，你不需要编写任何这样的代码。

你也可以使用`argparse.FileType('w')`来表示你想要一个可以打开用于*写入*的文件名（`'w'`）。你可以传递额外的参数来指定如何打开文件，例如编码。有关更多信息，请参阅文档。

### A.4.7 手动检查参数

在我们从`get_args()`返回之前，也可以手动验证参数。例如，我们可以定义`--int`应该是一个`int`，但如何要求它必须在 1 到 10 之间呢？

一种相当简单的方法是手动检查值。如果有问题，你可以使用`parser.error()`函数来停止程序的执行，打印错误信息以及简短的用法说明，然后以错误值退出：

```
#!/usr/bin/env python3
"""Manually check an argument"""

import argparse

# --------------------------------------------------
def get_args():
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Manually check an argument',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('-v',
                        '--val',
                        help='Integer value between 1 and 10',
                        metavar='int',
                        type=int,
                        default=5)

    args = parser.parse_args()                                         ①
    if not 1 <= args.val <= 10:                                        ②
        parser.error(f'--val "{args.val}" must be between 1 and 10')   ③

    return args                                                        ④

# --------------------------------------------------
def main():
    """Make a jazz noise here"""

    args = get_args()
    print(f'val = "{args.val}"')

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① 解析参数。

② 检查`args.int`的值是否不在 1 到 10 之间。

③ 使用错误信息调用`parser.error()`。错误信息和简短的用法说明将显示给用户，程序将立即以非零值退出以指示错误。

④ 如果我们到达这里，一切正常，程序将继续按正常方式运行。

如果我们提供一个好的`--val`，一切都会顺利：

```
$ ./manual.py -v 7
val = "7"
```

如果我们用类似`20`这样的值运行这个程序，我们会得到一个错误信息：

```
$ ./manual.py -v 20
usage: manual.py [-h] [-v int]
manual.py: error: --val "20" must be between 1 and 10
```

在这里无法判断，但`parser.error()`也会导致程序以非零状态退出。在命令行世界中，退出状态为`0`表示“没有错误”，所以任何不是`0`的都视为错误。你可能还没有意识到这有多么美妙，但请相信我，确实如此。

### A.4.8 自动帮助

当你使用`argparse`定义程序参数时，`-h`和`--help`标志将被保留用于生成帮助文档。你不需要添加这些，也不允许将这些标志用于其他目的。

| 我认为这份文档就像是你程序的入口。门是我们进入建筑物和汽车等地方的方式。你有没有遇到过不知道如何打开的门？或者一个明明把手是设计用来“拉”的，却需要“推”的标志？唐·诺曼（Don Norman）在《日常事物的设计》（The Design of Everyday Things，Basic Books，2013）一书中使用“affordances”这个术语来描述对象向我们展示的界面，这些界面或描述了我们应该如何使用它们，或不描述。 | ![](img/A-unnumb-6.png)  |
| --- | --- |

您程序的用法说明就像门把手一样。它应该让用户确切地知道如何使用它。当我遇到一个我从未使用过的程序时，我会要么不带参数运行它，要么使用`-h`或`--help`。我*期望*看到某种用法说明。唯一的替代方案是打开源代码本身并研究如何运行程序以及如何修改它，而这绝对是一种不可接受的软件编写和分发方式！

当您使用`new.py`或`foo.py`开始创建一个新的程序时，这将生成的帮助信息是：

```
$ ./foo.py -h
usage: foo.py [-h] [-a str] [-i int] [-f FILE] [-o] str

Rock the Casbah

positional arguments:
  str                   A positional argument

optional arguments:
  -h, --help            show this help message and exit
  -a str, --arg str     A named string argument (default: )
  -i int, --int int     A named integer argument (default: 0)
  -f FILE, --file FILE  A readable file (default: None)
  -o, --on              A boolean flag (default: False)
```

不需要写一行代码，您就有

+   一个可执行的 Python 程序

+   各种命令行参数

+   一个标准且有用的帮助信息

这是您程序的“把手”，您不需要写一行代码就能得到它！

## 摘要

+   位置参数通常是必需参数。如果您有两个或更多代表不同概念的参数，最好将它们设置为命名选项。

+   可选参数可以命名，例如`--file` `fox.txt`，其中`fox.txt`是`--file`选项的值。建议您始终为选项定义一个默认值。

+   `argparse`可以强制执行许多参数类型，包括像`int`和`float`这样的数字，甚至是文件。

+   像这样的`--help`标志没有关联的值。如果存在，它们通常被认为是`True`；如果不存在，则是`False`。

+   `-h`和`--help`标志是为`argparse`保留的。如果您使用`argparse`，您的程序将自动对这些标志做出响应，显示用法说明。

* * *

1 我总是想象那个会为每个输入都输入“放屁”的孩子。
