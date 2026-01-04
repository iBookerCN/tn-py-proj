# 18 素数编码：使用 ASCII 值对文本进行数值编码

| 素数编码是一种通过将每个字符的数值相加来给单词分配一个数字的系统 ([`en.wikipedia.org/wiki/Gematria`](https://en.wikipedia.org/wiki/Gematria))。在标准编码 (*Mispar hechrechi*) 中，希伯来字母表中的每个字符都被分配一个从 1 到 400 的数值，但还有十几种其他方法用于计算字母的数值。为了编码一个单词，这些值会被相加。基督教圣经的启示录 13:18 说：“让有洞察力的人计算野兽的数目，因为这是人的数目，它的数目是 666。”一些学者认为这个数字是从代表尼禄·凯撒的名字和头衔的字符编码中得出的，并且它被用作一种不提名字就写关于罗马皇帝的方式。 | ![](img/18-unnumb-1.png)  |
| --- | --- |

我们将编写一个名为 gematria.py 的程序，该程序将通过对每个单词中的字符赋予相似的数值来对给定文本中的每个单词进行数值编码。我们可以以多种方式分配这些值。例如，我们可以从给“a”分配值 `1`，“b”分配值 `2` 等等开始。相反，我们将使用 ASCII 表 ([`en.wikipedia.org/wiki/ASCII`](https://en.wikipedia.org/wiki/ASCII)) 来为英语字母表中的字符推导出数值。对于非英语字符，我们可以考虑使用 Unicode 值，但这个练习将坚持使用 ASCII 字母。

输入文本可以输入到命令行中：

```
$ ./gematria.py 'foo bar baz'
324 309 317
```

或者它也可以在一个文件中：

```
$ ./gematria.py ../inputs/fox.txt
289 541 552 333 559 444 321 448 314
```

图 18.1 显示了一个程序应如何工作的字符串图。

![](img/18-1.png)

图 18.1 素数编码程序将接受输入文本并为每个单词生成一个数值编码。

在这个练习中，你将

+   了解 `ord()` 和 `chr()` 函数

+   探索字符在 ASCII 表中的组织方式

+   理解正则表达式中使用的字符范围

+   使用 `re.sub()` 函数

+   学习如何在不使用 `lambda` 的情况下编写 `map()` 

+   使用 `sum()` 函数并看看它与使用 `reduce()` 的关系

+   学习如何执行不区分大小写的字符串排序

## 18.1 编写 gematria.py

我总是会推荐你以某种方式开始你的程序，以避免需要输入所有样板文本。要么将模板/template.py 复制到 18_gematria/gematria.py，要么在 18_gematria 目录中使用 `new.py` `gematria.py` 创建一个起点。

修改程序，直到在没有参数或 `-h` 或 `--help` 标志时打印以下用法说明：

```
$ ./gematria.py -h
usage: gematria.py [-h] text

Gematria

positional arguments:
  text        Input text or file

optional arguments:
  -h, --help  show this help message and exit
```

如前所述，输入可以来自命令行或文件。我建议你复制第五章中使用的代码来处理这个问题，然后按照以下方式修改你的 `main()` 函数：

```
def main():
    args = get_args()
    print(args.text)
```

验证你的程序是否可以从命令行打印文本，

```
$ ./gematria.py 'Death smiles at us all, but all a man can do is smile back.'
Death smiles at us all, but all a man can do is smile back.
```

或者从文件中：

```
$ ./gematria.py ../inputs/spiders.txt
Don't worry, spiders,
I keep house
casually.
```

### 18.1.1 清理单词

让我们讨论单个单词的编码方式，因为它将影响我们在下一节中如何分割文本。为了确保我们只处理 ASCII 值，让我们删除任何不是大写或小写英文字母或阿拉伯数字 0-9 的东西。我们可以使用正则表达式 `[A-Za-z0-9]` 来定义这个字符类。

我们可以使用第十七章中使用的`re.findall()`函数来找到`word`中所有匹配这个类的字符。例如，我们应该在单词“Don’t”中找到除了撇号之外的所有内容（见图 18.2）：

```
>>> re.findall('[A-Za-z0-9]', "Don't")
['D', 'o', 'n', 't']
```

![](img/18-2.png)

图 18.2 这个字符类只匹配字母数字值。

如果我们在类内部将撇号（`^`）作为第一个字符，例如 `[^A-Za-z0-9]`，我们会发现任何不是这些字符的东西。现在我们预计只会匹配到撇号（见图 18.3）：

```
>>> import re
>>> re.findall('[^A-Za-z0-9]', "Don't")
["'"]
```

![](img/18-3.png)

图 18.3 破折号将找到字符类的补集，因此任何非字母数字字符。

我们可以使用`re.sub()`函数替换第二个类中的任何字符为空字符串。正如你在第十七章中学到的，这将替换模式的所有出现，除非我们使用`count=n`选项：

```
>>> word = re.sub('[^A-Za-z0-9]', '', "Don't")
>>> word
'Dont'
```

我们将想要使用这个操作来清理我们将要编码的每个单词，如图 18.4 所示。

![](img/18-4.png)

图 18.4 `re.sub()`函数将替换与模式匹配的任何文本为另一个值。

### 18.1.2 序列字符值和范围

我们将通过将每个字符转换为数值并将它们相加来编码字符串“Dont”，所以让我们首先弄清楚如何编码单个字符。

Python 有一个名为`ord()`的函数，它将字符转换为它的“序数值”。对于我们所使用的所有字母数字值，这将等于字符在 American Standard Code for Information Interchange（ASCII，发音为“as-kee”）表中的位置：

```
>>> ord('D')
68
>>> ord('o')
111
```

`chr()`函数与`ord()`函数相反，它将数字转换为字符：

```
>>> chr(68)
'D'
>>> chr(111)
'o'
```

下面的 ASCII 表。为了简单起见，我将索引 31 之前的值显示为“NA”（不可用）。

```
$ ./asciitbl.py
 0 NA      16 NA      32 SPACE   48 0       64 @       80 P       96 `      112 p
 1 NA      17 NA      33 !       49 1       65 A       81 Q       97 a      113 q
 2 NA      18 NA      34 "       50 2       66 B       82 R       98 b      114 r
 3 NA      19 NA      35 #       51 3       67 C       83 S       99 c      115 s
 4 NA      20 NA      36 $       52 4       68 D       84 T      100 d      116 t
 5 NA      21 NA      37 %       53 5       69 E       85 U      101 e      117 u
 6 NA      22 NA      38 &       54 6       70 F       86 V      102 f      118 v
 7 NA      23 NA      39 '       55 7       71 G       87 W      103 g      119 w
 8 NA      24 NA      40 (       56 8       72 H       88 X      104 h      120 x
 9 NA      25 NA      41 )       57 9       73 I       89 Y      105 i      121 y
10 NA      26 NA      42 *       58 :       74 J       90 Z      106 j      122 z
11 NA      27 NA      43 +       59 ;       75 K       91 [      107 k      123 {
12 NA      28 NA      44 ,       60 <       76 L       92 \      108 l      124 |
13 NA      29 NA      45 -       61 =       77 M       93 ]      109 m      125 }
14 NA      30 NA      46 .       62 >       78 N       94 ^      110 n      126 ~
15 NA      31 NA      47 /       63 ?       79 O       95 _      111 o      127 DEL
```

注意，我已经将 asciitbl.py 程序包含在源代码仓库的 18_gematria 目录中。

我们可以使用一个`for`循环遍历字符串中的所有字符：

```
>>> word = "Dont"
>>> for char in word:
...     print(char, ord(char))
...
D 68
o 111
n 110
t 116
```

注意，大写和小写字母有不同的`ord()`值。这是有道理的，因为它们是两个不同的字母：

```
>>> ord('D')
68
>>> ord('d')
100
```

我们可以通过找到它们的`ord()`值来迭代从“a”到“z”的值：

```
>>> [chr(n) for n in range(ord('a'), ord('z') + 1)]
['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm',
 'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z']
```

如前一个 ASCII 表所示，字母“a”到“z”是连续的。对于“A”到“Z”和“0”到“9”也是如此，这就是为什么我们可以使用 `[A-Za-z0-9]` 作为正则表达式。

注意，大写字母的序数值比小写字母版本低，这就是为什么你不能使用范围 `[a-Z]`。在 REPL 中尝试这个，并注意你得到的错误：

```
>>> re.findall('[a-Z]', word)
```

如果我在 REPL 中执行前面的函数，我看到的错误信息的最后一行是：

```
re.error: bad character range a-Z at position 1
```

然而，你可以使用范围 `[A-z]`：

```
>>> re.findall('[A-z]', word)
['D', 'o', 'n', 't']
```

但请注意，“Z” 和 “a” 并不连续：

```
>>> ord('Z'), ord('a')
(90, 97)
```

两者之间还有其他字符：

```
>>> [chr(n) for n in range(ord('Z') + 1, ord('a'))]
['[', '\\', ']', '^', '_', '`']
```

如果我们尝试将这个范围应用于所有可打印字符，你会发现它匹配了不是字母的字符：

```
>>> import string
>>> re.findall('[A-z]', string.printable)
['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm',
 'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z',
 'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M',
 'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z',
 '[', '\\', ']', '^', '_', '`']
```

| 这就是为什么指定我们想要的字符为三个单独的范围 `[A-Za-z0-9]` 是最安全的，你有时可能会听到它被读作“从 A 到 Z，从 a 到 z，从 0 到 9”，因为它假设你理解有两个“从 a 到 z”的范围是不同的，根据它们的案例。 | ![](img/18-unnumb-4.png)  |
| --- | --- |

### 18.1.3 求和与归约

让我们不断提醒自己我们的目标是什么：将单词中的所有字符转换，然后对这些值求和。有一个方便的 Python 函数叫做 `sum()`，它将添加一个数字列表：

```
>>> sum([1, 2, 3])
6
```

我们可以通过对每个字母调用 `ord()` 并将结果作为 `list` 传递给 `sum()` 来手动编码字符串 “Dont”：

```
>>> sum([ord('D'), ord('o'), ord('n'), ord('t')])
405
```

问题是如何将函数 `ord()` 应用到 `str` 中的所有字符上，并将一个 `list` 传递给 `sum()`。你现在已经看到这种模式很多次了。你首先会想到什么工具？我们总是可以从我们手头的 `for` 循环开始：

```
>>> word = 'Dont'
>>> vals = []
>>> for char in word:
...     vals.append(ord(char))
...
>>> vals
[68, 111, 110, 116]
```

你能看出如何使用列表推导式将其简化为单行吗？

```
>>> vals = [ord(char) for char in word]
>>> vals
[68, 111, 110, 116]
```

从那里，我们可以转向一个 `map()`：

```
>>> vals = map(lambda char: ord(char), word)
>>> list(vals)
[68, 111, 110, 116]
```

在这里，我想展示 `map()` 版本不需要 `lambda` 声明，因为 `ord()` 函数期望一个单一值，这正是它将从 `map()` 中获得的东西。这是一个更优雅的方式来写它：

```
>>> vals = map(ord, word)
>>> list(vals)
[68, 111, 110, 116]
```

在我看来，这是一段非常漂亮的代码！

现在，我们可以 `sum()` 它以得到 `word` 的最终值：

```
>>> sum(map(ord, word))
405
```

这是正确的：

```
>>> sum([68, 111, 110, 116])
405
```

### 18.1.4 使用 functools.reduce

如果 Python 有 `sum()` 函数，你可能会怀疑它也有一个 `product()` 函数来将数字列表相乘。然而，这并不是一个内置函数，但它确实代表了一个将值列表归约为一个值的常见想法。

`functools` 模块中的 `reduce()` 函数提供了一个通用的归约列表的方法。让我们查阅文档以了解如何使用它：

```
>>> from functools import reduce
>>> help(reduce)
reduce(...)
    reduce(function, sequence[, initial]) -> value

    Apply a function of two arguments cumulatively to the items of a sequence,
    from left to right, so as to reduce the sequence to a single value.
    For example, reduce(lambda x, y: x+y, [1, 2, 3, 4, 5]) calculates
    ((((1+2)+3)+4)+5).  If initial is present, it is placed before the items
    of the sequence in the calculation, and serves as a default when the
    sequence is empty.
```

这是一个需要另一个函数作为第一个参数的高阶函数，就像 `map()` 和 `filter()` 一样。文档告诉我们如何编写我们自己的 `sum()` 函数：

```
>>> reduce(lambda x, y: x + y, [1, 2, 3, 4, 5])
15
```

如果我们将 `+` 运算符改为 `*`，我们得到一个乘积：

```
>>> reduce(lambda x, y: x * y, [1, 2, 3, 4, 5])
120
```

这是你可能写这个函数的方式：

```
def product(vals):
    return reduce(lambda x, y: x * y, vals)
```

现在你可以调用它：

```
>>> product(range(1,6))
120
```

我们可以不用写自己的 `lambda`，而可以使用任何期望两个参数的函数。`operator.mul` 函数符合这个要求：

```
>>> import operator
>>> help(operator.mul)
mul(a, b, /)
    Same as a * b.
```

因此，这将更容易写：

```
def product(vals):
    return reduce(operator.mul, vals)
```

幸运的是，`math` 模块也包含一个 `prod()` 函数你可以使用：

```
>>> import math
>>> math.prod(range(1,6))
120
```

如果你仔细想想，`str.join()` 方法也将字符串列表归约为一个单一的 `str` 值。这是我们可以这样编写的：

```
def join(sep, vals):
    return reduce(lambda x, y: x + sep + y, vals)
```

我非常偏好调用这个 `join` 而不是 `str.join()` 函数的语法：

```
>>> join(', ', ['Hey', 'Nonny', 'Nonny'])
'Hey, Nonny, Nonny'
```

当你有一个 `list` 的值需要组合成单个值时，考虑使用 `reduce()` 函数。

### 18.1.5 编码单词

只为了计算字符的序数值之和就做了很多工作，但这不是很有趣吗？不过，让我们回到正题。

我们可以创建一个函数来封装将单词转换为从字符序数值之和派生的数值的想法。我称之为 `word2num()`，以下是我的测试：

```
def test_word2num():
    """Test word2num"""
    assert word2num("a") == "97"
    assert word2num("abc") == "294"
    assert word2num("ab'c") == "294"
    assert word2num("4a-b'c,") == "346"
```

注意，我的函数返回一个 `str` 值，而不是 `int`。这是因为我想使用 `str.join()` 函数，该函数只接受 `str` 值——所以 `'405'` 而不是 `405`：

```
>>> from gematria import word2num
>>> word2num("Don't")
'405'
```

总结一下，`word2num()` 函数接受一个单词，删除不需要的字符，将剩余字符转换为 `ord()` 值，并返回这些值的 `str` 表示之和。

### 18.1.6 拆分文本

测试期望你保持与原文相同的行断行，所以我建议你使用 `str.splitlines()`，就像在其他练习中一样。在第十五章和第十六章中，我们使用了不同的正则表达式将每一行拆分为“单词”，这个过程在处理自然语言处理 (NLP) 的程序中有时被称为“分词”。如果你编写了一个 `word2num()` 函数，并且它通过了我所提供的测试，那么你可以使用 `str.split()` 在空格处拆分行，因为该函数会忽略任何不是字符或数字的内容。当然，你也可以使用你喜欢的任何方式将行拆分为单词。

以下代码将保持行断行并重建文本。你能修改它以添加 `word2num()` 函数，使其打印出如图 18.5 所示的编码单词吗？

```
def main():
    args = get_args()
    for line in args.text.splitlines():
        for word in line.split():
            # what goes here?
            print(' '.join(line.split()))
```

![图 18-5](img/18-5.png)

图 18.5 文本中的每个单词都将被清理并编码成数字。

输出将为每个单词提供一个数字：

```
$ ./gematria.py ../inputs/fox.txt
289 541 552 333 559 444 321 448 314
```

是时候完成解决方案的编写了。务必使用测试！在另一边见。

## 18.2 解决方案

我确实喜欢密码学和编码消息的想法，而这个程序（某种程度上）正在加密输入文本，尽管这种方式不能被逆转。但思考其他可能处理文本并将其转换成其他值的方法仍然很有趣。

```
#!/usr/bin/env python3
"""Gematria"""

import argparse
import os
import re

# --------------------------------------------------
def get_args():
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Gematria',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('text', metavar='text', help='Input text or file') ①

    args = parser.parse_args()                                             ②

    if os.path.isfile(args.text):                                          ③
        args.text = open(args.text).read().rstrip()                        ④

    return args                                                            ⑤

# --------------------------------------------------
def main():
    """Make a jazz noise here"""

    args = get_args()                                                      ⑥

    for line in args.text.splitlines():                                    ⑦
        print(' '.join(map(word2num, line.split())))                       ⑧

# --------------------------------------------------
def word2num(word):                                                        ⑨
    """Sum the ordinal values of all the characters"""

    return str(sum(map(ord, re.sub('[^A-Za-z0-9]', '', word))))            ⑩

# --------------------------------------------------
def test_word2num():                                                       ⑪
    """Test word2num"""

    assert word2num("a") == "97"
    assert word2num("abc") == "294"
    assert word2num("ab'c") == "294"
    assert word2num("4a-b'c,") == "346"

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① 文本参数可能是一个文件名。

② 获取解析的命令行参数。

③ 检查文本参数是否是现有文件。

④ 用文件内容覆盖 args.text。

⑤ 返回参数。

⑥ 获取解析的参数。

⑦ 在 args.text 上使用换行符拆分以保留行断行。

⑧ 在空格处拆分行，将结果通过 word2num() 函数映射，然后使用空格连接该结果。

⑨ 定义一个将单词转换为数字的函数。

⑩ 使用 re.sub() 删除任何非字母数字字符。将结果字符串通过 ord() 函数映射，计算字符的序数值之和，并返回该和的字符串表示。

⑪ 定义一个测试 word2num() 函数的函数。

## 18.3 讨论部分

我相信你已经理解了 `get_args()`，因为我们已经多次使用这段代码。让我们跳转到 `word2num()` 函数。

### 18.3.1 编写 word2num()

我可以像这样编写函数：

```
def word2num(word):
    vals = []                                         ①
    for char in re.sub('[^A-Za-z0-9]', '', word):     ②
        vals.append(ord(char))                        ③

    return str(sum(vals))                             ④
```

① 初始化一个空列表来存储序数值。

② 遍历 `re.sub()` 返回的所有字符。

③ 将字符转换为序数值并将其追加到值列表中。

④ 求和这些值并返回一个字符串表示形式。

这比我所写的单行代码多了四行。我至少更愿意使用列表推导式，它将三行代码压缩成一行：

```
def word2num(word):
    vals = [ord(char) for char in re.sub('[^A-Za-z0-9]', '', word)]
    return str(sum(vals))
```

虽然可以将其写在一行中，但有人可能会说可读性会受到影响：

```
def word2num(word):
    return str(sum([ord(char) for char in re.sub('[^A-Za-z0-9]', '', word)]))
```

我仍然认为 `map()` 版本是最易读和简洁的：

```
def word2num(word):
    return str(sum(map(ord, re.sub('[^A-Za-z0-9]', '', word))))
```

图 18.6 展示了三种方法之间的关系。

![](img/18-6.png)

图 18.6 展示了 `for` 循环、列表推导式和 `map()` 之间的关系。

图 18.7 将帮助你看到字符串“Don’t”通过 `map()` 版本的数据流动。

1.  `re.sub()` 函数将替换掉字符集中不存在的任何字符，将其替换为空字符串。这将把像“Don’t”这样的单词变成“Dont”（没有撇号）。

1.  `map()` 将给定的函数 `ord()` 应用到序列的每个元素上。在这里，“序列”是一个 `str`，所以它将使用单词中的每个字符。

1.  `map()` 的结果是一个新的 `list`，其中“Dont”中的每个字符都被 `ord()` 函数处理。

1.  `ord()` 函数调用的结果将是一个 `int` 值的 `list`，每个字母对应一个。

1.  `sum()` 函数通过将它们相加将数字列表减少到单个值。

1.  我们函数的最终值需要是一个 `str`，所以我们使用 `str()` 函数将 `sum()` 的返回值转换为数字的字符串表示形式。

![](img/18-7.png)

图 18.7 展示了函数运算顺序的表示。

### 18.3.2 排序

这个练习的重点不是 `ord()` 和 `chr()` 函数，而是探索正则表达式、函数应用以及字符在像 Python 这样的编程语言中的表示方式。

例如，字符串排序是大小写敏感的，因为字符的 `ord()` 值的相对顺序（因为大写字母在 ASCII 表中定义的比小写字母早）。请注意，以大写字母开头的单词会排在以小写字母开头的单词之前：

```
>>> words = 'banana Apple Cherry anchovies cabbage Beets'
>>> sorted(words)
['Apple', 'Beets', 'Cherry', 'anchovies', 'banana', 'cabbage']
```

这是因为所有大写序数值都小于小写字母的序数值。为了对字符串进行大小写敏感的排序，你可以使用 `key=str.casefold`。`str.casefold()` 函数将返回“一个适合无大小写比较的字符串版本。”我们在这里使用函数名*不带括号*，因为我们正在将*函数本身*作为 `key` 的参数：

```
>>> sorted(words, key=str.casefold)
['anchovies', 'Apple', 'banana', 'Beets', 'cabbage', 'Cherry']
```

如果你添加括号，它将引发异常。这正是我们将函数作为参数传递给`map()`和`filter()`的方式：

```
>>> sorted(words, key=str.casefold())
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: descriptor 'casefold' of 'str' object needs an argument
```

如果你更喜欢就地排序列表，`list.sort()`的选项是相同的：

```
>>> words.sort(key=str.casefold)
>>> words
['anchovies', 'Apple', 'banana', 'Beets', 'cabbage', 'Cherry']
```

由于字符表示相同，命令行工具（如`sort`程序）的行为方式也相同。给定一个包含这些相同单词的文件，

```
$ cat words.txt
banana
Apple
Cherry
anchovies
cabbage
Beets
```

我 Mac 上的`sort`程序 1 将首先对大写单词进行排序，然后是对小写单词进行排序：

```
$ sort words
Apple
Beets
Cherry
anchovies
banana
cabbage
```

我必须阅读`sort`的手册页面（通过`man sort`）来找到`-f`标志以执行不区分大小写的排序：

```
$ sort -f words
anchovies
Apple
banana
Beets
cabbage
Cherry
```

### 18.3.3 测试

我想花点时间指出我有多频繁地使用自己的测试。每次我编写函数或程序的替代版本时，我都会运行自己的测试来验证我没有意外地展示出有错误的代码。拥有测试套件让我有自由和信心对我的程序进行大量重构，因为我知道我可以检查我的工作。如果我在代码中找到错误，我会添加一个测试来验证该错误是否存在。然后我修复错误并验证它是否被处理。我知道如果我意外地重新引入该错误，我的测试会捕捉到它。

对于本书的目的，我尽量不编写超过 100 行的程序。程序通常增长到数千行代码，分布在数十个模块中。我建议你开始编写和使用测试，无论你从哪里开始。这是一个早期建立的好习惯，并且它只会帮助你编写更长的代码。

## 18.4 进一步探索

+   分析文本文件以找到其他总和为 666 的单词。这些单词特别令人恐惧吗？

+   给定一些文本输入，找出`word2num()`中最频繁出现的值以及所有转换为该值的单词。

+   创建一个使用每个字符的自己的数值版本的版本。例如，每个字母可以编码为其在字母表中的位置，使得“A”和“a”是 1，“B”和“b”是 2，以此类推。或者你可能决定将每个辅音的权重设为 1，每个元音的权重设为-1。创建你自己的方案，并编写测试以确保你的程序按预期运行。

## 摘要

+   `ord()`函数将返回字符的 Unicode 码点。对于我们的数字值，序数值对应于它们在 ASCII 表中的位置。

+   `chr()`函数将返回给定序数值的字符。

+   当字符的序数值连续时，例如在 ASCII 表中，你可以在正则表达式中使用字符范围，如`a-z`。

+   `re.sub()`函数将替换字符串中匹配的文本模式为新值，例如，将所有非字符替换为空字符串以删除标点符号和空白。

+   如果函数期望一个单一的位置参数，可以使用函数引用而不是`lambda`来编写`map()`。

+   `sum()`函数通过加法减少数字列表。你可以使用`functools.reduce()`函数手动编写这个版本的代码。

+   要对字符串值进行不区分大小写的排序，请使用`sorted()`和`list.sort()`函数的`key=str.casefold`选项。

* * *

1 在我的 Linux 机器上，GNU coreutils 8.30 版本默认会进行不区分大小写的排序。你的`sort`命令是如何工作的？
