# 12 勒索：随机大写文本

| 所有这些编写代码的辛勤工作让我感到烦躁。我准备好过上犯罪的生活了！我绑架了（猫绑架？）邻居的猫，我想给他们发送一份勒索信。在美好的旧日子里，我会从杂志上剪下字母，然后粘贴到一张纸上以拼写我的要求。这听起来像太多的工作。相反，我将编写一个名为 ransom.py 的 Python 程序，该程序将文本编码为随机大写的字母：

```
$ ./ransom.py 'give us 2 million dollars or the cat gets it!'
gIVe US 2 milLION DoLlArs or ThE cAt GEts It!
```

| ![](img/12-unnumb-1.png)  |
| --- |

如你所见，我的邪恶程序接受邪恶的输入文本作为位置参数。由于这个程序使用`random`模块，我想接受一个`-s`或`--seed`选项，这样我就可以复制邪恶的输出：

```
$ ./ransom.py --seed 3 'give us 2 million dollars or the cat gets it!'
giVE uS 2 MILlioN dolLaRS OR tHe cAt GETS It!
```

| 勇敢的位置参数可能指定一个邪恶的文件，在这种情况下，应该读取该文件以获取恶魔般的输入文本：

```
$ ./ransom.py --seed 2 ../inputs/fox.txt
the qUIck BROWN fOX JUmps ovEr ThE LAZY DOg.
```

| ![](img/12-unnumb-2.png)  |
| --- |

如果非法程序在没有参数的情况下运行，它应该打印一个简短的、令人讨厌的使用说明：

```
$ ./ransom.py
usage: ransom.py [-h] [-s int] text
ransom.py: error: the following arguments are required: text
```

如果邪恶程序以`-h`或`--help`标志运行，它应该打印一个更长、更邪恶的使用说明：

```
$ ./ransom.py -h
usage: ransom.py [-h] [-s int] text

Ransom Note

positional arguments:
  text                Input text or file

optional arguments:
  -h, --help          show this help message and exit
  -s int, --seed int  Random seed (default: None)
```

图 12.1 展示了一个有害的字符串图，用于可视化输入和输出。

![](img/12-1.png)

图 12.1 这个糟糕的程序将通过随机大写字母将输入文本转换为勒索信。

在本章中，你将

+   学习如何使用`random`模块来象征性地“抛硬币”以在两个选择之间做出决定

+   探索从现有字符串生成新字符串的方法，结合随机决策

+   研究循环、列表推导式和`map()`函数的相似性

## 12.1 编写 ransom.py

我建议从 new.py 开始，或者将 template/template.py 文件复制到 12_ransom 目录中创建 ransom.py。这个程序，就像之前的几个程序一样，接受一个必需的位置字符串`text`和一个可选的整数（默认`None`）作为`--seed`。同样，在之前的练习中，`text`参数可以指定一个文件名，该文件应被读取以获取`text`值。

要开始，请使用以下`main()`代码：

```
def main():
    args = get_args()          ①
    random.seed(args.seed)     ②
    print(args.text)           ③
```

① 获取处理过的命令行参数。

② 使用用户提供的值设置`random.seed()`。默认是`None`，这与没有设置相同。

③ 首先回显输入。

如果你运行这个程序，它应该回显命令行中的输入：

```
$ ./ransom.py 'your money or your life!'
your money or your life!
```

或者从输入文件中的文本：

```
$ ./ransom.py ../inputs/fox.txt
The quick brown fox jumps over the lazy dog.
```

编写程序时的重要事情是要采取小步骤。你应该在每次更改后运行你的程序，手动和通过测试来检查你是否在进步。

一旦这个功能正常工作，就是时候考虑如何随机大写这个糟糕的消息了。

### 12.1.1 修改文本

你之前已经看到你不能直接修改一个`str`值：

```
>>> text = 'your money or your life!'
>>> text[0] = 'Y'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'str' object does not support item assignment
```

那么我们如何随机改变一些字母的大小写呢？

我建议你与其考虑如何改变许多字母，不如考虑如何改变**一个**字母。也就是说，给定一个字母，你如何随机返回该字母的大写或小写版本？让我们创建一个模拟的`choose()`函数，它接受一个单个字符。现在，我们将让函数返回未更改的字符：

```
def choose(char):
    return char
```

这里有一个测试用例：

```
def test_choose():
    state = random.getstate()      ①
    random.seed(1)                 ②
    assert choose('a') == 'a'      ③
    assert choose('b') == 'b'
    assert choose('c') == 'C'
    assert choose('d') == 'd'
    random.setstate(state)         ④
```

① 随机模块的状态是程序的全局状态。我们在这里所做的任何更改都可能影响程序未知的部分，因此我们保存当前状态。

② 将随机种子设置为已知值。这是对我们程序的全局更改。对随机模块中函数的任何其他调用都将受到影响！

③ `choose()`函数接受一系列字母，我们使用`assert`语句来测试函数返回的值是否是预期的字母。

④ 将全局状态重置为原始值。

随机种子

你是否想过我是如何知道给定随机种子`choose()`的结果会是什么？好吧，我承认我写了这个函数，然后设置了种子，并用给定的输入运行了它。我把结果记录成了你看到的断言。在未来，这些结果应该仍然是相同的。如果它们不是，那么我可能改动了某些东西，可能破坏了我的程序。

### 12.1.2 抛硬币

| 我们需要在返回给定字符的大写或小写版本之间进行选择。这是一个**二进制**选择，意味着我们有两个选项，因此我们可以使用抛硬币的类比。正面或反面？或者，就我们的目的而言，0 或 1：

```
>>> import random
>>> random.choice([0, 1])
1
```

或者`True`或`False`，如果你更喜欢：

```
>>> random.choice([False, True])
True
```

| ![图片](img/12-unnumb-3.png) |
| --- |

考虑使用一个`if`表达式，当选择`0`或`False`选项时返回大写答案，否则返回小写版本。我的整个`choose()`函数就是这一行。

### 12.1.3 创建一个新的字符串

现在我们需要将我们的`choose()`函数应用到输入字符串中的每个字符上。我希望这开始感觉像是一种熟悉的策略。我鼓励你从模仿第八章中的第一个方法开始，在那里我们使用`for`循环遍历输入文本的每个字符，并将所有元音替换为单个元音。在这个程序中，我们可以遍历文本的字符，并将它们作为`choose()`函数的参数。结果将是一个新的转换字符的`list`（或`str`）。一旦你能通过`for`循环的测试，尝试将其重写为列表推导式，然后是`map()`。

现在开始吧！编写程序，通过测试。

## 12.2 解答

我们将探索许多处理输入文本中所有字符的方法。我们将从一个构建新列表的`for`循环开始，并希望说服你列表推导式是更好的方法。最后，我将向你展示如何使用`map()`创建一个非常简洁（甚至可能是优雅）的解决方案。

```
#!/usr/bin/env python3
"""Ransom note"""

import argparse
import os
import random

# --------------------------------------------------
def get_args():
    """get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Ransom Note',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('text', metavar='text', help='Input text or file')  ①

    parser.add_argument('-s',                                               ②
                        '--seed',
                        help='Random seed',
                        metavar='int',
                        type=int,
                        default=None)

    args = parser.parse_args()                                              ③

    if os.path.isfile(args.text):                                           ④
        args.text = open(args.text).read().rstrip()

    return args                                                             ⑤

# --------------------------------------------------
def main():
    """Make a jazz noise here"""

    args = get_args()
    text = args.text

    random.seed(args.seed)                                                  ⑥
    ransom = []                                                             ⑦
    for char in args.text:                                                  ⑧
        ransom.append(choose(char))                                         ⑨

    print(''.join(ransom))                                                  ⑩

# --------------------------------------------------
def choose(char):                                                           ⑪
    """Randomly choose an upper or lowercase letter to return"""

    return char.upper() if random.choice([0, 1]) else char.lower()          ⑫

# --------------------------------------------------
def test_choose():                                                          ⑬
    """Test choose"""

    state = random.getstate()                                               ⑭
    random.seed(1)                                                          ⑮
    assert choose('a') == 'a'                                               ⑯
    assert choose('b') == 'b'
    assert choose('c') == 'C'
    assert choose('d') == 'd'
    random.setstate(state)                                                  ⑰

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① 文本参数是一个位置字符串值。

② `--seed`选项是一个默认为`None`的整数。

③ 将命令行参数处理到`args`变量中。

④ 如果`args.text`是一个文件，则使用该文件的内容作为新的`args.text`值。

⑤ 将参数返回给调用者。

⑥ 将`random.seed()`设置为给定的`args.seed`值。默认值为`None`，这与未设置相同。这意味着如果没有给出种子值，程序将看起来是随机的，但如果我们提供了种子值，则可以进行测试。

⑦ 创建一个空列表来保存新的密文消息。

⑧ 使用`for`循环遍历`args.text`中的每个字符。

⑨ 将选定的字母追加到密文列表中。

⑩ 使用空字符串将密文列表连接起来，以创建一个新的字符串进行打印。

⑪ 定义一个函数，随机返回给定字符的大写或小写版本。

⑫ 使用`random.choice()`选择 0 或 1，在`if`表达式的布尔上下文中，分别评估为 False 或 True。

⑬ 定义一个`test_choose()`函数，该函数将由 Pytest 运行。该函数不接受任何参数。

⑭ 保存随机模块的当前状态。

⑮ 将`random.seed()`设置为已知值，以便进行测试。

⑯ 使用`assert`语句验证从`choose()`函数得到的预期结果是否与已知参数相符。

⑰ 重置随机模块的状态，以确保我们的更改不会影响程序的任何其他部分。

## 12.3 讨论部分

| 我喜欢这个问题，因为它有如此多的有趣解决方法。我知道，我知道，Python 喜欢有“一个明显的方法”来解决问题，但让我们探索一下，好吗？`get_args()`中没有我们之前没有看到过的内容，所以让我们跳过它。 | ![](img/12-unnumb-4.png)  |
| --- | --- |

### 12.3.1 遍历序列中的元素

假设我们有一个以下残酷的信息：

```
>>> text = '2 million dollars or the cat sleeps with the fishes!'
```

我想随机地将字母的大小写。正如问题早期描述中建议的那样，我们可以使用一个`for`循环来遍历每个字符。打印`text`的大写版本的一种方法是将每个字母的大写版本打印出来：

```
for char in text:
    print(char.upper(), end='')
```

| 这将给出“200 万美元，否则猫和鱼一起睡觉！”现在，我不再总是打印`char.upper()`，我可以随机选择`char.upper()`和`char.lower()`。为此，我将使用`random.choice()`在两个值（如`True`和`False`或`0`和`1`）之间进行选择：

```
>>> import random
>>> random.choice([True, False])
False
>>> random.choice([0, 1])
0
>>> random.choice(['blue', 'green'])
'blue'
```

| ![](img/12-unnumb-5.png)  |
| --- |

沿着第八章的第一个解决方案，我创建了一个新的`list`来保存密文消息，并添加了这些随机选择：

```
ransom = []
for char in text:
    if random.choice([False, True]):
        ransom.append(char.upper())
    else:
        ransom.append(char.lower())
```

然后我将新字符连接到空字符串上，以打印一个新的字符串：

```
print(''.join(ransom))
```

使用`if`表达式来选择是否取大写或小写字符，代码更少，如图 12.2 所示：

```
ransom = []
for char in text:
    ransom.append(char.upper() if random.choice([False, True]) else char.lower())
```

![](img/12-2.png)

图 12.2 使用`if`表达式可以更简洁地编写二进制 if/else 分支。

你不必使用实际的布尔值（`False`和`True`）。你可以用`0`和`1`来代替：

```
ransom = []
for char in text:
    ransom.append(char.upper() if random.choice([0, 1]) else char.lower())
```

当数字在布尔上下文中被评估时（也就是说，在 Python 期望看到布尔值的地方），`0` 被认为是 `False`，而其他所有数字都是 `True`。

### 12.3.2 编写一个选择字母的函数

`if` 表达式是一段可以放入函数中的代码。我发现它在 `ransom.append()` 中的可读性较差。

通过将其放入函数中，我可以给它一个描述性的名称，并为其编写测试：

```
def choose(char):
    """Randomly choose an upper or lowercase letter to return"""

    return char.upper() if random.choice([0, 1]) else char.lower()
```

现在，我可以运行 `test_choose()` 函数来测试我的函数是否按预期工作。这段代码的可读性要好得多：

```
ransom = []
for char in text:
    ransom.append(choose(char))
```

### 12.3.3 另一种写法：list.append()

12.2 节中的解决方案创建了一个空的 `list`，然后我将 `choose()` 的返回值 `list.append()` 到其中。另一种写法 `list.append()` 是使用 `+=` 运算符将右侧值（要添加的元素）添加到左侧（列表），如图 12.3 所示。

```
def main():
    args = get_args()
    random.seed(args.seed)

    ransom = []
    for char in args.text:
        ransom += choose(char)

    print(''.join(ransom))
```

![图片](img/12-3.png)

图 12.3 `+=` 运算符是另一种写法 `list.append()`.

这是将字符连接到字符串或将数字添加到另一个数字上的相同语法。

### 12.3.4 使用字符串而不是列表

前两种解决方案都需要将列表连接到空字符串上，以创建一个新的字符串进行打印。相反，我们可以从一个空字符串开始，逐个字符地使用 `+=` 运算符构建：

```
def main():
    args = get_args()
    random.seed(args.seed)

    ransom = ''
    for char in args.text:
        ransom += choose(char)

    print(ransom)
```

正如我们刚才提到的，`+=` 运算符是另一种向列表中添加元素的方法。Python 经常将字符串和列表互换使用，有时是隐式的，不管是有益还是有害。

### 12.3.5 使用列表推导式

之前的模式都是先初始化一个空的 `str` 或 `list`，然后通过 `for` 循环逐步构建。我想说服你，几乎总是最好使用列表推导式来表达，因为它的整个存在目的就是返回一个新的列表。我们可以将我们的三行代码压缩成一行：

```
def main():
    args = get_args()
    random.seed(args.seed)
    ransom = [choose(char) for char in args.text]
    print(''.join(ransom))
```

或者，你可以完全跳过创建 `ransom` 变量的步骤。一般来说，我只在需要多次使用变量或觉得它可以使我的代码更易读时才给它赋值：

```
def main():
    args = get_args()
    random.seed(args.seed)
    print(''.join([choose(char) for char in args.text]))
```

`for` 循环实际上是在遍历某个序列并产生 *副作用*，如打印值或处理文件中的行。如果你的目标是创建一个新的 `list`，那么列表推导式可能是最好的工具。任何本应放入 `for` 循环体中以处理元素的代码都最好放在一个带有测试的函数中。

### 12.3.6 使用 map() 函数

我之前提到过，`map()` 和列表推导式非常相似，尽管通常需要更少的输入。两种方法都是从一些可迭代对象中生成一个新的 `list`，如图 12.4 所示。在这种情况下，`map()` 返回的列表是通过将 `choose()` 函数应用于 `args.text` 的每个字符来创建的：

```
def main():
    args = get_args()
    random.seed(args.seed)
    ransom = map(choose, args.text)
    print(''.join(ransom))
```

![图片](img/12-4.png)

图 12.4 列表推导式的思想可以用 `map()` 更简洁地表达。

或者，再次，你可以省略 `ransom` 赋值，并直接使用 `map()` 返回的 `list`：

```
def main():
    args = get_args()
    random.seed(args.seed)
    print(''.join(map(choose, args.text)))
```

## 12.4 比较方法

花这么多时间解决一个本质上微不足道的问题似乎很愚蠢，但本书的一个目标就是探索 Python 中可用的各种思想。第 12.2 节中的第一个解决方案是一个非常命令式的解决方案，C 或 Java 程序员可能会编写。使用列表推导式的版本非常符合 Python 的风格——它就是“Pythonic”，正如 Pythonista 们所说的。`map()` 解决方案对来自纯函数式语言（如 Haskell）的人来说会非常熟悉。

所有这些方法都实现了相同的目标，但它们体现了不同的美学和编程范式。我首选的解决方案是最后一个，使用 `map()`，但你应该选择对你最有意义的方案。

MapReduce

2004 年，谷歌发布了一篇关于他们“MapReduce”算法的论文。在“map”阶段，对集合中的所有元素应用一些转换，例如需要索引以供搜索的互联网上的所有页面。这些操作可以并行进行，这意味着你可以使用多台机器分别处理页面，并且可以按任何顺序处理。然后，“reduce”阶段将所有处理过的元素重新组合在一起，可能将结果放入统一的数据库中。

在我们的 ransom.py 程序中，“map”部分为给定的字母选择了一个随机的案例，而“reduce”部分则是将这些比特重新组合成一个新的字符串。理论上，`map()` 可以利用多个处理器并行运行函数，而不是按顺序（如使用 `for` 循环）运行，这可能会缩短产生结果的时间。

Map/Reduce 的思想可以在许多地方找到，从索引互联网到我们的 ransom 程序。

对我来说，了解 MapReduce 就像学习一个新鸟的名字。我以前甚至没有注意到那只鸟，但一旦我知道了它的名字，我就到处都看到了。一旦你理解了这个模式，你将开始在很多地方看到它。

![](img/12-unnumb-6.png)

## 12.5 深入学习

编写一个 ransom.py 的版本，通过组合 ASCII 字符以其他方式表示字母，如下所示。请随意创造自己的替换。确保更新你的测试。

```
A   4      K   |<
B   |3     L   |_
C   (      M   |\/|
D   |)     N   |\|
E   3      P   |`
F   |=     S   5
G   (-     T   +
H   |-|    V   \/
I   1      W   \/\/
J   _|
```

## 摘要

|

+   每当你有很多东西要处理时，试着想想你将如何处理其中之一。

+   编写一个测试，帮助你想象你如何使用该函数处理一个项目。你将传递什么，你期望得到什么？

+   编写你的函数以通过测试。确保考虑你将如何处理好的和坏的数据输入。

+   要将你的函数应用于输入中的每个元素，请使用 `for` 循环、列表推导式或 `map()`。

| ![](img/12-unnumb-7.png)  |
| --- |
