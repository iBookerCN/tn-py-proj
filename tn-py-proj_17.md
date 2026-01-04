# 16 破碎器：随机重新排列单词的中间部分

| 你的大脑是一个令人惊讶的硬件和软件的结合体。即使单词顺序混乱，你也能理解它，因为每个单词的首尾字母都相同。你的大脑不会逐个字母阅读，而是读取整个单词。混乱的单词会引导你向下，但你实际上并不是在尝试重新排列字母，对吧？这只是巧合！ | ![图片](img/16-unnumb-1.png) |
| --- | --- |

在本章中，你将编写一个名为 scrambler.py 的程序，该程序将打乱作为参数提供的文本中的每个单词。打乱操作仅适用于有四个或更多字符的单词，并且它仅打乱单词中间的字母，保持首尾字符不变。程序应接受 `-s` 或 `--seed` 选项（一个默认为 `None` 的 `int`），并将其传递给 `random.seed()`。

它应该处理命令行上的文本：

```
$ ./scrambler.py --seed 1 "foobar bazquux"
faobor buuzaqx
```

或者来自文件的文本：

```
$ cat ../inputs/spiders.txt
Don't worry, spiders,
I keep house
casually.
$ ./scrambler.py ../inputs/spiders.txt
D'not wrory, sdireps,
I keep hsuoe
csalluay.
```

图 16.1 显示了一个字符串图，以帮助您思考。

![图片](img/16-1.png)

图 16.1 我们的程序将从命令行或文件中获取输入文本，并将单词中的字母打乱。

在本章中，你将

+   使用正则表达式将文本分割成单词

+   使用 `random.shuffle()` 函数来打乱一个 `list`

+   通过重新排列中间字母而保持首尾字母不变来创建单词的混乱版本

## 16.1 编写 scrambler.py

我建议你首先使用 `new.py` `scrambler.py` 在 16_scrambler 目录中创建程序。或者，你可以将模板/template.py 复制到 16_scrambler/scrambler.py。你可以参考之前的练习，比如第五章中的练习，来回忆如何处理可能为文本或文本文件的定位参数。

当不提供参数或使用 `-h` 或 `--help` 标志时，scrambler.py 应该显示一个用法说明：

```
$ ./scrambler.py -h
usage: scrambler.py [-h] [-s seed] text

Scramble the letters of words

positional arguments:
  text                  Input text or file

optional arguments:
  -h, --help            show this help message and exit
  -s seed, --seed seed  Random seed (default: None)
```

一旦你的程序的使用说明与这个匹配，就按以下方式更改你的 `main()` 定义：

```
def main():
    args = get_args()
    print(args.text)
```

然后验证你的程序是否可以从命令行回显文本：

```
$ ./scrambler.py hello
hello
```

或者来自输入文件：

```
$ ./scrambler.py ../inputs/spiders.txt
Don't worry, spiders,
I keep house
casually.
```

### 16.1.1 将文本分解成行和单词

与第十五章一样，我们想要通过使用 `str.splitlines()` 保留输入文本的换行符：

```
for line in args.text.splitlines():
    print(line)
```

如果我们在读取 spiders.txt 俳句，这是第一行：

```
>>> line = "Don't worry, spiders,"
```

我们需要将 `line` 分解成单词。在第六章中，我们使用了 `str.split()`，但这种方法会将标点符号粘附在我们的单词上--`worry` 和 `spiders` 都有逗号：

```
>>> line.split()
["Don't", 'worry,', 'spiders,']
```

在第十五章中，我们使用了 `re.split()` 函数和正则表达式 `(\W+)` 来根据一个或多个非单词字符分割文本。让我们试试：

```
>>> re.split('(\W+)', line)
['Don', "'", 't', ' ', 'worry', ', ', 'spiders', ',', '']
```

这不会起作用，因为它将 `Don’t` 分成了三部分：`Don`、`'` 和 `t`。

也许我们可以使用 `\b` 来在 *单词边界* 上断开。注意，我们不得不在第一个引号前加上 `r''`，即 `r'\b'`，以表示它是一个“原始”字符串。

这仍然不起作用，因为`\b`认为撇号是一个单词边界，因此将缩合词分割：

```
>>> re.split(r'\b', "Don't worry, spiders,")
['', 'Don', "'", 't', ' ', 'worry', ', ', 'spiders', ',']
```

当我在网上搜索一个可以正确分割这个文本的正则表达式时，我在一个 Java 论坛上找到了以下模式。它完美地将*单词*从*非单词*中分离出来：1

```
>>> re.split("(a-zA-Z?)", "Don't worry, spiders,")
['', "Don't", ' ', 'worry', ', ', 'spiders', ',']
```

正则表达式的美妙之处在于它们是一种自己的语言——一种在从 Perl 到 Haskell 的许多其他语言中使用的语言。让我们深入探讨图 16.2 中显示的这个模式。

![](img/16-2.png)

图 16.2 一个将找到包含撇号的单词的正则表达式

### 16.1.2 捕获、非捕获和可选组

在图 16.2 中，你可以看到组可以包含其他组。例如，这里有一个正则表达式可以捕获整个字符串“foobarbaz”以及子字符串“bar”：

```
>>> match = re.match('(foo(bar)baz)', 'foobarbaz')
```

捕获组按其左括号的顺序编号。由于第一个左括号从“f”开始，延伸到“z”，因此是组`1`：

```
>>> match.group(1)
'foobarbaz'
```

第二个左括号从“b”之前开始，延伸到“r”：

```
>>> match.group(2)
'bar'
```

我们也可以通过使用起始序列`(?:`来使一个组*非捕获*。如果我们在这个第二个组上使用这个序列，我们就不再捕获子字符串“bar”：

```
>>> match = re.match('(foo(?:bar)baz)', 'foobarbaz')
>>> match.groups()
('foobarbaz',)
```

非捕获组通常在主要目的是通过在闭括号后放置一个`?`来使其可选时使用。例如，我们可以使“bar”可选，然后匹配“foobarbaz”和

```
>>> re.match('(foo(?:bar)?baz)', 'foobarbaz')
<re.Match object; span=(0, 9), match='foobarbaz'>
```

以及“foobaz”：

```
>>> re.match('(foo(?:bar)?baz)', 'foobaz')
<re.Match object; span=(0, 6), match='foobaz'>
```

### 16.1.3 编译正则表达式

我在第十五章中提到了`re.compile()`函数，作为一次性编译正则表达式成本的方法。每次你使用类似`re.search()`或`re.split()`的东西时，正则表达式引擎都必须将你提供的`str`值解析成它可以理解和使用的格式。这个解析步骤必须在你每次调用函数时发生。当你编译正则表达式并将其分配给变量时，解析步骤是在你调用函数之前完成的，这提高了性能。

我特别喜欢使用`re.compile()`将正则表达式分配给一个有意义的变量名，并在我的代码的多个地方重用正则表达式。因为这个正则表达式相当长且复杂，我认为将它分配给名为`splitter`的变量可以使代码更易于阅读，这将帮助我记住它将如何被使用：

```
>>> splitter = re.compile("(a-zA-Z?)")
>>> splitter.split("Don't worry, spiders,")
['', "Don't", ' ', 'worry', ', ', 'spiders', ',']
```

### 16.1.4 打乱单词

| 现在我们有了处理文本的*行*和*单词*的方法，让我们考虑一下我们如何通过只从*一个单词*开始来打乱单词。你和我需要使用相同的算法来打乱单词，以便通过测试，所以这里有规则：

+   如果单词是三个字符或更短，则返回单词不变。

+   使用字符串切片来复制字符，但不包括第一个和最后一个字符。

+   使用`random.shuffle()`方法来打乱中间的字母。

+   返回新的“单词”通过组合第一、中间和最后一部分。

| ![图片](img/16-unnumb-2.png) |
| --- |

我建议你创建一个名为 `scramble()` 的函数来完成所有这些操作，并为其创建一个测试。你可以自由地将此添加到你的程序中：

```
def scramble(word):                            ①
    """Scramble a word"""
    pass

def test_scramble():
    """Test scramble"""
    state = random.getstate()                  ②
    random.seed(1)                             ③
    assert scramble("a") == "a"                ④
    assert scramble("ab") == "ab"
    assert scramble("abc") == "abc"
    assert scramble("abcd") == "acbd"          ⑤
    assert scramble("abcde") == "acbde"        ⑥
    assert scramble("abcdef") == "aecbdf"
    assert scramble("abcde'f") == "abcd'ef"
    random.setstate(state)                     ⑦
```

① `pass` 是一个无操作（no operation），所以这个函数实际上什么也没做。这只是一个占位符，这样我们就可以编写测试并验证函数是否失败。

② 我们将在下一行通过设置 `random.seed()` 实现的更改将是全局性的。我们希望在测试后恢复状态，因此在这里我们使用 `random.getstate()` 来获取随机模块的当前状态。

③ 将 `random.seed()` 设置为已知值以进行测试。

④ 对于三个字符或更少的单词应返回不变。

⑤ 这个单词看起来没有变化，但这只是因为种子值为 1 时，洗牌并没有最终改变中间字符。

⑥ 现在更明显，单词正在被洗牌。

⑦ 将状态恢复到之前的值。

在 `scramble()` 函数内部，我们将有一个像 “worry” 这样的单词。我们可以使用字符串切片来提取字符串的一部分。由于 Python 从 `0` 开始编号，我们使用 `1` 来表示 *第二个* 字符：

```
>>> word = 'worry'
>>> word[1]
'o'
```

任何字符串的最后一个索引是 `-1`：

```
>>> word[-1]
'y'
```

要获取切片，我们使用 `list[start:stop]` 语法。由于 `stop` 位置不包括在内，我们可以这样获取 `middle`：

```
>>> middle = word[1:-1]
>>> middle
'orr'
```

我们可以 `import` `random` 来获取访问 `random.shuffle()` 函数的权限。与 `list.sort()` 和 `list.reverse()` 方法一样，参数将就地洗牌，函数将返回 `None`。也就是说，你可能想编写如下代码：

```
>>> import random
>>> x = [1, 2, 3]
>>> shuffled = random.shuffle(x)
```

`shuffled` 的值是多少？它是类似 `[3,` `1,` `2]` 的东西，还是 `None`？

```
>>> type(shuffled)
<class 'NoneType'>
```

现在 `shuffled` 的值是 `None`，而 `x` 列表已经就地洗牌（见图 16.3）：

```
>>> x
[2, 3, 1]
```

![图片](img/16-3.png)

图 16.3 `random.shuffle()` 的返回值是 `None`，因此 `shuffled` 被赋值为 `None`。

如果你一直在跟随，结果是我们不能像这样对 `middle` 进行洗牌：

```
>>> random.shuffle(middle)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/Users/kyclark/anaconda3/lib/python3.7/random.py", line 278, in shuffle
    x[i], x[j] = x[j], x[i]
TypeError: 'str' object does not support item assignment
```

`middle` 变量是一个 `str`：

```
>>> type(middle)
<class 'str'>
```

`random.shuffle()` 函数试图直接就地修改一个 `str` 值，但 Python 中的 `str` 值是不可变的。一种解决方案是将 `middle` 转换为 `word` 中字符的新 `list`：

```
>>> middle = list(word[1:-1])
>>> middle
['o', 'r', 'r']
```

那是我们能洗牌的东西：

```
>>> random.shuffle(middle)
>>> middle
['r', 'o', 'r']
```

然后就是创建一个新的字符串，包含原始的第一个字母、洗牌后的中间部分和最后一个字母。我将把这个留给你来完成。

使用 `pytest` 和 `scrambler.py` 来让 Pytest 执行 `test_scramble()` 函数，以查看其是否正确工作。每次修改程序后都要运行此命令。确保程序始终正确编译和运行。一次只做一项更改，然后保存程序并运行测试。

### 16.1.5 洗牌所有单词

正如之前的几个练习一样，我们现在将 `scramble()` 函数应用于所有单词。你能看到熟悉的模式吗？

```
splitter = re.compile("(a-zA-Z?)")
for line in args.text.splitlines():
    for word in splitter.split(line):
        # what goes here?
```

我们已经讨论了如何将函数应用于序列中的每个元素。你可能尝试一个 `for` 循环、列表推导或 `map()`。考虑一下你如何将文本拆分成单词，将它们传递给 `scramble()` 函数，然后将它们重新连接以重建文本。

注意，这种方法会将单词和非单词（每个单词之间的部分）都传递给 `scramble()` 函数。你不想修改非单词，所以你需要一种方法来检查参数看起来像单词。也许是一个正则表达式？

这应该足够你继续了。编写你的解决方案，并使用包含的测试来检查你的程序。

## 16.2 解决方案

对我来说，程序归结为正确分割单词，然后找出 `scramble()` 函数。然后就是应用该函数并重建文本的问题。

```
#!/usr/bin/env python3
"""Scramble the letters of words"""

import argparse
import os
import re
import random

# --------------------------------------------------
def get_args():
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Scramble the letters of words',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('text', metavar='text', help='Input text or file')  ①

    parser.add_argument('-s',                                               ②
                        '--seed',
                        help='Random seed',
                        metavar='seed',
                        type=int,
                        default=None)

    args = parser.parse_args()                                              ③

    if os.path.isfile(args.text):                                           ④
        args.text = open(args.text).read().rstrip()

    return args                                                             ⑤

# --------------------------------------------------
def main():
    """Make a jazz noise here"""

    args = get_args()                                                       ⑥
    random.seed(args.seed)                                                  ⑦
    splitter = re.compile("(a-zA-Z?)")              ⑧

    for line in args.text.splitlines():                                     ⑨
        print(''.join(map(scramble, splitter.split(line))))                 ⑩

# --------------------------------------------------
def scramble(word):                                                         ⑪
    """For words over 3 characters, shuffle the letters in the middle"""

    if len(word) > 3 and re.match(r'\w+', word):                            ⑫
        middle = list(word[1:-1])                                           ⑬
        random.shuffle(middle)                                              ⑭
        word = word[0] + ''.join(middle) + word[-1]                         ⑮

    return word                                                             ⑯

# --------------------------------------------------
def test_scramble():                                                        ⑰
    """Test scramble"""

    random.seed(1)
    assert scramble("a") == "a"
    assert scramble("ab") == "ab"
    assert scramble("abc") == "abc"
    assert scramble("abcd") == "acbd"
    assert scramble("abcde") == "acbde"
    assert scramble("abcdef") == "aecbdf"
    assert scramble("abcde'f") == "abcd'ef"
    random.seed(None)

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① 文本参数可以是命令行上的纯文本或要读取的文件名。

② 种子选项是一个默认为 None 的 int。

③ 获取参数以便我们可以检查文本值。

④ 如果 args.text 指定了现有文件，则将 args.text 的值替换为打开和读取文件内容的值。

⑤ 将参数返回给调用者。

⑥ 获取命令行参数。

⑦ 使用 args.seed 设置 random.seed() 的值。如果 args.seed 是默认的 None，则与未设置种子相同。

⑧ 将编译后的正则表达式保存到变量中。

⑨ 使用 str.splitlines() 保留输入文本中的换行符。

⑩ 使用拆分器将行拆分为一个新列表，该列表将映射()函数输入到打乱()函数中。使用空字符串连接结果列表以创建一个新字符串进行打印。

⑪ 定义一个函数来打乱()单个单词。

⑫ 只有当单词包含单词字符时，才对四个或更多字符的单词进行打乱。

⑬ 将单词的第二个到倒数第二个字符复制到一个名为 middle 的新列表中。

⑭ 打乱中间字母。

⑮ 将单词设置为第一个字符，加上中间部分，加上最后一个字符。

⑯ 返回单词，如果它符合条件，单词可能已被更改。

⑰ 对 scramble() 函数的测试

## 16.3 讨论

`get_args()` 中没有新内容，所以我相信你会理解那段代码。如果你想回顾如何处理来自命令行或文件的 `args.text`，请参阅第五章。

### 16.3.1 处理文本

如本章前面所述，我经常将一个 *编译过的* 正则表达式分配给变量。这里我是用 `splitter` 做的：

```
splitter = re.compile("(a-zA-Z?)")
```

我喜欢使用 `re.compile()` 的另一个原因是，我觉得它可以使我的代码更易读。没有它，我不得不这样写：

```
for line in args.text.splitlines():
    print(''.join(map(scramble, re.split("(a-zA-Z?)", line))))
```

这最终会创建一个 86 个字符宽的代码行，PEP 8 风格指南（www.python.org/dev/peps/pep-0008/）建议我们“将所有行限制在最多 79 个字符。”我发现以下版本更容易阅读：

```
splitter = re.compile("(a-zA-Z?)")
for line in args.text.splitlines():
    print(''.join(map(scramble, splitter.split(line))))
```

你可能仍然觉得代码有些难以理解。图 16.4 展示了数据流：

1.  首先 Python 会将字符串 `"Don’t` `worry,` `spiders,"` 分割。

1.  分隔符创建了一个新列表，包含匹配我们正则表达式的单词和非单词（中间的片段）。

1.  `map()` 函数将 `scramble()` 函数应用于列表的每个元素。

1.  `map()` 的结果是包含每个 `scramble()` 函数应用结果的新列表。

1.  `str.join()` 的结果是一个新的字符串，它是 `print()` 的参数。

![](img/16-4.png)

图 16.4 `map()` 函数中数据流动的可视化

使用 `for` 循环来写这段代码可能看起来像这样：

```
for line in args.text.splitlines():     ①
    words = []                          ②
    for word in splitter.split(line):   ③
        words.append(scramble(word))    ④
    print(''.join(words))               ⑤
```

① 使用 `str.splitlines()` 保留原始行分隔符。

② 对于输入的每一行，创建一个空列表来存储打乱的单词。

③ 使用分隔符拆分行。

④ 将 `scramble(word)` 的结果添加到单词列表中。

⑤ 使用空字符串连接单词，并将结果传递给 `print()`。

因为目标是创建一个新的 `list`，所以最好用列表推导式来写：

```
for line in args.text.splitlines():
    words = [scramble(word) for word in splitter.split(line)]
    print(''.join(words))
```

或者，你可以完全相反的方向，用 `map()` 替换所有的 `for` 循环：

```
print('\n'.join(
    map(lambda line: ''.join(map(scramble, splitter.split(line))),
        args.text.splitlines())))
```

这个最后的解决方案让我想起了我曾经一起工作的一个程序员，他开玩笑地说，“如果写起来难，读起来也应该难！”如果你重新排列代码，这会变得稍微清晰一些。注意，Pylint 会抱怨关于分配 `lambda` 的问题，但我真的不同意这种批评：

```
scrambler = lambda line: ''.join(map(scramble, splitter.split(line)))
print('\n'.join(map(scrambler, args.text.splitlines())))
```

编写正确、经过测试且易于理解的代码，既是一门艺术，也是一种手艺。选择你认为最易读的版本。

### 16.3.2 打乱单词

让我们更仔细地看看我的 `scramble()` 函数。我以使其易于集成到 `map()` 中的方式编写了它：

```
def scramble(word):
    """For words over 3 characters, shuffle the letters in the middle"""
    if len(word) > 3 and re.match(r'\w+', word):         ①
        middle = list(word[1:-1])                        ②
        random.shuffle(middle)                           ③
        word = word[0] + ''.join(middle) + word[-1]      ④

    return word                                          ⑤
```

① 检查给定的单词是否应该打乱。首先，它必须长于三个字符。其次，它必须包含一个或多个单词字符，因为函数将传递“单词”和“非单词”字符串。如果任一检查返回 False，我将返回未更改的单词。使用 r'\w+' 创建一个“原始”字符串。请注意，正则表达式在有或没有原始字符串的情况下都可以正常工作，但 Pylint 会抱怨一个“无效的转义字符”，除非它是原始字符串。

② 将单词的中间部分复制到一个名为 middle 的新列表中。

③ 在原地打乱中间部分。记住，这个函数返回 None。

④ 通过连接第一个字符、打乱的中间部分和最后一个字符来重构单词。

⑤ 返回单词，该单词可能已经被打乱，也可能没有。

## 16.4 进一步探索

+   编写一个程序版本，其中 `scramble()` 函数将中间字母按字母顺序排序，而不是打乱它们。

+   编写一个版本，它反转每个单词而不是打乱它们。

+   编写一个程序来 *解乱码* 文本。为此，你需要有一个英语单词的字典，我已经将其作为输入提供在 inputs/words.txt.zip 中。你需要将乱码文本拆分成单词和非单词，然后比较每个“单词”与你的字典中的单词。我建议你首先将单词作为字母组合（即它们有相同的字母组成/频率）进行比较，然后使用首尾字母来正确定义未乱码的单词。

## 摘要

|

+   我们用来将文本拆分成单词的正则表达式相当复杂，但它也正好给了我们我们需要的东西。如果没有这个部分，编写程序将会显著更加困难。正则表达式虽然复杂且深奥，但它们是一种强大的黑魔法，可以使你的程序变得极其灵活和有用。

+   `random.shuffle()` 函数接受一个 `list`，并且会就地修改。

+   列表推导和 `map()` 经常可以使代码更加紧凑，但过度使用可能会降低可读性。明智地选择。

| ![](img/16-unnumb-3.png)  |
| --- |

* * *

1 我想强调，我的工作中有很大一部分时间是在寻找答案，这些答案既来自我拥有的书籍，也来自互联网！
