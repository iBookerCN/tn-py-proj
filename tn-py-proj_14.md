# 13 圣诞节的十二天：算法设计

| 可能是有史以来最糟糕的歌曲之一，也是一定会破坏我的圣诞精神的一首歌，“圣诞节的十二天”。它什么时候才能停止？！还有，所有这些鸟是干什么用的？！尽管如此，编写一个从任何给定日期开始生成这首歌的算法仍然很有趣，因为你必须随着每段（天）的增加而向上计数，然后在段落（回顾前一天的礼物）中向下计数。你将能够在你为“99 瓶啤酒”编写的程序的基础上进行构建。 | ![图片](img/13-unnumb-1.png) |
| --- | --- |

本章中的程序将命名为 twelve_days.py，它将根据`-n`或`--num`参数（默认`12`）生成给定日期的“圣诞节的十二天”歌曲。请注意，段落之间应有两个换行符，但结尾处只有一个：

```
$ ./twelve_days.py -n 3
On the first day of Christmas,
My true love gave to me,
A partridge in a pear tree.

On the second day of Christmas,
My true love gave to me,
Two turtle doves,
And a partridge in a pear tree.

On the third day of Christmas,
My true love gave to me,
Three French hens,
Two turtle doves,
And a partridge in a pear tree.
```

如果没有提供`-o`或`--outfile`参数，文本将打印到`STDOUT`。在这种情况下，文本应放置在给定名称的文件中。请注意，整个歌曲应有 113 行文本：

```
$ ./twelve_days.py -o song.txt
$ wc -l song.txt
     113 song.txt
```

在这个练习中，你需要

+   编写一个算法，从 1-12 范围内的任何给定日期生成“圣诞节的十二天”

+   反转一个列表

+   使用`range()`函数

+   将文本写入文件或`STDOUT`

## 13.1 编写 twelve_days.py

和往常一样，我建议你通过运行 new.py 或复制 template/template.py 文件来创建你的程序。这个程序必须命名为 twelve_days.py，并位于 13_twelve_days 目录中。

你的程序应该接受两个选项：

+   `-n`或`--num`--一个默认值为 12 的整数

+   `-o`或`--outfile`--用于写入输出的可选文件名

对于第二个选项，你可以回到第五章查看我们如何在 Howler 解决方案中处理这个问题。该程序将输出写入指定的文件名，如果没有提供，则写入`sys.stdout`。对于这个程序，我建议你使用`type=argparse.FileType('wt')`声明`--outfile`，以表明`argparse`将需要一个参数来命名一个*可写文本文件*。如果用户提供了有效的参数，`args.outfile`将是一个*打开的、可写的文件句柄*。如果你还使用默认的`sys.stdout`，你将很快就能处理写入文本文件或`STDOUT`的两种选项！

这种方法的唯一缺点是，程序的用法说明在描述`--outfile`参数的默认值时看起来有点奇怪：

```
$ ./twelve_days.py -h
usage: twelve_days.py [-h] [-n days] [-o FILE]

Twelve Days of Christmas

optional arguments:
  -h, --help            show this help message and exit
  -n days, --num days   Number of days to sing (default: 12)
  -o FILE, --outfile FILE
                        Outfile (default: <_io.TextIOWrapper name='<stdout>'
                        mode='w' encoding='utf-8'>)
```

完成用法说明后，你的程序应该通过前两个测试。

图 13.1 显示了一个充满节日气氛的字符串图，以帮助你编写程序的其余部分。

![图片](img/13-1.png)

图 13.1 twelve_days.py 程序接受开始日期和输出文件的选项。

如果`--num`值不在 1-12 的范围内，程序应该会抱怨。我建议你在`get_args()`函数内部进行检查，并使用`parser.error()`来停止并显示错误和用法信息：

```
$ ./twelve_days.py -n 21
usage: twelve_days.py [-h] [-n days] [-o FILE]
twelve_days.py: error: --num "21" must be between 1 and 12
```

一旦你处理了错误的 `--num`，你应该通过前三个测试。

### 13.1.1 计数

在“99 瓶啤酒”这首歌中，我们需要从给定的数字开始倒数。这里我们需要数到 `--num`，然后通过礼物倒回到 `1`。`range()` 函数会给我们所需的内容，但我们必须记住从 `1` 开始，因为我们不会从“圣诞节的零天”开始唱。记住，上限不包括在内：

```
>>> num = 3
>>> list(range(1, num))
[1, 2]
```

你需要将 `--num` 给定的任何值加 `1`：

```
>>> list(range(1, num + 1))
[1, 2, 3]
```

让我们从打印每个诗篇的第一行开始：

```
>>> for day in range(1, num + 1):
...     print(f'On the {day} day of Christmas,')
...
On the 1 day of Christmas,
On the 2 day of Christmas,
On the 3 day of Christmas,
```

到目前为止，我开始思考我们是如何写“99 瓶啤酒”的。在那里，我们最终创建了一个 `verse()` 函数，它可以生成任何 *一个* 诗篇。然后我们使用 `str.join()` 将它们全部放在一起，并添加两个换行符。我建议我们在这里尝试同样的方法，所以我将 `for` 循环内的代码移动到它自己的函数中：

```
def verse(day):
    """Create a verse"""
    return f'On the {day} day of Christmas,'
```

注意，该函数不会 `print()` 字符串，而是 `return` 诗篇，这样我们就可以测试它：

```
>>> assert verse(1) == 'On the 1 day of Christmas,'
```

让我们看看我们如何使用这个 `verse()` 函数：

```
>>> for day in range(1, num + 1):
...     print(verse(day))
...
On the 1 day of Christmas,
On the 2 day of Christmas,
On the 3 day of Christmas,
```

这是一个简单的 `test_verse()` 函数，我们可以从这里开始：

```
def test_verse():
    """ Test verse """
    assert verse(1) == 'On the 1 day of Christmas,'
    assert verse(2) == 'On the 2 day of Christmas,'
```

这当然是错误的，因为它应该说“On the *first* day”或“*second* day”，而不是“1 day”或“2 day”。尽管如此，它是一个起点。将 `verse()` 和 `test_verse()` 函数添加到你的 twelve_days.py 程序中，然后运行 `pytest` `twelve_days.py` 来验证这一点是否工作。

### 13.1.2 创建序数值

可能首先要做的事情是将数字值转换为它的序数位置，即“1”到“first”，“2”到“second”。你可以使用我们在“跳过五”中使用的类似字典来关联每个 `int` 值 1-12 与其 `str` 值。也就是说，你可能创建一个新的 `dict` 被称为 `ordinal`：

```
>>> ordinal = {} # what goes here?
```

然后你可以这样做：

```
>>> ordinal[1]
'first'
>>> ordinal[2]
'second'
```

你也可以使用一个 `list`，如果你考虑如何使用 `range()` 中的每个 `day` 来索引一个序数字符串的 `list`。

```
>>> ordinal = [] # what goes here?
```

你的 `verse()` 函数现在可能看起来像这样：

```
def verse(day):
    """Create a verse"""
    ordinal = [] # something here!
    return f'On the {ordinal[day]} of Christmas,'
```

你可以用你的预期来更新你的测试：

```
def test_verse():
    """ Test verse """
    assert verse(1) == 'On the first day of Christmas,'
    assert verse(2) == 'On the second day of Christmas,'
```

一旦这个工作正常，你应该能够复制出类似这样的东西：

```
>>> for day in range(1, num + 1):
...      print(verse(day))
...
On the day first day of Christmas,
On the day second day of Christmas,
On the day third day of Christmas,
```

如果你将 `test_verse()` 函数放在你的 twelve_days.py 程序中，你可以通过运行 `pytest` `twelve_days.py` 来验证你的 `verse()` 函数是否工作。`pytest` 模块会运行任何以 `test_` 开头的函数名：

遮蔽

你可能会想使用变量名 `ord`，Python 允许你这样做。问题是 Python 有一个名为 `ord()` 的函数，它返回“一个单字符字符串的 Unicode 码点”：

```
>>> ord('a')
97
```

Python 不会抱怨如果你定义一个变量或另一个函数名为 `ord`，

```
>>> ord = {}
```

这样你就可以这样做：

```
>>> ord[1]
'first'
```

但这会覆盖实际的 `ord` 函数，从而导致函数调用出错：

```
>>> ord('a')
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'dict' object is not callable
```

这被称为“遮蔽”，它相当危险。任何在遮蔽作用域内的代码都会受到影响。

像 Pylint 这样的工具可以帮助你在程序中找到类似的问题。假设你有了以下代码：

```
$ cat shadow.py
#!/usr/bin/env python3

ord = {}
print(ord('a'))
```

这是 Pylint 的意见：

```
$ pylint shadow.py
************* Module shadow
shadow.py:3:0: W0622: Redefining built-in 'ord' (redefined-builtin)
shadow.py:1:0: C0111: Missing module docstring (missing-docstring)
shadow.py:4:6: E1102: ord is not callable (not-callable)

-------------------------------------
Your code has been rated at -25.00/10
```

使用像 Pylint 和 Flake8 这样的工具检查你的代码是个好习惯！

### 13.1.3 制作诗篇

现在我们有了程序的基本结构，让我们专注于创建*正确*的输出。我们将用前两首诗的实际值更新 `test_verse()`。当然，你可以添加更多测试，但如果我们能管理前两天，我们就可以处理所有其他天：

```
def test_verse():
    """Test verse"""

    assert verse(1) == '\n'.join([
        'On the first day of Christmas,', 'My true love gave to me,',
        'A partridge in a pear tree.'
    ])

    assert verse(2) == '\n'.join([
        'On the second day of Christmas,', 'My true love gave to me,',
        'Two turtle doves,', 'And a partridge in a pear tree.'
    ])
```

如果你将此添加到你的 twelve_days.py 程序中，你可以运行 `pytest` `twelve_days.py` 来查看你的 `verse()` 函数是如何失败的：

```
=================================== FAILURES ===================================
__________________________________ test_verse __________________________________

    def test_verse():
        """Test verse"""

>       assert verse(1) == '\n'.join([                      ①
            'On the first day of Christmas,', 'My true love gave to me,',
            'A partridge in a pear tree.'
        ])
E       AssertionError: assert 'On the first...of Christmas,' == 'On the first ... a pear tree.'
E         - On the first day of Christmas,                  ②
E         + On the first day of Christmas,                  ③
E         ?                               +
E         + My true love gave to me,
E         + A partridge in a pear tree.

twelve_days.py:88: AssertionError
=========================== 1 failed in 0.11 seconds ===========================
```

① 前导 > 表示这是创建异常的代码。我们正在运行 verse(1) 并检查它是否等于预期的诗。

② 这实际上是 verse(1) 生成的文本，它只是诗的第一行。

③ 下面的行是预期的内容。

现在我们需要为每首诗提供其余的行。它们都开始于相同的内容：

```
On the {ordinal[day]} day of Christmas,
My true love gave to me,
```

| 然后我们需要为每一天添加这些礼物：

1.  一只松鸡站在梨树上

1.  两对 turtle doves

1.  三只法国公鸡

1.  四只报喜鸟

1.  五个金戒指

1.  六只鹅在产蛋

1.  七只天鹅在游泳

1.  八个女仆在挤奶

1.  九个女士在跳舞

1.  十个贵族在跳跃

1.  十一个吹笛手吹笛

1.  十二个鼓手在敲鼓

| ![](img/13-unnumb-2.png)  |
| --- |

注意，对于大于 1 的每一天，最后一行将“*A* partridge...”改为“*And a* partridge in a pear tree。”

每首诗都需要从给定的 `day` 开始倒数。例如，如果 `day` 是 3，那么诗列出了

1.  三只法国公鸡

1.  两对 turtle doves

1.  以及一只松鸡站在梨树上

我们在第三章中讨论了如何使用 `list.reverse()` 方法或 `reversed()` 函数来反转 `list`。我们也在第十一章中使用了这些想法来从墙上拿走啤酒瓶，所以这段代码不应该让你感到陌生：

```
>>> day = 3
>>> for n in reversed(range(1, day + 1)):
...     print(n)
...
3
2
1
```

尝试让函数返回前两行，然后是倒计时天数：

```
>>> print(verse(3))
On the third day of Christmas,
My true love gave to me,
3
2
1
```

然后，而不是 `3` `2` `1`，添加实际的礼物：

```
>>> print(verse(3))
On the third day of Christmas,
My true love gave to me,
Three French hens,
Two turtle doves,
And a partridge in a pear tree.
```

如果你能让它工作，你应该能够通过 `test_verse()` 测试。

### 13.1.4 使用 verse() 函数

一旦它工作正常，考虑一个调用你的 `verse()` 的最终结构。它可能是一个 `for` 循环：

|

```
verses = []
for day in range(1, args.num + 1):
    verses.append(verse(day))
```

由于我们试图创建一个包含诗的 `list`，列表推导式是一个更好的选择：

```
verses = [verse(day) for day in range(1, args.num + 1)]
```

或者它可能是一个 `map()`：

```
verses = map(verse, range(1, args.num + 1))
```

| ![](img/13-unnumb-3.png)  |
| --- |

### 13.1.5 打印

一旦你有了所有这些诗，你可以使用 `str.join()` 方法来打印输出。默认情况下，它会打印到“标准输出”（`STDOUT`），但程序还会接受一个可选的 `--outfile`，指定一个文件来写入输出。你可以复制我们在第五章中做的，但真正值得你花时间去学习如何使用 `type=argparse.FileType('wt')` 声明输出文件。你甚至可以将默认值设置为 `sys.stdout`，这样你永远不需要自己 `open()` 输出文件！

### 13.1.6 写作时间

并非一定要按照我描述的方式解决问题。正确的解决方案是你自己编写并理解，并且能够通过测试套件的解决方案。如果你喜欢为 `verse()` 创建一个函数并使用提供的测试，那也很好。如果你想走另一条路，那也很好，但请尽量考虑编写小的函数 *和测试* 来解决问题的各个小部分，然后将它们组合起来解决更大的问题。

如果你需要多次或几天时间来通过测试，请慢慢来。有时候，一次愉快的散步或小憩能对解决问题大有裨益。不要忽视你的吊床 1 或一杯好茶。

## 13.2 解决方案

在这首歌中，一个人几乎会收到 200 只鸟！无论如何，这里有一个使用 `map()` 的解决方案。之后，你将看到使用 `for` 循环和列表推导式的版本。

```
#!/usr/bin/env python3
"""Twelve Days of Christmas"""

import argparse
import sys

# --------------------------------------------------
def get_args():
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Twelve Days of Christmas',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('-n',                                              ①
                        '--num',
                        help='Number of days to sing',
                        metavar='days',
                        type=int,
                        default=12)

    parser.add_argument('-o',                                              ②
                        '--outfile',
                        help='Outfile',
                        metavar='FILE',
                        type=argparse.FileType('wt'),
                        default=sys.stdout)

    args = parser.parse_args()                                             ③

    if args.num not in range(1, 13):                                       ④
        parser.error(f'--num "{args.num}" must be between 1 and 12')       ⑤

    return args

# --------------------------------------------------
def main():
    """Make a jazz noise here"""

    args = get_args()                                                      ⑥
    verses = map(verse, range(1, args.num + 1))                            ⑦
    print('\n\n'.join(verses), file=args.outfile)                          ⑧

# --------------------------------------------------
def verse(day):                                                            ⑨
    """Create a verse"""

    ordinal = [                                                            ⑩
        'first', 'second', 'third', 'fourth', 'fifth', 'sixth', 'seventh',
        'eighth', 'ninth', 'tenth', 'eleventh', 'twelfth'
    ]

    gifts = [                                                              ⑪
        'A partridge in a pear tree.',
        'Two turtle doves,',
        'Three French hens,',
        'Four calling birds,',
        'Five gold rings,',
        'Six geese a laying,',
        'Seven swans a swimming,',
        'Eight maids a milking,',
        'Nine ladies dancing,',
        'Ten lords a leaping,',
        'Eleven pipers piping,',
        'Twelve drummers drumming,',
    ]

    lines = [                                                              ⑫
        f'On the {ordinal[day - 1]} day of Christmas,',
        'My true love gave to me,'
    ]

    lines.extend(reversed(gifts[:day]))                                    ⑬

    if day > 1:                                                            ⑭
        lines[-1] = 'And ' + lines[-1].lower()                             ⑮

    return '\n'.join(lines)                                                ⑯

# --------------------------------------------------
def test_verse():                                                          ⑰
    """Test verse"""

    assert verse(1) == '\n'.join([
        'On the first day of Christmas,', 'My true love gave to me,',
        'A partridge in a pear tree.'
    ])

    assert verse(2) == '\n'.join([
        'On the second day of Christmas,', 'My true love gave to me,',
        'Two turtle doves,', 'And a partridge in a pear tree.'
    ])

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

选项 `--num` 是一个默认值为 12 的整数。

选项 `--outfile` 是一个默认为 `sys.stdout` 的 `type=argparse.FileType('wt')`。如果用户提供了值，它必须是可写文件的名称，在这种情况下，argparse 将为写入打开文件。

将解析命令行参数的结果捕获到 `args` 变量中。

检查给定的 `args.num` 是否在允许的范围内 1-12，包括 1 和 12。

如果 `args.num` 无效，使用 `parser.error()` 打印简短的用法说明和错误信息到标准错误输出，并以错误值退出程序。注意，错误信息包括用户的不良值，并明确指出良好的值应在 1-12 的范围内。

获取命令行参数。记住，所有参数验证都在 `get_args()` 内部进行。如果这个调用成功，我们就得到了用户提供的良好参数。

为给定的 `args.num` 天生成诗句。

将诗句通过两个换行符连接并打印到 `args.outfile`，它是一个打开的文件句柄，或者 `sys.stdout`。

定义一个函数，从给定的数字创建任何一首诗句。

序数值是一个包含字符串值的列表。

天的礼物是一个包含字符串值的列表。

每首诗句的行都是以相同的方式开始的，用给定日期的序数值替换。

使用 `list.extend()` 方法添加礼物，这些礼物是从给定日期的切片然后反转得到的。

检查这是否针对大于 1 的日子。

将最后一行改为在开头添加“并且”，并将其附加到该行的小写版本。

返回通过换行符连接的行。

对 `verse()` 函数进行单元测试。

## 13.3 讨论

在`get_args()`中没有什么新的，所以我们只是匆匆一瞥。`--num`选项是一个默认值为`12`的`int`值，我们使用`parser.error()`来阻止程序，如果用户提供了不良值。`--outfile`选项略有不同，因为我们使用`type=argparse.FileType('wt')`来声明它，表示值必须是可以写入的文件。这意味着我们从`argparse`得到的价值将是一个打开的、可写入的文件。我们将默认值设置为`sys.stdout`，它也是一个打开的、可写入的文件，所以我们完全通过`argparse`处理了两个输出选项，这真是一个节省时间的方法！

### 13.3.1 制作一行诗

我选择创建一个名为`verse()`的函数，用于根据给定日期的`int`值创建任何一行：

```
def verse(day):
    """Create a verse"""
```

我决定使用`list`来表示“日期”的序数值：

```
ordinal = [
    'first', 'second', 'third', 'fourth', 'fifth', 'sixth', 'seventh',
    'eighth', 'ninth', 'tenth', 'eleventh', 'twelfth'
]
```

由于“日期”是基于从 1 开始计数，但 Python 列表从 0 开始（见图 13.2），我必须减去 1：

```
>>> day = 3
>>> ordinal[day - 1]
'third'
```

![](img/13-2.png)

图 13.2 我们从 1 开始计数，但 Python 索引从 0 开始。

我同样可以使用一个`dict`：

```
ordinal = {
    1: 'first', 2: 'second', 3: 'third', 4: 'fourth',
    5: 'fifth', 6: 'sixth', 7: 'seventh', 8: 'eighth',
    9: 'ninth', 10: 'tenth', 11: 'eleventh', 12: 'twelfth',
}
```

在这种情况下，你不需要减去 1。对你来说什么有效：

```
>>> ordinal[3]
'third'
```

我还使用了`list`来表示“礼物”：

```
gifts = [
    'A partridge in a pear tree.',
    'Two turtle doves,',
    'Three French hens,',
    'Four calling birds,',
    'Five gold rings,',
    'Six geese a laying,',
    'Seven swans a swimming,',
    'Eight maids a milking,',
    'Nine ladies dancing,',
    'Ten lords a leaping,',
    'Eleven pipers piping,',
    'Twelve drummers drumming,',
]
```

这样稍微有点道理，因为我可以使用列表切片来获取给定日期的“礼物”（见图 13.3）：

```
>>> gifts[:3]
['A partridge in a pear tree.',
 'Two turtle doves,',
 'Three French hens,']
```

![](img/13-3.png)

图 13.3 礼物按日期的升序列出。

但我希望它们是倒序的。`reversed()`函数是懒惰的，所以我需要在 REPL 中使用`list()`函数来强制转换值：

```
>>> list(reversed(gifts[:3]))
['Three French hens,',
 'Two turtle doves,',
 'A partridge in a pear tree.']
```

任何诗的前两行都是相同的，用“日期”的序数值替换：

```
lines = [
    f'On the {ordinal[day - 1]} day of Christmas,',
    'My true love gave to me,'
]
```

我需要将这些两行与“礼物”组合起来。由于每行诗由一定数量的行组成，我认为使用`list`来表示整个诗是有意义的。

我需要将“礼物”添加到“行”中，并且我可以使用`list.extend()`方法来完成：

```
>>> lines.extend(reversed(gifts[:day]))
```

现在有五行了：

```
>>> lines
['On the third day of Christmas,',
 'My true love gave to me,',
 'Three French hens,',
 'Two turtle doves,',
 'A partridge in a pear tree.']
>>> assert len(lines) == 5
```

注意，我不能使用`list.append()`方法。很容易将它与`list.extend()`方法混淆，后者接受另一个`list`作为其参数，将其展开，并将所有单个元素添加到原始`list`中。`list.append()`方法旨在向`list`添加“仅一个”元素，所以如果你给它一个`list`，它将把整个`list`附加到原始列表的末尾！

在这种情况下，`reversed()`迭代器将被添加到`lines`的末尾，这样它将有三个元素而不是所需的五个：

```
>>> lines.append(reversed(gifts[:day]))
>>> lines
['On the third day of Christmas,',
 'My true love gave to me,',
 <list_reverseiterator object at 0x105bc8588>]
```

你可能认为你可以用`list()`函数强制转换`reversed()`？想着你是，年轻的绝地武士，但遗憾的是，这仍然会在末尾添加一个新的`list`：

```
>>> lines.append(list(reversed(gifts[:day])))
>>> lines
['On the third day of Christmas,',
 'My true love gave to me,',
 ['Three French hens,', 'Two turtle doves,', 'A partridge in a pear tree.']]
```

我们仍然有三行而不是五行：

```
>>> len(lines)
3
```

如果“日期”大于 1，我需要将最后一行改为说“并且一个”而不是“一个”：

```
if day > 1:
    lines[-1] = 'And ' + lines[-1].lower()
```

注意，这是将`lines`表示为`list`的另一个很好的理由，因为`list`的元素是可变的。我本来可以将`lines`表示为一个`str`，但字符串是不可变的，所以修改最后一行会困难得多。

我想从函数中返回一个单一的`str`值，所以我将在换行符上连接`lines`：

```
>>> print('\n'.join(lines))
On the third day of Christmas,
My true love gave to me,
Three French hens,
Two turtle doves,
A partridge in a pear tree.
```

我的函数返回连接的`lines`，并将传递我提供的`test_verse()`函数。

### 13.3.2 生成诗篇

给定`verse()`函数，我可以通过从 1 迭代到给定的`--num`来创建所有需要的诗篇。我可以在`verses`的`list`中收集它们：

```
day = 3
verses = []
for n in range(1, day + 1):
    verses.append(verse(n))
```

我可以测试我是否有正确数量的诗篇：

```
>>> assert len(verses) == day
```

每当你看到创建一个空的`str`或`list`然后使用`for`循环向其中添加内容的模式时，考虑改用列表推导式：

```
>>> verses = [verse(n) for n in range(1, day + 1)]
>>> assert len(verses) == day
```

我个人更喜欢使用`map()`而不是列表推导式。参见图 13.4 回顾三种方法如何结合在一起。我需要在 REPL 中使用`list()`函数来强制`map()`函数懒惰，但在程序代码中这不是必要的：

```
>>> verses = list(map(verse, range(1, day + 1)))
>>> assert len(verses) == day
```

所有这些方法都会产生正确数量的诗篇。选择对你最有意义的一个。

![](img/13-4.png)

图 13.4 使用`for`循环、列表推导式和`map()`构建`list`。

### 13.3.3 打印诗篇

就像第十一章中的“99 瓶啤酒”一样，我想在诗篇之间打印两个换行符。`str.join()`方法是一个不错的选择：

```
>>> print('\n\n'.join(verses))
On the first day of Christmas,
My true love gave to me,
A partridge in a pear tree.

On the second day of Christmas,
My true love gave to me,
Two turtle doves,
And a partridge in a pear tree.

On the third day of Christmas,
My true love gave to me,
Three French hens,
Two turtle doves,
And a partridge in a pear tree.
```

你可以使用带有可选`file`参数的`print()`函数将文本放入一个打开的文件句柄中。`args.outfile`的值将是用户指定的文件或`sys.stdout`：

```
print('\n\n'.join(verses), file=args.outfile)
```

| 或者你可以使用`fh.write()`方法，但你需要记住添加`print()`为你添加的尾随换行符：

```
args.outfile.write('\n\n'.join(verses) + '\n')
```

写这个算法有数十到数百种方法，就像“99 瓶啤酒”一样。如果你提出了一个完全不同的方法并且通过了测试，那太棒了！请与我分享。我想强调如何编写、测试和使用单个`verse()`函数的想法，但我很乐意看到其他方法！ | ![](img/13-unnumb-4.png)  |

## 13.4 进一步探索

安装`emoji`模块([pypi.org/project/emoji/](https://pypi.org/project/emoji/))，并用各种表情符号代替文本来打印礼物。例如，你可以使用`':bird:'`来打印每只鸟，比如母鸡或鸽子。我还使用了`':man:'`、`':woman:'`和`':drum:'`，但你可以使用任何你喜欢的：

```
On the twelfth day of Christmas,
My true love gave to me,
Twelve 🥁s drumming,
Eleven 👨s piping,
Ten 👨s a leaping,
Nine 👩s dancing,
Eight 👩s a milking,
Seven 🐦s a swimming,
Six 🐦s a laying,
Five gold 💍s,
Four calling 🐦s,
Three French 🐦s,
Two turtle 🐦s,
And a 🐦 in a pear tree.
```

## 摘要

+   有许多方法可以将算法编码以执行重复性任务。在我的版本中，我编写并测试了一个处理一个任务的函数，然后映射了一系列输入值到该函数上。

+   `range()`函数将返回给定起始值和停止值之间的`int`值，后者不包括在内。

+   你可以使用`reversed()`函数来反转`range()`返回的值。

+   如果你使用`type=argparse.FileType('wt')`在`argparse`中定义一个参数，你将得到一个用于写入文本的打开文件句柄。

+   `sys.stdout`文件句柄始终打开并可用于写入。

+   将`gifts`建模为一个`list`使我能够使用列表切片来获取给定日期的所有礼物。我使用了`reversed()`函数来将它们按照歌曲的正确顺序排列。

+   我将`lines`建模为一个`list`，因为`list`是可变的，这是我需要用来在天数大于 1 时更改最后一行的。

+   变量或函数的阴影是重用现有的变量或函数名称。例如，如果你创建了一个具有现有函数名称的变量，那么该函数由于阴影而实际上被隐藏了。通过使用 Pylint 等工具来查找这些以及其他许多常见的编码问题来避免阴影。

***

在互联网上搜索 Rich Hickey，Clojure 语言创造者的演讲“Hammock Driven Development”。
