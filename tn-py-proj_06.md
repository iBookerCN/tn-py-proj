# 5 Howler：处理文件和标准输出

| 在《哈利·波特》故事中，“Howler”是一种通过猫头鹰送至霍格沃茨的恶毒信件。它会自己撕裂，对着收件人喊出刺耳的信息，然后燃烧。在这个练习中，我们将编写一个程序，将文本转换成一个相当温和的 Howler 版本，通过将所有字母转换为大写。我们将处理的文本将作为单个位置参数给出。 | ![图片 5-unnumb-1.png] |
| --- | --- |

例如，如果我们的程序接收到输入，“你怎么敢偷那辆车！”它应该尖叫回“你怎么敢偷那辆车！”记住，命令行上的空格分隔参数，因此多个单词需要用引号括起来才能被视为一个参数：

|

```
$ ./howler.py 'How dare you steal that car!'
HOW DARE YOU STEAL THAT CAR!
```

程序的参数也可能指定一个文件，在这种情况下，我们需要读取文件作为输入：

```
$ ./howler.py ../inputs/fox.txt
THE QUICK BROWN FOX JUMPS OVER THE LAZY DOG.
```

| ![图片 5-unnumb-2.png] |
| --- |

| 我们的程序还将接受一个 `-o` 或 `--outfile` 选项，指定一个输出文件，输出文本应写入该文件。在这种情况下，命令行上不会打印任何内容：

```
$ ./howler.py -o out.txt 'How dare you steal that car!'
```

| ![图片 5-unnumb-3.png] |
| --- |

现在应该有一个名为 out.txt 的文件，其中包含以下输出：

```
$ cat out.txt
HOW DARE YOU STEAL THAT CAR!
```

在这个练习中，你将学习到

+   从命令行或文件接受文本输入

+   将字符串转换为大写

+   将输出打印到命令行或需要创建的文件

+   使纯文本表现得像文件句柄

## 5.1 读取文件

| 这是我们的第一个涉及读取文件的练习。程序的参数将是某些文本，这些文本可能指定一个输入文件，在这种情况下，您将打开并读取该文件。如果文本不是文件名，您将使用文本本身。 | ![图片 5-unnumb-4.png] |
| --- | --- |

内置的 `os`（操作系统）模块有一个用于检测字符串是否为文件名的方法。要使用它，您必须导入 `os` 模块。例如，您的系统可能没有名为“blargh”的文件：

```
>>> import os
>>> os.path.isfile('blargh')
False
```

`os` 模块包含大量有用的子模块和函数。请参阅 [`docs.python.org/3/library/os.html`](https://docs.python.org/3/library/os.html) 的文档或使用 REPL 中的 `help(os)`。

例如，`os.path.basename()` 和 `os.path.dirname()` 可以分别从路径中返回文件名或目录（见图 5.1）：

```
>>> file = '/var/lib/db.txt'
>>> os.path.dirname(file)
'/var/lib'
>>> os.path.basename(file)
'db.txt'
```

![图片 5-1](img/5-1.png)

图 5.1 `os` 模块包含一些方便的函数，如 `os.path.dirname()` 和 `os.path.basename()`，用于获取文件路径的部分。

在 GitHub 源代码仓库的最高级别中，有一个名为“inputs”的目录，其中包含我们将用于许多练习的几个文件。这里我将使用一个名为 inputs/fox.txt 的文件。请注意，为了使此操作生效，您需要位于仓库的主目录中。

```
>>> file = 'inputs/fox.txt'
>>> os.path.isfile(file)
True
```

一旦你确定参数是文件名，你必须`open()`它来`read()`它。`open()`的返回值是一个*文件句柄*。我通常将这个变量命名为`fh`，以提醒我它是一个文件句柄。如果我有多个打开的文件句柄，比如输入和输出句柄，我可能将它们命名为`in_fh`和`out_fh`。

```
>>> fh = open(file)
```

注意：根据 PEP 8（[www.python.org/dev/peps/pep-0008/#function-and-variable-names](http://www.python.org/dev/peps/pep-0008/#function-and-variable-names)），函数和变量“名称应该是小写，必要时用下划线分隔单词以提高可读性。”

如果你尝试`open()`一个不存在的文件，你会得到一个异常。这是不安全的代码：

```
>>> file = 'blargh'
>>> open(file)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
FileNotFoundError: [Errno 2] No such file or directory: 'blargh'
```

总是检查文件是否存在！

```
>>> file = 'inputs/fox.txt'
>>> if os.path.isfile(file):
...     fh = open(file)
```

我们将使用`fh.read()`方法来获取文件的内容。把文件想象成一个番茄罐可能会有所帮助。文件名，如“inputs/fox.txt”，是罐子的标签，这与*内容*不同。要获取里面的文本（或“番茄”），我们需要*打开*罐子。

看看图 5.2：

1.  文件句柄（`fh`）是我们用来获取文件内容的一种机制。要获取番茄，我们需要打开罐子。

1.  `fh.read()`方法返回`file`内的内容。打开罐头后，我们可以获取内容。

1.  一旦文件句柄被读取，就没有什么剩余了。

![](img/5-2.png)

图 5.2 文件有点像番茄罐。我们必须先打开它，这样我们才能读取它，之后文件句柄就耗尽了。

注意：你可以使用`fh.seek(0)`将文件句柄重置到开始位置，如果你真的想再次读取它。

让我们看看`fh`的类型：

```
>>> type(fh)
<class '_io.TextIOWrapper'>
```

在计算机术语中，“io”代表“输入/输出”。`fh`对象是处理 I/O 操作的东西。你可以使用`help(fh)`（使用变量的名称本身）来阅读关于`class` `TextIOWrapper`的文档。

你将非常频繁使用的两种方法是`read()`和`write()`。现在，我们关注`read()`。让我们看看它给我们带来了什么：

```
>>> fh.read()
'The quick brown fox jumps over the lazy dog.\n'
```

| 请帮我把那一行再执行一次。你看到了什么？

```
>>> fh.read()
''
```

文件句柄与`str`这样的东西不同。一旦你读取了文件句柄，它就是空的。它就像把番茄从罐头倒出来一样。现在罐子是空的，你不能再次倒空它。| ![](img/5-unnumb-5.png)  |

我们实际上可以通过将那些方法链接在一起，将`open()`和`fh.read()`压缩成一行代码。`open()`方法返回一个文件句柄，可以用于`fh.read()`的调用（见图 5.3）。运行这个：

```
>>> open(file).read()
'The quick brown fox jumps over the lazy dog.\n'
```

![](img/5-3.png)

图 5.3  `open()`函数返回一个文件句柄，因此我们可以将其链接到`read()`的调用。

现在再次运行它：

```
>>> open(file).read()
'The quick brown fox jumps over the lazy dog.\n'
```

每次你`open()`文件时，你都会得到一个全新的文件句柄来`read()`。

如果我们想保留内容，我们需要将它们复制到一个变量中。

```
>>> text = open(file).read()
>>> text
'The quick brown fox jumps over the lazy dog.\n'
```

结果的`type()`是`str`：

```
>>> type(text)
<class 'str'>
```

如果你愿意，可以将任何`str`方法链接到末尾。例如，你可能想删除尾随的换行符。`str.rstrip()`方法将从字符串的**右侧**删除任何空白字符（包括换行符）（见图 5.4）。

```
>>> text = open(file).read().rstrip()
>>> text
'The quick brown fox jumps over the lazy dog.'
```

![](img/5-4.png)

图 5.4 `open()`方法返回一个文件句柄，我们可以将其与`read()`方法链式调用，`read()`返回一个字符串，然后我们再链式调用`str.rstrip()`。

| 一旦你有了输入文本——无论它来自命令行还是来自文件——你需要将其转换为大写。`str.upper()`方法可能是你想要的。 | ![](img/5-unnumb-6.png)  |
| --- | --- |

## 5.2 写入文件

程序的输出应该出现在命令行上或写入文件中。命令行输出也称为**标准输出**或`STDOUT`。（它是**标准**或正常**输出**发生的地方。）现在让我们看看如何将输出写入文件。

我们仍然需要打开一个文件句柄，但我们必须使用可选的第二个参数字符串`'w'`来指示 Python 以**写入**模式打开它。其他模式包括表 5.1 中列出的`'r'`用于**读取**（默认）和`'a'`用于**追加**。

表 5.1 文件写入模式

| 模式 | 含义 |
| --- | --- |
| `w` | 写入 |
| `r` | 读取 |
| `a` | 追加 |

你还可以描述内容的类型，是`'t'`用于**文本**（默认）还是`'b'`用于**二进制**，如表 5.2 中所示。

表 5.2 文件内容模式

| 模式 | 含义 |
| --- | --- |
| `t` | 文本 |
| `b` | 字节 |

| 你可以将这两个表中的值组合起来，例如使用`'rb'`来**读取**一个**二进制**文件或使用`'at'`来**追加**到一个**文本**文件。在这里，我们将使用`'wt'`来**写入**一个**文本**文件。我将我的变量命名为`out_fh`以提醒我这是一个输出文件句柄：

```
>>> out_fh = open('out.txt', 'wt')
```

| ![](img/5-unnumb-7.png)  |
| --- |

如果文件不存在，它将被创建。如果文件已存在，它将被**覆盖**，这意味着所有之前的数据都将丢失！如果你不希望现有的文件丢失，你可以使用你之前看到的`os.path.isfile()`函数首先检查文件是否存在，并可能使用“追加”模式的`open()`。对于这个练习，我们将使用`'wt'`模式来写入文本。

你可以使用文件句柄的`write()`方法将文本放入文件。与`print()`函数会追加一个换行符（`\n`）除非你指示它不要这样做不同，`write()`方法**不会**添加换行符，所以你必须显式地添加一个。

如果你使用 REPL 中的`out_fh.write()`方法，你会看到它返回写入的字节数。在这里，每个字符，包括换行符（`\n`），都是一个字节：

```
>>> out_fh.write('this is some text\n')
18
```

你可以检查这是否正确：

```
>>> len('this is some text\n')
18
```

大多数代码通常会忽略这个返回值；也就是说，我们通常不会费心将结果捕获到变量中或检查我们是否得到了非零返回。如果`write()`失败，通常意味着你的系统存在一些更大的问题。

你也可以使用带有可选 `file` 参数的 `print()` 函数。注意，我没有在 `print()` 中包含换行符，因为它会自动添加一个。这种方法返回 `None`：

```
>>> print('this is some more text', file=out_fh)
```

当你完成向文件句柄写入后，你应该调用 `out_fh.close()`，这样 Python 就可以清理文件并释放与之相关的内存。此方法也返回 `None`：

```
>>> out_fh.close()
```

让我们检查我们打印到 out.txt 文件中的文本行是否已经写入，通过打开文件并读取它。注意，换行符在这里表示为 `\n`。我们需要 `print()` 这个字符串，以便它创建一个实际的换行：

```
>>> open('out.txt').read()
'this is some text\nthis is some more text\n'
```

当我们在打开的文件句柄上 `print()` 时，文本将被追加到之前写入的数据。不过，看看这段代码：

```
>>> print("I am what I am an' I'm not ashamed.", file=open('hagrid.txt', 'wt'))
```

如果你运行那行代码两次，名为 hagrid.txt 的文件将包含一行还是两行？让我们来看看：

```
>>> open('hagrid.txt').read()
"I am what I am an' I'm not ashamed\n"
```

只一次！为什么是那样？记住，每次调用 `open()` 都会给我们一个新的文件句柄，所以调用 `open()` 两次会导致新的文件句柄。每次运行这段代码，文件都会以 *写入* 模式重新打开，并且现有数据会被 *覆盖*。为了避免混淆，我建议你编写更接近以下这样的代码：

```
fh = open('hagrid.txt', 'wt')
fh.write("I am what I am an' I'm not ashamed.\n")
fh.close()
```

## 5.3 编写 howler.py

你需要在 05_howler 目录下创建一个名为 howler.py 的程序。你可以使用新的.py 程序，复制 template.py，或者以你喜欢的任何方式开始。图 5.5 是一个字符串图，展示了程序的整体概述和一些示例输入和输出。

![图片](img/5-5.png)

图 5.5 一个字符串图，展示了我们的 howler.py 程序将接受字符串或文件作为输入，以及可能的输出文件名。

当不带参数运行时，它应该打印一条简短的用法信息：

```
$ ./howler.py
usage: howler.py [-h] [-o str] text
howler.py: error: the following arguments are required: text
```

当运行 `-h` 或 `--help` 时，程序应该打印一条较长的用法说明：

```
$ ./howler.py -h
usage: howler.py [-h] [-o str] text

Howler (upper-cases input)

positional arguments:
  text                   Input string or file

optional arguments:
  -h, --help            show this help message and exit
  -o str, --outfile str
                        Output filename (default: )
```

如果参数是一个普通字符串，它应该将那个字符串转换为大写：

```
$ ./howler.py 'How dare you steal that car!'
HOW DARE YOU STEAL THAT CAR!
```

如果参数是文件名，它应该将文件的 *内容* 转换为大写：

```
$ ./howler.py ../inputs/fox.txt
THE QUICK BROWN FOX JUMPS OVER THE LAZY DOG.
```

如果提供了 `--outfile` 文件名，则应将大写文本写入指定的文件，并且不应将任何内容打印到 `STDOUT`：

```
$ ./howler.py -o out.txt ../inputs/fox.txt
$ cat out.txt
THE QUICK BROWN FOX JUMPS OVER THE LAZY DOG.
```

这里有一些提示：

+   从 new.py 开始，修改 `get_args()` 部分，直到你的用法说明与上面的一致。

+   运行测试套件，并尝试通过只处理命令行上的文本并打印到 `STDOUT` 的第一个测试。

+   下一个测试是看看你是否能将输出写入指定的文件。找出如何做到这一点。

+   下一个测试是读取文件输入。不要试图一次性通过所有测试！

+   存在一个始终存在的特殊文件句柄，称为“标准输出”（通常 `STDOUT`）。如果你 `print()` 时没有提供 `file` 参数，它默认为 `sys.stdout`。你需要 `import` `sys` 来使用它。

确保你真的尝试编写程序并通过所有测试，然后再阅读解决方案。如果你卡住了，也许可以制作一批 Polyjuice Potion（一种虚构的魔法药水），让你的朋友们感到惊讶。

## 5.4 解决方案

这是一个通过测试的解决方案。它相当简短，因为 Python 允许我们非常简洁地表达一些真正强大的想法。

```
#!/usr/bin/env python3
"""Howler"""

import argparse
import os
import sys

# --------------------------------------------------
def get_args():
    """get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Howler (upper-case input)',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('text',                                          ①
                        metavar='text',
                        type=str,
                        help='Input string or file')

    parser.add_argument('-o',                                            ②
                        '--outfile',
                        help='Output filename',
                        metavar='str',
                        type=str,
                        default='')

    args = parser.parse_args()                                           ③

    if os.path.isfile(args.text):                                        ④
        args.text = open(args.text).read().rstrip()                      ⑤

    return args                                                          ⑥

# --------------------------------------------------
def main():
    """Make a jazz noise here"""

    args = get_args()                                                   ⑦
    out_fh = open(args.outfile, 'wt') if args.outfile else sys.stdout   ⑧
    out_fh.write(args.text.upper() + '\n')                              ⑨
    out_fh.close()                                                      ⑩

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① 文本参数是一个字符串，可能是文件名。

② `--outfile` 选项也是一个字符串，命名一个文件。

③ 将命令行参数解析到变量 `args` 中，以便我们可以手动检查文本参数。

④ 检查 `args.text` 是否是现有文件的名称。

⑤ 如果是，用读取文件的结果覆盖 `args.text` 的值。

⑥ 将参数返回给调用者。

⑦ 调用 `get_args()` 来获取程序的参数。

⑧ 使用 if 表达式选择 `sys.stdout` 或新打开的文件句柄来写入输出。

⑨ 使用打开的文件句柄将输出转换为大写并写入。

⑩ 关闭文件句柄。

## 5.5 讨论

你这次进展如何？我希望你没有再次偷偷溜进斯内普教授的办公室。你真的不希望有更多的周六留校。

### 5.5.1 定义参数

`get_args()` 函数，一如既往地首先出现。在这里，我定义了两个参数。第一个是一个位置参数 `text`。由于它可能或可能不是文件名，我所知道的就是它将是一个字符串。

```
parser.add_argument('text',
                    metavar='text',
                    type=str,
                    help='Input string or file')
```

注意：如果你定义了多个位置参数，它们之间的顺序 *相对位置* 是重要的。你定义的第一个位置参数将处理提供的第一个位置参数。然而，在选项和标志之前或之后定义位置参数并不重要。你可以按任何顺序声明它们。

另一个参数是一个选项，所以我给它取了一个简短的名称 `-o` 和一个长名称 `--outfile`。尽管所有参数的默认 `type` 都是 `str`，但我喜欢明确地声明这一点。默认值是空字符串。我同样可以使用特殊的 `None` 类型，它也是默认值，但我更倾向于使用一个定义明确的参数，比如空字符串。

```
parser.add_argument('-o',
                    '--outfile',
                    help='Output filename',
                    metavar='str',
                    type=str,
                    default='')
```

### 5.5.2 从文件或命令行读取输入

这是一个表面上简单的程序，展示了文件输入和输出的几个非常重要的元素。`text` 输入可能是一个普通字符串，也可能是一个文件名。这种模式将在本书中反复出现：

```
if os.path.isfile(args.text):
    args.text = open(args.text).read().rstrip()
```

`os.path.isfile()` 函数会告诉我 `text` 中是否存在具有指定名称的文件。如果返回 `True`，我可以安全地 `open(file)` 来获取文件句柄，该句柄有一个名为 `read` 的方法，它将返回文件的所有内容。

警告：你应该意识到 `fh.read()` 将返回整个文件作为一个单独的字符串。你的计算机必须具有比文件大小更多的可用内存。对于本书中的所有程序，由于文件很小，你将安全无虞。在我的日常工作日，我经常处理吉字节大小的文件，如果不调用 `fh.read()`，我的程序甚至整个系统可能会崩溃，因为我将超出我的可用内存。

`open(file).read()`的结果是一个`str`，它有一个名为`str.rstrip()`的方法，将返回一个字符串副本，其右侧的任何空白都被移除（见图 5.6）。我这样做是为了使输入文本看起来相同，无论它来自文件还是直接来自命令行。当你直接在命令行上提供输入文本时，你必须按 Enter 键来终止命令。那个 Enter 是一个换行符，操作系统在将其传递给程序之前会自动将其移除。

![图片](img/5-6.png)

图 5.6 `open()`函数返回一个文件句柄（`fh`）。`fh.read()`函数返回一个`str`。`str.rstrip()`函数返回一个新的`str`，其右侧的空白已被移除。所有这些函数都可以链接在一起。

写出前面语句的较长方式会是

```
if os.path.isfile(text):
    fh = open(text)
    text = fh.read()
    text = text.rstrip()
    fh.close()
```

在我的版本中，我选择在`get_args()`函数内部处理这个问题。这是我第一次向你展示你可以在将参数传递给`main()`之前拦截和修改参数。我们将在后面的练习中多次使用这个想法。

我喜欢在`get_args()`内部完成所有验证用户参数的工作。我也可以在调用`get_args()`之后在`main()`中这样做，所以这完全是一个风格问题。

### 5.5.3 选择输出文件句柄

以下行决定了程序输出的位置：

```
out_fh = open(args.outfile, 'wt') if args.outfile else sys.stdout
```

`if`表达式将根据用户是否提供了该参数来打开`args.outfile`以写入文本（`wt`）；否则，它将使用`sys.stdout`，这是一个指向`STDOUT`的文件句柄。请注意，我不需要调用`open()`在`sys.stdout`上，因为它总是可用且已打开（见图 5.7）。

![图片](img/5-7.png)

图 5.7 `if`表达式简洁地处理了二选一的情况。在这里，我们希望输出文件句柄是打开 outfile 参数的结果（如果存在）；否则，它应该是`sys.stdout`。

### 5.5.4 打印输出

要获取大写文本，我可以使用`text.upper()`方法。然后我需要找到一种方法将其打印到输出文件句柄。我选择这样做：

```
out_fh.write(text.upper())
```

或者，你也可以这样做：

```
print(text.upper(), file=out_fh)
```

最后，我需要使用`out_fh.close()`关闭文件句柄。

### 5.5.5 低内存版本

在这个程序中，有一个可能严重的问题在等待着我们。在`get_args()`中，我们使用这一行将整个文件读入内存：

```
if os.path.isfile(args.text):
    args.text = open(args.text).read().rstrip()
```

我们也可以只打开文件：

```
if os.path.isfile(args.text):
    args.text = open(args.text)
```

之后我们可以逐行读取它：

```
for line in args.text:
    out_fh.write(line.upper())
```

然而，问题是如何处理当`text`参数实际上是文本而不是文件名时的情况。Python 中的`io`（输入-输出）模块有一种将文本表示为*流*的方法：

```
>>> import io                                ①
>>> text = io.StringIO('foo\nbar\nbaz\n')    ②
>>> for line in text:                        ③
...     print(line, end='')                  ④
...
foo
bar
baz
```

① 导入 io 模块。

② 使用`io.StringIO()`函数将给定的 str 值转换为我们可以像处理打开的文件句柄一样处理的东西。

③ 使用 for 循环遍历由换行符分隔的文本“行”。

④ 使用 end=''选项打印行，以避免出现两个换行符。

这是您第一次看到可以将常规字符串值视为类似文件句柄的值生成器。这对于测试需要读取输入文件的任何代码来说是一个特别有用的技术。您可以使用 `io.StringIO()` 的返回值作为“模拟”文件句柄，这样您的代码就不必读取“实际”文件，只需给定可以产生“行”文本的值。

要使这可行，我们可以改变处理 `args.text` 的方式，如下所示：

```
#!/usr/bin/env python3
"""Low-memory Howler"""

import argparse
import os
import io
import sys

# --------------------------------------------------
def get_args():
    """get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Howler (upper-cases input)',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('text',
                        metavar='text',
                        type=str,
                        help='Input string or file')

    parser.add_argument('-o',
                        '--outfile',
                        help='Output filename',
                        metavar='str',
                        type=str,
                        default='')

    args = parser.parse_args()

    if os.path.isfile(args.text):                         ①
        args.text = open(args.text)                       ②
    else:
        args.text = io.StringIO(args.text + '\n')         ③

    return args

# --------------------------------------------------
def main():
    """Make a jazz noise here"""

    args = get_args()
    out_fh = open(args.outfile, 'wt') if args.outfile else sys.stdout
    for line in args.text:                                ④
        out_fh.write(line.upper())                        ⑤
    out_fh.close()

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① 检查 `args.text` 是否是一个文件。

② 如果是，将 `args.text` 替换为通过打开文件创建的文件句柄。

③ 否则，将 `args.text` 替换为 `io.StringIO()` 的值，它将像打开的文件句柄一样操作。请注意，我们需要在文本中添加一个换行符，这样它看起来就像来自实际文件的输入行。

④ 逐行读取输入（无论是 `io.StringIO()` 还是文件句柄）。

⑤ 如前所述处理该行。

## 5.6 进一步

+   添加一个标志，将输入转换为小写。也许可以将其命名为 `--ee`，以纪念诗人 e e cummings，他喜欢写没有大写字母的诗。

+   修改程序以处理多个输入文件。将 `--outfile` 改为 `--outdir`，并将每个输入文件写入输出目录中的相同文件名。

## 摘要

|

+   要读取或写入文件，您必须首先 `open()` 它们。

+   `open()` 的默认模式是读取文件。

+   要写入文本文件，您必须使用 `'wt'` 作为 `open()` 的第二个参数。

+   文本是写入文件句柄的默认数据类型。您必须使用 `'b'` 标志来指示您想要写入二进制数据。

+   `os.path` 模块包含许多有用的函数，例如 `os.path.isfile()`，它将告诉您是否存在具有给定名称的文件。

+   `STDOUT`（标准输出）始终可以通过特殊的 `sys.stdout` 文件句柄获得，该句柄始终处于打开状态。

+   `print()` 函数接受一个可选的 `file` 参数，指定输出放置的位置。该参数必须是一个打开的文件句柄，例如 `sys.stdout`（默认）或 `open()` 的结果。

| ![图片](img/5-unnumb-8.png) |
| --- |
