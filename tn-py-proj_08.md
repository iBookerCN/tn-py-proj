# 7 Gashlycrumb：在字典中查找项目

在本章中，我们将查找用户提供的字母开头的文本行。文本将来自默认的 Edward Gorey 的《The Gashlycrumb Tinies》，这是一本描述孩子们以各种可怕方式死亡的书。例如，图 7.1 显示“N 是 Neville，他因厌倦而死。”

![图片](img/7-1.png)

表 7.1 N 是 Neville，他因厌倦而死。

我们的 gashlycrumb.py 程序将接受一个或多个字母作为位置参数，并从可选的输入文件中查找以该字母开头的文本行。我们将以不区分大小写的方式查找字母。

输入文件将为每个字母提供一个单独的行值：

```
$ head -2 gashlycrumb.txt
A is for Amy who fell down the stairs.
B is for Basil assaulted by bears.
```

当我们的不幸用户运行这个程序时，他们会看到以下内容：

```
$ ./gashlycrumb.py e f
E is for Ernest who choked on a peach.
F is for Fanny sucked dry by a leech.
```

在这个练习中，你将

+   接受一个或多个我们称之为 `letter` 的位置参数。

+   接受一个可选的 `--file` 参数，它必须是一个可读的文本文件。默认值将是 `'gashlycrumb.txt'`（提供）。

+   读取文件，找到每行的第一个字母，并构建一个将字母与文本行关联的数据结构。（我们只会使用每行以单个唯一字母开头的文件。这个程序在其他任何文本格式中都会失败。）

+   对于用户提供的每个 `letter`，如果存在，则打印该 `letter` 的文本行，或者如果没有，则打印一条消息。

+   学习如何“美化打印”一个数据结构。

你可以从几个之前的程序中借鉴：

| 从第二章你知道如何获取一段文本的第一个字母。从第四章你知道如何构建一个字典并查找值。从第六章你知道如何接受一个文件输入参数并逐行读取。 | ![图片](img/7-unnumb-1.png) |
| --- | --- |

现在你将把这些技能结合起来，背诵一些令人毛骨悚然的诗歌！

## 7.1 编写 gashlycrumb.py

在你开始编写之前，我鼓励你运行 07_gashlycrumb 目录中的测试，使用 `make test` 或 `pytest -xv test.py`。第一个测试应该失败：

```
test.py::test_exists FAILED
```

这只是一个提醒，你需要做的第一件事是创建一个名为 gashlycrumb.py 的文件。你可以按你喜欢的方式做，比如在 07_gashlycrumb 目录中运行 `new.py gashlycrumb.py`，通过复制模板/template.py 文件，或者从头开始创建一个新文件。再次运行你的测试，你应该通过第一个测试，如果你的程序产生了用法声明，可能还会通过第二个测试。

接下来，让我们明确一下参数。修改你的程序在 `get_args()` 函数中的参数，以便在没有任何参数或使用 `-h` 或 `--help` 标志运行程序时产生以下用法声明：

```
$ ./gashlycrumb.py -h
usage: gashlycrumb.py [-h] [-f FILE] letter [letter ...]

Gashlycrumb

positional arguments:
  letter                Letter(s)                                ①

optional arguments:
  -h, --help            show this help message and exit          ②
  -f FILE, --file FILE  Input file (default: gashlycrumb.txt)    ③
```

① `letter` 是一个必需的位置参数，接受一个或多个值。

② `-h` 和 `--help` 参数是由 argparse 自动创建的。

③ `-f` 或 `--file` 参数是一个具有默认值 `gashlycrumb.txt` 的选项。

图 7.2 显示了程序将如何工作的字符串图。

![图片](img/7-2.png)

表 7.2 我们的程序将接受一些字母（s）和可能一个文件。然后它将查找以给定字母（s）开头的文件行。

在`main()`函数中，首先回显每个`letter`参数：

```
def main():
    args = get_args()
    for letter in args.letter:
        print(letter)
```

尝试运行它以确保它工作：

```
$ ./gashlycrumb.py a b
a
b
```

接下来，使用`for`循环逐行读取文件：

```
def main():
    args = get_args()
    for letter in args.letter:
        print(letter)

    for line in args.file:
        print(line, end='')
```

注意，我在`print()`中使用`end=''`，这样它就不会打印文件中每行已经附加的换行符：

尝试运行它以确保您能够读取输入文件：

```
$ ./gashlycrumb.py a b | head -4
a
b
A is for Amy who fell down the stairs.
B is for Basil assaulted by bears.
```

也使用 alternate.txt 文件：

```
$ ./gashlycrumb.py a b --file alternate.txt | head -4
a
b
A is for Alfred, poisoned to death.
B is for Bertrand, consumed by meth.
```

如果程序提供了一个不存在的`--file`参数，它应该带错误消息退出。注意，如果您在`get_args()`中声明参数时使用`type=argparse.FileType('rt')`，就像我们在上一章中做的那样，这个错误应该由`argparse`自动生成：

```
$ ./gashlycrumb.py -f blargh b
usage: gashlycrumb.py [-h] [-f FILE] letter [letter ...]
gashlycrumb.py: error: argument -f/--file: can't open 'blargh': \
[Errno 2] No such file or directory: 'blargh'
```

现在考虑如何使用每行的第一个字母在`dict`中创建一个条目。使用`print()`查看您的字典。弄清楚如何检查给定的`letter`是否*在*（眨眼，眨眼，暗示，暗示）您的字典中。

| 如果程序接收到一个在输入文件行首字符列表中不存在的值（在搜索时不区分大小写），应打印一条消息： | ![图片](img/7-unnumb-2.png) |
| --- | --- |

```
$ ./gashlycrumb.py 3
I do not know "3".
$ ./gashlycrumb.py CH
I do not know "CH".
```

如果给定的`letter`在字典中，打印其值（见图 7.3）：

```
$ ./gashlycrumb.py a
A is for Amy who fell down the stairs.
$ ./gashlycrumb.py z
Z is for Zillah who drank too much gin.
```

![图片](img/7-3.png)

表 7.3 我们需要创建一个字典，其中每行的第一个字母是键，行本身是值。

运行测试套件以确保您的程序满足所有要求。仔细阅读错误并修复您的程序。

这里有一些提示：

+   从 new.py 开始，删除除了位置`letter`和可选的`--file`参数之外的所有内容。

+   使用`type=argparse.FileType('rt')`来验证`--file`参数。

+   使用`nargs='+'`来定义位置参数`letter`，使其需要一个或多个值。

+   字典是一种将像字母“A”这样的值与像“A is for Amy who fell down the stairs.”这样的短语关联的自然数据结构。创建一个新的空`dict`。

+   一旦您有一个打开的文件句柄，您可以使用`for`循环逐行读取文件。

+   每行文本都是一个字符串。您如何获取字符串的第一个字符？

+   使用第一个字符作为键和行本身作为值在字典中创建一个条目。

+   遍历每个`letter`参数。您如何检查给定的值是否在字典中？

在您编写自己的版本之前不要跳到解决方案！如果您偷看，您将遭受可怕的死亡：被小猫踩踏。

## 7.2 解决方案

我真的希望您看了戈雷为其书籍创作的艺术作品。现在让我们谈谈如何从文件输入构建字典：

```
#!/usr/bin/env python3
"""Lookup tables"""

import argparse

# --------------------------------------------------
def get_args():
    """get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Gashlycrumb',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('letter',
                        help='Letter(s)',
                        metavar='letter',
                        nargs='+',                         ①
                        type=str)

    parser.add_argument('-f',
                        '--file',
                        help='Input file',
                        metavar='FILE',
                        type=argparse.FileType('rt'),      ②
                        default='gashlycrumb.txt')

    return parser.parse_args()

# --------------------------------------------------
def main():
    """Make a jazz noise here"""

    args = get_args()

    lookup = {}                                            ③
    for line in args.file:                                 ④
        lookup[line[0].upper()] = line.rstrip()            ⑤

    for letter in args.letter:                             ⑥
        if letter.upper() in lookup:                       ⑦
            print(lookup[letter.upper()])                  ⑧
        else:
            print(f'I do not know "{letter}".')            ⑨

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

①名为 letter 的位置参数使用 nargs='+'来指示需要一个或多个值。

② 由于`type=argparse.FileType('rt')`，可选的--file 参数必须是一个可读的文件。默认值是 gashlycrumb.txt，我知道它存在。

③ 创建一个空字典来存储查找表。

④ 遍历`args.file`中的每一行，这将是一个打开的文件句柄。

⑤ 将行的第一个字符转换为大写，用作查找表的键，并将值设置为右侧移除空白字符的行。

⑥ 使用`for`循环遍历`args.letter`中的每个字母。

⑦ 使用`letter.upper()`来忽略大小写，检查字母是否在查找字典中。

⑧ 如果是，打印出查找表中该字母的文本行。

⑨ 否则，打印一条消息说该字母是未知的。

## 7.3 讨论部分

小猫的可怕爪子伤害得厉害吗？让我们谈谈我是如何解决这个问题。记住，我的只是许多可能的解决方案之一。

### 7.3.1 处理参数

我更喜欢在`get_args()`函数中处理解析和验证命令行参数的逻辑。特别是`argparse`可以很好地验证繁琐的事情，例如确保一个参数是一个现有且可读的文本文件，这就是为什么我使用`type=argparse.FileType('rt')`来处理这个参数。如果用户没有提供有效的参数，`argparse`将抛出一个错误，打印一条有用的消息以及简短的用法说明，并以错误代码退出。

当我到达`args` `=` `get_args()`这一行时，我知道我有一个或多个“字母”参数，以及一个有效的、打开的文件句柄在`args.file`槽中。在 REPL 中，我可以用`open`来获取文件句柄，我通常喜欢将其称为`fh`。出于版权目的，我将使用我的备用文本：

```
>>> fh = open('alternate.txt')
```

### 7.3.2 读取输入文件

我们想使用一个字典，其中键是每行的第一个字母，值是行本身。这意味着我们需要首先创建一个新的空字典，无论是使用`dict()`函数还是将变量设置为空花括号集合（`{}`）。让我们称这个变量为`lookup`：

```
>>> lookup = {}
```

我们可以使用一个`for`循环来读取文本的每一行。从第二章的 Crow’s Nest 程序中，你知道我们可以使用`line[0].upper()`来获取`line`的第一个字母并将其转换为大写。我们可以用这个作为`lookup`的键。

每一行的文本都以换行符结束，我想移除它。`str.rstrip()`方法将从`line`的右侧移除空白字符（"rstrip" = *right strip*）。这将是我`lookup`的值：

```
for line in fh:
    lookup[line[0].upper()] = line.rstrip()
```

让我们看看结果`lookup`字典。我们可以从程序中`print()`它或在 REPL 中输入`lookup`，但它将很难阅读。我鼓励你试试看。

幸运的是，有一个叫做`pprint`的可爱模块可以“美化打印”数据结构。以下是如何从`pprint`模块导入`pprint()`函数并使用别名`pp`：

```
>>> from pprint import pprint as pp
```

图 7.4 展示了这是如何工作的。

![](img/7-4.png)

表 7.4 我们可以指定从模块中导入的确切函数，甚至给函数一个别名。

现在让我们来看看 `lookup` 表：

```
>>> pp(lookup)
{'A': 'A is for Alfred, poisoned to death.',
 'B': 'B is for Bertrand, consumed by meth.',
 'C': 'C is for Cornell, who ate some glass.',
 'D': 'D is for Donald, who died from gas.',
 'E': 'E is for Edward, hanged by the neck.',
 'F': 'F is for Freddy, crushed in a wreck.',
 'G': 'G is for Geoffrey, who slit his wrist.',
 'H': "H is for Henry, who's neck got a twist.",
 'I': 'I is for Ingrid, who tripped down a stair.',
 'J': 'J is for Jered, who fell off a chair,',
 'K': 'K is for Kevin, bit by a snake.',
 'L': 'L is for Lauryl, impaled on a stake.',
 'M': 'M is for Moira, hit by a brick.',
 'N': 'N is for Norbert, who swallowed a stick.',
 'O': 'O is for Orville, who fell in a canyon,',
 'P': 'P is for Paul, strangled by his banyan,',
 'Q': 'Q is for Quintanna, flayed in the night,',
 'R': 'R is for Robert, who died of spite,',
 'S': 'S is for Susan, stung by a jelly,',
 'T': 'T is for Terrange, kicked in the belly,',
 'U': "U is for Uma, who's life was vanquished,",
 'V': 'V is for Victor, consumed by anguish,',
 'W': "W is for Walter, who's socks were too long,",
 'X': 'X is for Xavier, stuck through with a prong,',
 'Y': 'Y is for Yoeman, too fat by a piece,',
 'Z': 'Z is for Zora, smothered by a fleece.'}
```

嘿，这看起来像是一个方便的数据结构。为我们欢呼！当你试图编写和理解程序时，请不要低估使用大量 `print()` 调用的价值，以及当你需要查看复杂数据结构时使用 `pprint()` 函数的价值。

### 7.3.3 使用字典推导式

在第四章中，你看到了你可以使用列表推导式通过在 `[]` 内放置 `for` 循环来构建列表。如果我们把括号改为花括号 `{}`，我们就可以创建一个字典推导式：

```
>>> fh = open('gashlycrumb.txt')
>>> lookup = { line[0].upper(): line.rstrip() for line in fh }
```

在图 7.5 中看看我们如何将 `for` 循环的三行代码重组成一行代码。

![图片](img/7-5.png)

表 7.5 我们用来构建字典的 `for` 循环可以用字典推导式来写。

如果你再次打印 `lookup` 表，你应该看到之前相同的输出。写一行代码而不是三行代码可能看起来像是在炫耀，但紧凑、惯用的代码确实很有意义。代码越多，出错的机会就越多，所以我通常尽量编写尽可能简单的代码（但不要过于简单）。

### 7.3.4 字典查找

| 现在我有一个 `lookup` 表，我可以询问某个值是否在键中。我知道字母是大写的，而且由于用户可能会给我一个小写的字母，我使用 `letter.upper()` 来仅比较这种情况： | ![图片](img/7-unnumb-3.png) |
| --- | --- |

```
>>> letter = 'a'
>>> letter.upper() in lookup
True
>>> lookup[letter.upper()]
'A is for Amy who fell down the stairs.'
```

如果找到了字母，我可以打印该字母的文本行；否则，我可以打印一条消息，说明我不知道那个字母：

```
>>> letter = '4'
>>> if letter.upper() in lookup:
...     print(lookup[letter.upper()])
... else:
...     print('I do not know "{}".'.format(letter))
...
I do not know "4".
```

使用 `dict.get()` 方法可以更简洁地写这个：

```
def main():
    args = get_args()
    lookup = {line[0].upper(): line.rstrip() for line in args.file}

    for letter in args.letter:
        print(lookup.get(letter.upper(), f'I do not know "{letter}".'))   ①
```

① `lookup.get()` 将返回 `letter.upper()` 对应的值，或者在我们的查找中找不到值的警告。

## 7.4 进一步学习

+   编写一个电话簿程序，该程序读取文件并从你朋友的姓名和他们的电子邮件或电话号码创建一个字典。

+   创建一个程序，使用字典来计算你在文档中看到每个单词的次数。

+   编写一个交互式版本的程序，该程序直接从用户那里获取输入。使用 `while` `True` 设置无限循环，并继续使用 `input()` 函数来获取用户的下一个 `letter`：

    ```
    $ ./gashlycrumb_interactive.py
        Please provide a letter [! to quit]: t
        T is for Titus who flew into bits.
        Please provide a letter [! to quit]: 7
        I do not know "7".
        Please provide a letter [! to quit]: !
        Bye
    ```

+   编写交互式程序很有趣，但你是如何测试它们的呢？在第十七章中，我会向你展示一种这样做的方法。

## 概述

+   字典推导式是一种在单行 `for` 循环中构建字典的方法。

+   使用 `argparse.FileType` 定义文件输入参数可以节省你时间和代码。

+   Python 的 `pprint` 模块用于格式化打印复杂的数据结构。
