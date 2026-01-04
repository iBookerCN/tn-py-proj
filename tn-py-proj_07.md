# 6 单词计数：读取文件和 STDIN，迭代列表，格式化字符串

“我喜欢计数！”

--Count von Count

| 计数事物是一个令人惊讶的重要编程技能。也许你正在尝试找出每个季度卖出了多少披萨，或者你在一组文档中看到某些单词的次数。通常我们在计算机处理的数据以文件的形式到来，所以在本章中，我们将进一步探讨读取文件和操作字符串。 | ![图片](img/6-unnumb-1.png) |
| --- | --- |

我们将编写一个 Python 版本的备受推崇的`wc`（“单词计数”）程序。我们的程序将命名为 wc.py，它将计算每个输入参数中找到的行数、单词数和字节数。计数结果将显示在宽度为八个字符的列中，并跟随着文件名。例如，以下是 wc.py 应该为单个文件打印的内容：

```
$ ./wc.py ../inputs/scarlet.txt
    7035   68061  396320 ../inputs/scarlet.txt
```

当计算多个文件时，将会有一个额外的“总计”行，汇总每一列：

```
$ ./wc.py ../inputs/const.txt ../inputs/sonnet-29.txt
     865    7620   44841 ../inputs/const.txt
      17     118     661 ../inputs/sonnet-29.txt
     882    7738   45502 total
```

也可能没有参数，在这种情况下，我们将从标准输入读取，通常写作`STDIN`。我们在第五章中提到`STDOUT`时，将其用作文件句柄。`STDIN`是`STDOUT`的补充——它是命令行上读取输入的“标准”位置。当我们的程序没有提供任何位置参数时，它将从`sys.stdin`读取。

`STDIN`和`STDOUT`是许多命令行程序识别的常见文件句柄。我们可以将一个程序的`STDOUT`链接到另一个程序的`STDIN`，以创建临时程序。例如，`cat`程序会将文件内容打印到`STDOUT`。我们可以使用管道操作符（`|`）将输出作为输入通过`STDIN`传递到我们的程序中：

```
$ cat ../inputs/fox.txt | ./wc.py
       1       9      45 <stdin>
```

另一个选项是使用`<`操作符从文件重定向输入：

```
$ ./wc.py < ../inputs/fox.txt
       1       9      45 <stdin>
```

最实用的命令行工具之一是`grep`，它可以在文件中找到文本模式。例如，如果我们想在输入目录中的所有文件中找到包含单词“scarlet”的所有行文本，我们可以使用以下命令：

```
$ grep scarlet ../inputs/*.txt
```

在命令行中，星号（`*`）是一个通配符，可以匹配任何内容，所以`*.txt`将匹配任何以“`.txt`”结尾的文件。如果你运行前面的命令，你会看到相当多的输出。

要计算`grep`找到的行数，我们可以将那个输出通过以下方式管道输入到我们的 wc.py 程序中：

```
$ grep scarlet ../inputs/*.txt | ./wc.py
     108    1192    9201 <stdin>
```

我们可以验证这和`wc`找到的结果是否一致：

```
$ grep scarlet ../inputs/*.txt | wc
     108    1192    9201
```

在本章中，你将

+   学习如何处理零个或多个位置参数

+   验证输入文件

+   从文件或从标准输入读取

+   使用多级`for`循环

+   将文件拆分为行、单词和字节

+   使用计数变量

+   格式化字符串输出

## 6.1 编写 wc.py

让我们开始吧！在 06_wc 目录下创建一个名为 wc.py 的程序，并修改参数，直到它使用`-h`或`--help`标志运行时打印以下用法：

```
$ ./wc.py -h
usage: wc.py [-h] [FILE [FILE ...]]

Emulate wc (word count)

positional arguments:
  FILE        Input file(s) (default: [<_io.TextIOWrapper name='<stdin>'
              mode='r' encoding='UTF-8'>])

optional arguments:
  -h, --help  show this help message and exit
```

如果程序遇到一个不存在的文件，它应该打印一条错误消息并退出，退出码不为零：

```
$ ./wc.py blargh
usage: wc.py [-h] [FILE [FILE ...]]
wc.py: error: argument FILE: can't open 'blargh': \
[Errno 2] No such file or directory: 'blargh'
```

图 6.1 是一个字符串图，将帮助你思考程序应该如何工作。

### 6.1.1 定义文件输入

让我们谈谈如何使用 `argparse` 定义程序的参数。此程序接受 *零个或多个* 位置参数，不接受其他任何参数。记住，你永远不需要定义 `-h` 或 `--help` 参数，因为 `argparse` 会自动处理这些。

在第三章中，我们使用 `nargs='+'` 来表示野餐的一个或多个项目。这里我们想使用 `nargs='*'` 来表示 *零个*。如果没有参数，默认值将是 `None`。对于这个程序，如果没有参数，我们将读取 `STDIN`。

![图片](img/6-1.png)

图 6.1 一个字符串图，显示 wc.py 将读取一个或多个文件输入或可能 `STDIN`，并将生成每个输入中包含的单词、行和字节的摘要。

`nargs` 的所有可能值列在表 6.1 中。

表 6.1 `nargs` 的可能值

| 符号 | 含义 |
| --- | --- |
| ? | 零个或一个 |
| * | 零个或多个 |
| + | 一个或多个 |

任何提供给我们的程序 *必须是可以读取的文件*。在第五章中，你学习了如何使用 `os.path.isfile()` 测试输入参数是否为文件。输入可以是纯文本或文件名，因此你必须自己检查这一点。

在这个程序中，输入参数必须是可以读取的文本文件，因此我们可以使用 `type=argparse.FileType('rt')` 定义我们的参数。这意味着 `argparse` 会承担所有验证用户输入并产生有用错误信息的工作。如果用户提供了有效的输入，`argparse` 将提供一个 *打开的文件句柄列表*。总的来说，这将为我们节省很多时间。（请务必查阅附录中的 A.4.6 节关于文件参数的内容。）

在第五章中，我们使用 `sys.stdout` 将内容写入 `STDOUT`。在这里从 `STDIN` 读取，我们将使用 Python 的 `sys.stdin` 文件句柄。与 `sys.stdout` 类似，`sys.stdin` 文件句柄不需要 `open()`，它始终存在并可读取。

因为我们使用 `nargs='*'` 来定义我们的参数，所以结果将始终是一个 `list`。为了将 `sys.stdin` 设置为 `default` 值，我们应该将其放在一个 `list` 中，如下所示：

```
parser.add_argument('file',
                    metavar='FILE',
                    nargs='*',                       ①
                    type=argparse.FileType('rt'),    ②
                    default=[sys.stdin],             ③
                    help='Input file(s)')
```

① 零个或多个此参数

② 如果提供了参数，它们必须是可读的文本文件。这些文件将由 argparse 打开，并作为文件句柄提供。

③ 默认值将是一个包含 `sys.stdin` 的列表，它类似于打开的文件句柄到 `STDIN`。我们不需要打开它。

### 6.1.2 列表迭代

你的程序最终将得到一个需要处理的 `file handle` 列表。在第四章中，我们使用 `for` 循环遍历输入文本中的字符。这里我们可以使用 `for` 循环遍历 `args.file` 输入，这些将是打开的文件句柄：

```
for fh in args.file:
    # read each file
```

你可以为在`for`循环中使用的变量取任何名字，但我认为给它一个语义上有意义的名字非常重要。在这里，变量名`fh`让我想起这是一个打开的文件句柄。你在第五章中看到了如何手动`open()`和`read()`一个文件。在这里`fh`已经打开，所以我们可以直接用它来读取内容。

读取文件有许多方法。`fh.read()`方法会一次性给你文件的*全部内容*。如果文件很大——如果它超过了你机器上的可用内存——你的程序将会崩溃。我建议，相反，你在`fh`上使用另一个`for`循环。Python 会理解这意味着你希望逐行读取文件句柄。

```
for fh in args.file: # ONE LOOP!
    for line in fh:  # TWO LOOPS!
        # process the line
```

这是有两层`for`循环，每一层对应一个文件句柄，然后是每个文件句柄中的每一行。一个循环！两个循环！我喜欢计数！

### 6.1.3 你在计数什么

每个文件的输出将是行数、单词数和字节数（如字符和空白），每个都在宽度为八个字符的字段中打印，然后是一个空格，然后是文件名，这可以通过`fh.name`获得。

让我们看看我的系统上标准`wc`程序的输出。注意，当它只带一个参数运行时，它只会为那个文件产生计数：

```
$ wc fox.txt
       1       9      45 fox.txt
```

fox.txt 文件足够短，以至于你可以手动验证它确实包含 1 行，9 个单词，和 45 个字节，这包括所有字符、空格和尾随换行符（见图 6.2）。

![](img/6-2.png)

图 6.2 fox.txt 文件包含 1 行文本，9 个单词，总共 45 个字节。

当运行多个文件时，标准`wc`程序也会显示一个“总计”行：

```
$ wc fox.txt sonnet-29.txt
       1       9      45 fox.txt
      17     118     669 sonnet-29.txt
      18     127     714 total
```

我们将模拟这个程序的行为。对于每个文件，你需要创建变量来保存行数、单词数和字节数。例如，如果你使用我建议的`for line in fh`循环，你需要有一个像`num_lines`这样的变量，在每次迭代中增加。

也就是说，在你的代码中，你需要设置一个变量为`0`，然后，在`for`循环内部，让它每次增加`1`。在 Python 中，这种做法通常是通过使用`+=`运算符将右侧的值添加到左侧的变量上（如图 6.3 所示）：

```
num_lines = 0
for line in fh:
    num_lines += 1
```

![](img/6-3.png)

图 6.3 `+=`运算符将右侧的值添加到左侧的变量上。

你还需要计算单词和字节数，所以你需要类似的`num_words`和`num_bytes`变量。

要获取单词，我们将使用`str.split()`方法将每一行按空格分割。然后你可以使用结果列表的长度作为单词的数量。对于字节数，你可以使用`len()`（长度）函数对`line`进行操作，并将结果添加到`num_bytes`变量中。

注意，在空格处分割文本实际上并不会产生“单词”，因为它不会将标点符号（如逗号和句号）与字母分开，但对于这个程序来说已经足够接近了。在第十五章中，我们将探讨如何使用正则表达式来区分看起来像单词的字符串和其他不是单词的字符串。

### 6.1.4 格式化你的结果

这是第一个需要以特定方式格式化输出的练习。不要尝试手动处理这部分内容——那样只会导致混乱。相反，你需要学习`str.format()`方法的魔法。`help`没有多少文档，所以我建议你阅读 PEP 3101 关于高级字符串格式化（[www.python.org/dev/peps/pep-3101/](http://www.python.org/dev/peps/pep-3101/))）。

`str.format()`方法使用包含花括号（`{}`）的模板来创建用于传递的值的占位符。例如，我们可以这样打印`math.pi`的原始值：

```
>>> import math
>>> 'Pi is {}'.format(math.pi)
'Pi is 3.141592653589793'
```

你可以在冒号（`:`）之后添加格式化指令来指定你想要显示的值的方式。如果你熟悉 C 类型语言中的`printf()`，这个想法是相同的。例如，我可以通过指定`0.02f`来打印带有两个小数位的`math.pi`：

```
>>> 'Pi is {:0.02f}'.format(math.pi)
'Pi is 3.14'
```

在前面的例子中，冒号（`:`）引入了格式化选项，而`0.02f`描述了两位小数的精度。

你还可以使用 f-string 方法，其中变量位于冒号之前：

```
>>> f'Pi is {math.pi:0.02f}'
'Pi is 3.14'
```

在本章的练习中，你需要使用格式化选项`{:8}`来将每一行、单词和字符对齐到列中。`8`描述了字段的宽度。文本通常是左对齐的，如下所示：

```
>>> '{:8}'.format('hello')
'hello   '
```

但当你格式化数值时，文本将右对齐：

```
>>> '{:8}'.format(123)
'     123'
```

你需要在最后一列和文件名之间放置一个空格，你可以在`fh.name`中找到这个文件名。

这里有一些提示：

+   从 new.py 开始，删除所有非位置参数。

+   使用`nargs='*'`来表示`file`参数的零个或多个位置参数。

+   尝试一次通过一个测试。创建程序，正确设置帮助信息，然后关注第一个测试，然后是下一个，依此类推。

+   将你的版本的结果与系统上安装的`wc`进行比较。请注意，并非每个系统都有相同的`wc`版本，因此结果可能会有所不同。

在阅读解决方案之前，现在是时候自己动手写了。恐惧是心灵的杀手。你可以做到这一点。

## 6.2 解决方案

这里是满足测试的一种方法。记住，如果你以不同的方式编写，只要它是正确的并且你理解你的代码，那就没问题！

```
#!/usr/bin/env python3
"""Emulate wc (word count)"""

import argparse
import sys

# --------------------------------------------------
def get_args():
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Emulate wc (word count)',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file',
                        metavar='FILE',
                        nargs='*',
                        default=[sys.stdin],                             ①
                        type=argparse.FileType('rt'),                    ②
                        help='Input file(s)')

    return parser.parse_args()

# --------------------------------------------------
def main():
    """Make a jazz noise here"""

    args = get_args()

    total_lines, total_bytes, total_words = 0, 0, 0                      ③
    for fh in args.file:                                                 ④
        num_lines, num_words, num_bytes = 0, 0, 0                        ⑤
        for line in fh:                                                  ⑥
            num_lines += 1                                               ⑦
            num_bytes += len(line)                                       ⑧
            num_words += len(line.split())                               ⑨

        total_lines += num_lines                                         ⑩
        total_bytes += num_bytes
        total_words += num_words
        print(f'{num_lines:8}{num_words:8}{num_bytes:8} {fh.name}')      ⑪

    if len(args.file) > 1:                                               ⑫
        print(f'{total_lines:8}{total_words:8}{total_bytes:8} total')    ⑬

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① 如果你将默认值设置为包含 sys.stdin 的列表，你就已经处理了 STDIN 选项。

② 如果用户提供了任何参数，argparse 将检查它们是否是有效的文件输入。如果有问题，argparse 将停止程序执行并向用户显示错误信息。

③ 这些是“总计”行的变量，如果需要的话。

④ 遍历 arg.file 输入列表。我使用变量 fh 来提醒自己这些是打开的文件句柄，甚至是 STDIN。

⑤ 初始化变量以计算仅此文件的行数、单词数和字节数。

⑥ 遍历文件句柄的每一行。

⑦ 对于每一行，行数增加 1。

⑧ 字节数增加的量是行长。

⑨ 要获取单词数，我们可以调用 line.split()来在空白处拆分行。该列表的长度被添加到单词计数中。

⑩ 将此文件的行数、单词数和字节数的计数全部添加到总计计数的变量中。

⑪ 使用{:8}选项打印此文件的计数，以打印宽度为 8 个字符的字段，后跟一个空格，然后是文件名。

⑫ 检查我们是否有超过 1 个输入。

⑬ 打印“总计”行。

## 6.3 讨论

这个程序相当简短，看起来相当简单，但并不容易。让我们分解程序中的主要思想。

### 6.3.1 定义参数

这个练习的一个目的是熟悉`argparse`及其可以为你节省的麻烦。关键是定义`file`参数。我们使用`type=argparse.FileType('rt')`来表示提供的任何参数必须是可读文本文件。我们使用`nargs='*'`来表示零个或多个参数，并将`default`设置为包含`sys.stdin`的列表。这意味着我们知道`argparse`将始终给我们一个包含一个或多个打开文件句柄的列表。

这实际上是在一个小空间中打包了相当多的逻辑，并且验证输入、生成错误消息和处理默认值的大部分工作都是为我们完成的！

### 6.3.2 使用 for 循环读取文件

`argparse`为`args.file`返回的值将是一个包含*打开文件句柄*的`list`。我们可以在 REPL 中创建这样的列表来模拟我们从`args.file`得到的：

```
>>> files = [open('../inputs/fox.txt')]
```

在我们使用`for`循环遍历它们之前，我们需要设置三个变量来跟踪*总计*行数、单词数和字符数。我们可以在三行不同的地方定义它们：

```
>>> total_lines = 0
>>> total_words = 0
>>> total_bytes = 0
```

或者我们可以像下面这样在单行中声明：

```
>>> total_lines, total_words, total_bytes = 0, 0, 0
```

技术上，我们在右侧通过在三个零之间放置逗号来创建一个`tuple`，然后将它们“解包”到左侧的三个变量中。我会在稍后更多地讨论元组。

在每个文件句柄的`for`循环内部，我们初始化三个额外的变量来保存特定文件的行数、字符数和单词数计数。然后我们可以使用另一个`for`循环来迭代文件句柄（`fh`）中的每一行。对于`lines`，我们可以在每次通过`for`循环时添加`1`。对于`bytes`，我们可以将行的长度（`len(line)`）添加到跟踪“字符”数量（这些可能是可打印字符或空白字符，因此最容易称它们为“字节”）。最后，对于`words`，我们可以使用`line.split()`在空白处拆分行以创建“单词”的列表。这不是计算实际单词的完美方法，但足够接近。我们可以使用`len()`函数在列表上操作，以将值添加到`words`变量中。

`for`循环在到达文件末尾时结束。接下来，我们可以使用`print()`输出计数和文件名，在打印模板中使用`{:8}`占位符来指示 8 个字符宽的文本字段：

```
>>> for fh in files:
...     lines, words, bytes = 0, 0, 0
...     for line in fh:
...         lines += 1
...         bytes += len(line)
...         words += len(line.split())
...     print(f'{lines:8}{words:8}{bytes:8} {fh.name}')
...     total_lines += lines
...     total_bytes += bytes
...     total_words += words
...
       1       9      45 ../inputs/fox.txt
```

注意，前面的`print()`调用与第二个`for`循环对齐，因此它将在我们迭代完`fh`中的行之后运行。我选择使用 f-string 方法以 8 个字符宽的间隔打印`lines`、`words`和`bytes`，然后是一个空格，然后是文件的`fh.name`。

打印后，我们可以将计数添加到“总计”变量中，以保持累计总和。

![图片](img/6-unnumb-2.png)

最后，如果文件参数的数量大于 1，我们需要打印总计：

```
if len(args.file) > 1:
    print(f'{total_lines:8}{total_words:8}{total_bytes:8} total')
```

## 6.4 进一步学习

+   默认情况下，`wc`会打印所有列，就像我们的程序一样，但它也会接受标志来打印`-c`表示字符数，`-l`表示行数，`-w`表示单词数。当出现这些标志中的任何一个时，只显示指定标志的列，因此`wc.py` `-wc`将只显示单词和字符的列。为这些选项添加短和长标志，以便程序的行为与`wc`完全一致。

+   编写自己的其他系统工具实现，例如`cat`（将文件内容打印到`STDOUT`），`head`（打印文件的**前 n**行），`tail`（打印文件的**最后 n**行），以及`tac`（以相反顺序打印文件的行）。

## 摘要

+   `argparse`的`nargs`（参数数量）选项允许你验证用户提供的参数数量。星号（`'*'`）表示零个或多个，而`'+'`表示一个或多个。

+   如果你使用`type=argparse.FileType('rt')`定义了一个参数，`argparse`将验证用户是否提供了一个可读的文本文件，并将该值作为打开的文件句柄在代码中提供。

+   你可以通过使用`sys.stdin`和`sys.stdout`从标准输入/输出文件句柄中读取和写入。

+   你可以嵌套`for`循环来处理多级处理。

+   `str.split()`方法会在空格处拆分字符串。

+   `len()`函数可以用于字符串和列表。对于列表，它将告诉你列表包含的元素数量。

+   `str.format()` 和 Python 的 f-strings 都支持 `printf` 风格的格式化选项，以便您控制值的显示方式。
