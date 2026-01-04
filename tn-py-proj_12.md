# 11 瓶啤酒歌曲：编写和测试函数

| 没有歌曲像“墙上的 99 瓶啤酒”那样令人烦恼。希望你从未被迫在货车里和喜欢唱这首歌的中学生一起度过几个小时。我有过。这是一首相当简单的歌，我们可以编写一个算法来生成它。这将给我们一个机会来练习上下计数、格式化字符串，以及——在这个练习中是新的——编写函数及其测试！ | ![](img/11-unnumb-1.png) |
| --- | --- |

我们的项目将命名为 bottles.py，并接受一个选项 `-n` 或 `--num`，它必须是一个 *正数* `int`（默认值为 `10`）。程序应该从 `--num` 打印到 1 的所有节。每个节之间应该有两个换行符来视觉上分隔它们，但在最后一个节之后必须只有一个换行符（对于一瓶），应该打印 “墙上的啤酒瓶没有更多” 而不是 “0 瓶”：

```
$ ./bottles.py -n 3
3 bottles of beer on the wall,
3 bottles of beer,
Take one down, pass it around,
2 bottles of beer on the wall!

2 bottles of beer on the wall,
2 bottles of beer,
Take one down, pass it around,
1 bottle of beer on the wall!

1 bottle of beer on the wall,
1 bottle of beer,
Take one down, pass it around,
No more bottles of beer on the wall!
```

在这个练习中，你将

+   学习如何生成一个按值递减的数字列表

+   编写一个函数来创建歌曲的节，使用测试来验证节是否正确

+   探索如何将 `for` 循环写成列表推导式，而列表推导式又可以写成 `map()` 函数的形式

## 11.1 编写 bottles.py

我们将在 11_bottles_of_beer 目录下工作。首先，复制 template.py 或使用 new.py 在那里创建 bottles.py 程序。然后修改 `get_args()` 函数，直到你的用法与以下用法说明相符。你需要定义的只有 `--num` 选项，其类型为 `int`，默认值为 `10`：

```
$ ./bottles.py -h
usage: bottles.py [-h] [-n number]

Bottles of beer song

optional arguments:
  -h, --help            show this help message and exit
  -n number, --num number
                        How many bottles (default: 10)
```

如果 `--num` 参数不是一个 `int` 值，你的程序应该打印一个错误消息并退出，返回错误值。如果你正确地定义了参数到 `argparse`，这应该会自动发生：

```
$ ./bottles.py -n foo
usage: bottles.py [-h] [-n number]
bottles.py: error: argument -n/--num: invalid int value: 'foo'
$ ./bottles.py -n 2.4
usage: bottles.py [-h] [-n number]
bottles.py: error: argument -n/--num: invalid int value: '2.4'
```

由于我们不能唱零或更少的节，我们需要检查 `--num` 是否小于 `1`。为了处理这个问题，我建议你在 `get_args()` 函数中使用 `parser.error()`，就像之前的练习一样：

```
$ ./bottles.py -n 0
usage: bottles.py [-h] [-n number]
bottles.py: error: --num "0" must be greater than 0
```

图 11.1 显示了输入和输出的字符串图。

![](img/11-1.png)

图 11.1 瓶子程序可能需要一个数字来指定起始节，或者它会从 10 开始唱这首歌。

### 11.1.1 倒数计数

歌曲从给定的 `--num` 值开始，比如 10，需要倒数到 9、8、7 等等。我们如何在 Python 中做到这一点？我们已经看到如何使用 `range(start, stop)` 来获取一个按值 *递增* 的整数列表。如果你只提供一个数字，那么这个数字将被认为是 `stop`，它将假设 `start` 为 `0`：

|

```
>>> list(range(5))
[0, 1, 2, 3, 4]
```

因为这是一个惰性函数，我们必须在 REPL 中使用 `list()` 函数来强制它产生数字。记住，`stop` 值永远不会包含在输出中，所以前面的输出在 4 处停止，而不是 5。 | ![](img/11-unnumb-2.png) |

如果你给 `range()` 函数两个数字，它们被认为是 `start` 和 `stop`：

```
>>> list(range(1, 5))
[1, 2, 3, 4]
```

要反转这个序列，你可能想交换`start`和`stop`的值。不幸的是，如果`start`大于`stop`，你会得到一个空列表：

```
>>> list(range(5, 1))
[]
```

你在第三章中看到，我们可以使用`reversed()`函数来反转一个`list`。这是一个惰性函数，所以我会再次使用`list()`函数来强制 REPL 中的值：

```
>>> list(reversed(range(1, 5)))
[4, 3, 2, 1]
```

| `range()`函数也可以接受一个可选的第三个参数作为`步长`值。例如，你可以使用这个来以五的倍数计数：

```
>>> list(range(0, 50, 5))
[0, 5, 10, 15, 20, 25, 30, 35, 40, 45]
```

| ![](img/11-unnumb-3.png)  |
| --- |

另一种倒数的方法是交换`start`和`stop`，并使用`-1`作为步长：

```
>>> list(range(5, 0, -1))
[5, 4, 3, 2, 1]
```

因此，你有几种方法可以反向计数。

### 11.1.2 编写一个函数

到目前为止，我建议你所有的代码都放入`main()`函数中。这是第一个建议你编写函数的练习。我想让你考虑如何编写代码来唱**仅一个节**。这个函数可以接受节的数量，并返回该节的文本。

你可以从图 11.2 中的示例开始。`def`关键字“定义”了一个函数，函数名紧随其后。函数名应只包含字母、数字和下划线，并且不能以数字开头。在名称之后是括号，它描述了函数接受的任何参数。在我们的函数中，它将被命名为`verse()`，并且它有一个参数`bottle`（或`number`或你想要叫它的任何名字）。在参数之后是一个冒号，表示`def`行的结束。接下来是函数主体，所有行至少缩进四个空格。

![](img/11-2.png)

图 11.2 Python 中函数定义的元素

图 11.2 中的文档字符串是一个函数定义之后的字符串。它将显示在你的函数的帮助信息中。

你可以将此函数输入到 REPL 中：

```
>>> def verse(bottle):
...     """Sing a verse"""
...     return ''
...
>>> help(verse)
```

当你这样做时，你会看到这个：

```
Help on function verse in module __main__:

verse(bottle)
    Sing a verse
```

`return`语句告诉 Python 从函数中返回什么。现在它并不很有趣，因为它只会返回一个空字符串：

```
>>> verse(10)
''
```

使用`pass`语句作为虚拟函数的主体也是一种常见的做法。`pass`将不会做任何事情，函数将返回`None`而不是空字符串，就像我们在这里所做的那样。当你开始编写自己的函数和测试时，你可能喜欢在创建新函数的存根时使用`pass`，直到你决定函数将做什么。

### 11.1.3 为 verse()编写测试

在*测试驱动开发*的精神下，在我们继续之前，让我们为`verse()`编写一个测试。下面的列表显示了你可以使用的测试。将此代码添加到你的 bottles.py 程序中，在`main()`函数之后：

```
def verse(bottle):
    """Sing a verse"""

    return ''

def test_verse():
    """Test verse"""

    last_verse = verse(1)
    assert last_verse == '\n'.join([
        '1 bottle of beer on the wall,', '1 bottle of beer,',
        'Take one down, pass it around,',
        'No more bottles of beer on the wall!'
    ])

    two_bottles = verse(2)
    assert two_bottles == '\n'.join([
        '2 bottles of beer on the wall,', '2 bottles of beer,',
        'Take one down, pass it around,', '1 bottle of beer on the wall!'
    ])
```

| 你可以有很多种方式来编写这个程序。我心中所想的是，我的 `verse()` 函数将生成歌曲的单节，返回一个新的 `str` 值，它是节的行通过换行符连接起来的。你不必以这种方式编写你的程序，但我希望你能考虑编写一个函数和一个 *单元测试* 的意义。如果你阅读有关软件测试的内容，你会发现关于“单元”代码的不同定义。在这本书中，我认为一个 *函数* 是一个 *单元*，因此我的单元测试是对单个函数的测试。 | ![](img/11-unnumb-4.png) |
| --- | --- |

尽管这首歌可能有数百节，但这两个测试应该涵盖你需要检查的所有内容。查看图 11.3 中的音乐符号可能会有所帮助，因为它很好地图形化了歌曲的结构，因此我们的程序。

![](img/11-3.png)

图 11.3 歌曲的乐谱显示了有两个情况需要处理：一个是处理到最后的一节，然后是最后一节。

我在符号上做了一些变通，混合了一些编程思想。如果你不知道如何阅读音乐，让我简要地解释一下重要部分。`N` 表示当前的 *数字*，比如 “99”，所以 `(N` `-` `1)` 就会是 “98”。结尾部分标记为 `1` `-` `(N` `-` `1)`，这有点令人困惑，因为我们在这个“等式”中同时使用了连字符来表示范围和减法。尽管如此，第一次结尾是在倒数第二次重复时使用的。第一次结尾前的冒号表示从歌曲开头重复。然后，在最后一次重复时使用 `N` 结尾，双横线表示歌曲/程序的结束。

从音乐中我们可以看到，我们只需要处理两种情况：最后一节和所有其他节。所以首先我们检查最后一节。我们寻找的是“1 瓶”（单数）而不是“1 瓶”（复数）。我们还需要检查最后一行说的是“没有更多的瓶子”而不是“0 瓶”。对于“2 瓶啤酒”的第二个测试，是确保数字是“2 瓶”然后是“1 瓶”。如果我们能够通过这两个测试，我们的程序应该能够处理所有节。

我编写了 `test_verse()` 来测试 `verse()` 函数。函数的名称很重要，因为我正在使用 `pytest` 模块来查找我的代码中以 `test_` 开头的所有函数并运行它们。如果你的 `bottles.py` 程序有前面的 `verse()` 和 `test_verse()` 函数，你可以运行 `pytest bottles.py`。

尝试一下，你应该会看到类似这样的结果：

```
$ pytest bottles.py
============================= test session starts ==============================
...
collected 1 item

bottles.py F                                                             [100%]

=================================== FAILURES ===================================
__________________________________ test_verse __________________________________

    def test_verse():
        """Test verse"""

        last_verse = verse(1)                                                 ①
>       assert last_verse == '\n'.join([                                      ②
            '1 bottle of beer on the wall,', '1 bottle of beer,',
            'Take one down, pass it around,',
            'No more bottles of beer on the wall!'
        ])
E       AssertionError: assert '' == '1 bottle of beer on the wal...ottles of beer on the wall!'                                                       ③
E         + 1 bottle of beer on the wall,
E         + 1 bottle of beer,
E         + Take one down, pass it around,
E         + No more bottles of beer on the wall!

bottles.py:49: AssertionError
=========================== 1 failed in 0.10 seconds ===========================
```

① 使用 1 作为参数调用 `verse()` 函数以获取歌曲的最后一节。

② 这行开头的 > 表示这是错误的来源。测试检查 last_verse 的值是否等于预期的 str 值。由于它不等于，这一行抛出异常，导致断言失败。

③ “E”行显示了接收到的内容与预期内容的差异。`last_verse`的值是空字符串 ('')，这与预期的字符串“1 瓶啤酒...”等不匹配。

要通过第一个测试，你可以直接从测试中复制`last_verse`的预期值代码。将你的`verse()`函数修改为匹配以下内容：

```
def verse(bottle):
    """Sing a verse"""

    return '\n'.join([
        '1 bottle of beer on the wall,', '1 bottle of beer,',
        'Take one down, pass it around,',
        'No more bottles of beer on the wall!'
    ])
```

现在再次运行你的测试。第一个测试应该通过，而第二个应该失败。以下是相关的错误行：

```
=================================== FAILURES ===================================
__________________________________ test_verse __________________________________

    def test_verse() -> None:
        """Test verse"""

        last_verse = verse(1)
        assert last_verse == '\n'.join([                               ①
            '1 bottle of beer on the wall,', '1 bottle of beer,',
            'Take one down, pass it around,',
            'No more bottles of beer on the wall!'
        ])

        two_bottles = verse(2)                                         ②
>       assert two_bottles == '\n'.join([                              ③
            '2 bottles of beer on the wall,', '2 bottles of beer,',
            'Take one down, pass it around,', '1 bottle of beer on the wall!'
        ])
E       AssertionError: assert '1 bottle of ... on the wall!' == '2 bottles of ... on the wall!'    ④
E         - 1 bottle of beer on the wall,
E         ? ^
E         + 2 bottles of beer on the wall,
E         ? ^       +
E         - 1 bottle of beer,
E         ? ^
E         + 2 bottles of beer,...
E
E         ...Full output truncated (7 lines hidden), use '-vv' to show
```

① 这个测试现在通过了。

② 使用值为 2 调用`verse()`以获取“Two bottles...”这首诗。

③ 断言这首诗等于预期的字符串。

④ 这些“E”行显示了问题。`verse()`函数返回了'1 瓶'，但测试期望的是'2 瓶'等。

回去看看你的`verse()`定义。看看图 11.4，思考哪些部分需要更改--第一、第二和第四行。第三行总是相同的。你得到了一个`bottle`的值，需要用于前两行，以及根据`bottle`的值，`bottle`或“bottles”。（提示：当值为`1`时，它是单数；否则，它是复数。）第四行需要`bottle`的值`-``1`，以及根据该值适当的单数或复数。你能想出如何编写这个吗？

![图片](img/11-4.png)

图 11.4 每一首诗有四行，其中前两行和最后一行非常相似。第三行总是相同的。找出不同的部分。

在你进入打印整首歌曲的下一阶段之前，专注于通过这两个测试。也就是说，在你看到这个之前不要尝试任何事情：

```
$ pytest bottles.py
============================= test session starts ==============================
...
collected 1 item

bottles.py .                                                             [100%]

=========================== 1 passed in 0.05 seconds ===========================
```

### 11.1.4 使用`verse()`函数

在这一点上，你知道

+   `--num`值是一个有效的整数，且大于 0

+   如何从`--num`值开始倒数到 0

+   `verse()`函数将正确打印任何一首诗

现在您需要将它们组合起来。我建议您首先使用带有`range()`函数的`for`循环来倒计时。使用该循环中的每个值来生成一个`verse()`。除了最后一首诗外，每首诗后应有两个换行符。

你将使用`pytest` `-xv` `test.py`（或`make` `test`）来测试当前程序。在测试的术语中，test.py 是一个*集成测试*，因为它检查程序*整体*是否正常工作。从现在开始，我们将专注于如何编写*单元测试*来检查单个函数，以及除了*集成测试*外，确保所有函数协同工作。

一旦你可以使用 `for` 循环通过测试套件，尝试使用列表推导式或 `map()` 重新编写它。而不是从头开始，我建议你通过在行首添加 `#` 来注释掉你的工作代码，然后尝试其他编写算法的方式。使用测试来验证你的代码仍然可以通过。如果这有任何激励作用，我的解决方案只有一行长。你能写一行代码来结合 `range()` 和 `verse()` 函数以产生预期的输出吗？

这里有一些提示：

+   将 `--num` 参数定义为默认值为 `10` 的 `int`。

+   使用 `parser.error()` 来让 `argparse` 打印出一个错误信息，当 `--num` 值为负数时。

+   编写 `verse()` 函数。使用 `test_verse()` 函数和 Pytest 来确保其正确运行。

+   将 `verse()` 函数与 `range()` 结合起来创建所有诗句。

在阅读解决方案之前，尽量写出程序。你也可以自由地以完全不同的方式解决问题，甚至编写你自己的单元测试。

## 11.2 解决方案

我决定向你展示一个稍微花哨一点的版本，它使用了 `map()` 函数。稍后我会展示如何使用 `for` 循环和列表推导式来编写它。

```
#!/usr/bin/env python3
"""Bottles of beer song"""

import argparse

# --------------------------------------------------
def get_args():
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Bottles of beer song',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('-n',                                      ①
                        '--num',
                        metavar='number',
                        type=int,
                        default=10,
                        help='How many bottles')

    args = parser.parse_args()                                     ②

    if args.num < 1:                                               ③
        parser.error(f'--num "{args.num}" must be greater than 0')

    return args

# --------------------------------------------------
def main():
    """Make a jazz noise here"""

    args = get_args()
    print('\n\n'.join(map(verse, range(args.num, 0, -1))))         ④

# --------------------------------------------------
def verse(bottle):                                                 ⑤
    """Sing a verse"""

    next_bottle = bottle - 1                                       ⑥
    s1 = '' if bottle == 1 else 's'                                ⑦
    s2 = '' if next_bottle == 1 else 's'                           ⑧
    num_next = 'No more' if next_bottle == 0 else next_bottle      ⑨
    return '\n'.join([                                             ⑩
        f'{bottle} bottle{s1} of beer on the wall,',
        f'{bottle} bottle{s1} of beer,',
        f'Take one down, pass it around,',
        f'{num_next} bottle{s2} of beer on the wall!',
    ])

# --------------------------------------------------
def test_verse():                                                  ⑪
    """Test verse"""

    last_verse = verse(1)                                          ⑫
    assert last_verse == '\n'.join([
        '1 bottle of beer on the wall,', '1 bottle of beer,',
        'Take one down, pass it around,',
        'No more bottles of beer on the wall!'
    ])

    two_bottles = verse(2)                                         ⑬
    assert two_bottles == '\n'.join([
        '2 bottles of beer on the wall,', '2 bottles of beer,',
        'Take one down, pass it around,', '1 bottle of beer on the wall!'
    ])

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① 将 `--num` 参数定义为默认值为 10 的整数。

② 将命令行参数解析到变量 `args` 中。

③ 如果 `args.num` 小于 1，使用 `parser.error()` 显示错误信息并退出程序，返回错误值。

④ `map()` 函数期望第一个参数是一个函数，第二个参数是一个可迭代的对象。在这里，我将 `range()` 函数中递减的数字传递给我的 `verse()` 函数。`map()` 的结果是一个新的诗句列表，可以用两个换行符连接。

⑤ 定义一个可以创建单个诗句的函数 `verse()`。

⑥ 定义一个 `next_bottle`，它的值比当前瓶子少一个。

⑦ 根据当前瓶子的值，定义一个 `s1`（第一个“s”），它可以是字符 's' 或空字符串。

⑧ 根据 `next_bottle` 的值，对 `s2`（第二个“s”）做同样的处理。

⑨ 根据下一个值是否为 0 来定义 `next_num` 的值。

⑩ 通过在换行符上连接四行文本来创建一个返回字符串。将变量代入以创建正确的诗句。

⑪ 为 `verse()` 函数定义一个名为 `test_verse()` 的单元测试。`test_` 前缀意味着 pytest 模块将找到这个函数并执行它。

⑫ 使用值 1 测试最后的 `verse()` 函数。

⑬ 使用值 2 测试 `verse()`。

## 11.3 讨论

在这个程序的 `get_args()` 函数中没有什么新的内容。到目前为止，你已经有很多机会定义一个具有默认参数的可选整数参数，并使用 `parser.error()` 来在用户提供不良参数时停止程序。通过依赖 `argparse` 来处理这么多繁琐的工作，你不仅节省了大量的时间，而且还确保了你拥有良好的数据来工作。让我们继续学习新的内容！

### 11.3.1 倒计时

你知道如何从给定的 `--num` 开始倒计时，并且你知道你可以使用一个 `for` 循环来迭代：

```
>>> for n in range(3, 0, -1):
...     print(f'{n} bottles of beer')
...
3 bottles of beer
2 bottles of beer
1 bottles of beer
```

而不是在 `for` 循环中直接创建每个诗行，我建议你可以创建一个名为 `verse()` 的函数来创建任何给定的诗行，并使用 `range()` 的数字范围。到目前为止，我们一直在 `main()` 函数中做所有的工作。然而，随着你作为一个程序员的成长，你的程序将变得更长——数百行甚至数千行代码（LOC）。长程序和函数可能非常难以测试和维护，因此你应该尝试将想法分解成小的、功能性的单元，这样你就可以理解和测试它们。理想情况下，函数应该只做 *一件事*。如果你理解并信任你的小而简单的 *函数*，那么你知道你可以安全地将它们组合成更长、更复杂的 *程序*。

### 11.3.2 测试驱动开发

我想让你在你的程序中添加一个 `test_verse()` 函数，以便使用 Pytest 创建一个工作的 `verse()` 函数。这个想法遵循 Kent Beck 在他的书 *测试驱动开发*（Addison-Wesley Professional，2002）中描述的原则：

1.  为未实现的功能单元添加一个新测试。

1.  运行所有先前编写的测试，并查看新添加的测试失败。

1.  编写实现新功能的代码。

1.  运行所有测试并查看它们成功。

1.  重构（重写以改进可读性或结构）。

1.  从开始处（重复）开始。

例如，假设我们想要一个将 1 加到任何给定数字的函数。我们将它命名为 `add1()` 并将函数体定义为 `pass` 以告诉 Python “这里没有东西可看”：

```
def add1(n):
    pass
```

现在编写一个 `test_add1()` 函数，将一些参数传递给该函数，并使用 `assert` 验证你得到你预期的值：

```
def test_add1():
    assert add1(0) = 1
    assert add1(1) = 2
    assert add1(-1) = 0
```

运行 pytest（或你喜欢的任何测试框架）并验证该函数 *不工作*（当然不会，因为它只是执行 `pass`）。然后去填写一些函数代码，使其 *工作*（将 `return` `n` `+` `1` 替换为 `pass`）。传递你所能想象的各种参数，包括没有参数、一个参数和多个参数。1

### 11.3.3 `verse()` 函数

| 我为你提供了一个 `test_verse()` 函数，它显示了对于 1 和 2 的参数期望的确切内容。我喜欢先写测试的原因是，它给了我一个思考如何使用代码的机会，我想传递什么参数，以及我期望得到什么回报。例如，如果给定 | ![](img/11-unnumb-5.png) | ，函数 `add1()` 应该返回什么？ |
| --- | --- | --- |

+   无参数

+   多于一个参数

+   值 `None`

+   任何非数值类型（如 `str` 值或 `dict`）

你可以编写测试来传递好的和坏的值，并决定你希望你的代码在有利和不利条件下如何表现。

这里是我在 `verse()` 函数中编写的，它通过了 `test_verse()` 函数：

```
def verse(bottle):
    """Sing a verse"""

    next_bottle = bottle - 1
    s1 = '' if bottle == 1 else 's'
    s2 = '' if next_bottle == 1 else 's'
    num_next = 'No more' if next_bottle == 0 else next_bottle
    return '\n'.join([
        f'{bottle} bottle{s1} of beer on the wall,',
        f'{bottle} bottle{s1} of beer,',
        f'Take one down, pass it around,',
        f'{num_next} bottle{s2} of beer on the wall!',
    ])
```

这段代码在 11.2 节中有注释，但我基本上隔离了返回字符串中所有会变化的部分，并为这些位置创建了变量以进行替换。我使用 `bottle` 和 `next_bottle` 来决定在`bottle`字符串后面是否应该有“s”。我还需要弄清楚是否应该打印下一个瓶子作为数字，或者应该打印字符串“没有更多”（当 `next_bottle` 为 `0` 时）。为 `s1`、`s2` 和 `num_next` 选择值都涉及 *二进制* 决策，这意味着它们是在两个值之间的选择，所以我发现使用 `if` 表达式是最好的。

这个函数通过了 `test_verse()` 测试，所以我可以继续使用它来生成歌曲。

### 11.3.4 遍历诗行

我可以使用 `for` 循环进行倒计时并 `print()` 每个函数 `verse()`：

```
>>> for n in range(3, 0, -1):
...     print(verse(n))
...
3 bottles of beer on the wall,
3 bottles of beer,
Take one down, pass it around,
2 bottles of beer on the wall!
2 bottles of beer on the wall,
2 bottles of beer,
Take one down, pass it around,
1 bottle of beer on the wall!
1 bottle of beer on the wall,
1 bottle of beer,
Take one down, pass it around,
No more bottles of beer on the wall!
```

这几乎是正确的，但我们需要在所有诗行之间插入两个换行符。我可以使用 `end` 选项来 `print` 包括两个换行符的所有大于 1 的值：

```
>>> for n in range(3, 0, -1):
...     print(verse(n), end='\n' * (2 if n > 1 else 1))
...
3 bottles of beer on the wall,
3 bottles of beer,
Take one down, pass it around,
2 bottles of beer on the wall!

2 bottles of beer on the wall,
2 bottles of beer,
Take one down, pass it around,
1 bottle of beer on the wall!

1 bottle of beer on the wall,
1 bottle of beer,
Take one down, pass it around,
No more bottles of beer on the wall!
```

我更愿意使用 `str.join()` 方法在 `list` 中的项目之间插入两个换行符。我的项目是诗行，我可以将一个 `for` 循环转换成如图 11.5 所示的列表推导式。

![图 11-5](img/11-5.png)

图 11.5 `for` 循环与列表推导式的比较

```
>>> verses = [verse(n) for n in range(3, 0, -1)]
>>> print('\n\n'.join(verses))
3 bottles of beer on the wall,
3 bottles of beer,
Take one down, pass it around,
2 bottles of beer on the wall!

2 bottles of beer on the wall,
2 bottles of beer,
Take one down, pass it around,
1 bottle of beer on the wall!

1 bottle of beer on the wall,
1 bottle of beer,
Take one down, pass it around,
No more bottles of beer on the wall!
```

这是一个很好的解决方案，但我希望你们开始注意到我们将反复看到的模式：将函数应用于序列的每个元素，这正是 `map()` 所做的！如图 11.6 所示，我们的列表推导式可以使用 `map()` 非常简洁地重写。

![图 11-6](img/11-6.png)

图 11.6 列表推导式可以用 `map()` 替换。它们都返回一个新的 `list`。

在我们这个例子中，我们的序列是一个递减的 `range()` 数列，我们希望将 `verse()` 函数应用于每个数字并收集结果诗行。这就像第八章中提到的喷漆间想法，其中函数“painted”汽车“蓝色”是通过在字符串开头添加单词“blue”来实现的。当我们想要将一个函数应用于序列中的每个元素时，我们可能会考虑使用 `map()` 对代码进行重构：

```
>>> verses = map(verse, range(3, 0, -1))
>>> print('\n\n'.join(verses))
3 bottles of beer on the wall,
3 bottles of beer,
Take one down, pass it around,
2 bottles of beer on the wall!

2 bottles of beer on the wall,
2 bottles of beer,
Take one down, pass it around,
1 bottle of beer on the wall!

1 bottle of beer on the wall,
1 bottle of beer,
Take one down, pass it around,
No more bottles of beer on the wall!
```

每当我需要使用某个函数转换一系列项目时，我总是先思考如何处理其中的一个项目。我发现，用单个输入编写和测试一个函数比用可能非常庞大的操作列表要容易得多。列表推导式通常被认为是更“Pythonic”的，但我更倾向于使用 `map()`，因为它通常涉及更短的代码。如果你在互联网上搜索“python list comprehension map”，你会发现有些人认为列表推导式比 `map()` 更容易阅读，但 `map()` 可能会稍微快一些。我不会说哪种方法比另一种方法更好。这完全取决于个人喜好或与队友的讨论。

如果你想要使用`map()`，请记住它需要一个*函数*作为第一个参数，然后是一个元素序列，这些元素将成为函数的参数。`verse()`函数（你已经测试过了！）是第一个参数，`range()`提供列表。`map()`函数将把`range()`的每个元素作为参数传递给`verse()`函数，如图 11.7 所示。结果是包含所有这些函数调用返回值的新列表。许多`for`循环都可以更好地写成映射函数到参数列表！

![图片](img/11-7.png)

图 11.7 `map()`函数将使用`range()`函数产生的每个元素调用`verse()`函数。完全是函数的堆叠。

### 11.3.5 1,500 种其他解决方案

| 实际上，有数百种解决这个问题的方法。“99 瓶啤酒”网站([www.99-bottles-of-beer.net](http://www.99-bottles-of-beer.net))声称有 1,500 种不同语言的变体。将你的解决方案与其他人进行比较。虽然程序可能很 trivial，但它使我们能够探索一些真正有趣的 Python、测试和算法思想。 | ![图片](img/11-unnumb-6.png) |
| --- | --- |

## 11.4 进一步探索

+   将阿拉伯数字（1、2、3）替换为文本（one、two、three）。

+   添加一个`--step`选项（正整数，默认`1`），允许用户跳过数字，例如每隔两个或五个数字。

+   添加一个`--reverse`标志来反转诗的顺序，从上往下计数而不是从下往上。

## 摘要

+   测试驱动开发（TDD）对于开发可靠、可重复的代码至关重要。测试还赋予你重构代码的自由（重新组织并改进它以提高速度或清晰度），因为你始终可以验证你的新版本仍然可以正常工作。当你编写代码时，始终编写测试！

+   如果你交换`start`和`stop`并提供一个可选的第三个`step`值`-1`，`range()`函数将倒序计数。

+   循环`for`通常可以用列表推导式或`map()`来替换，以获得更短、更简洁的代码。

***

1 一位计算机科学教授曾在办公时间告诉我要处理 0、1 和*n*（无穷大）的情况，这始终让我印象深刻。
