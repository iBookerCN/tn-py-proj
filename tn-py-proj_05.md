# 4 跳过五：与字典一起工作

“当我起床时，没有什么能让我沮丧。”

--D. L. Roth

| 在电视剧《火线》的一集中，毒品贩子认为警察正在拦截他们的短信。在犯罪阴谋过程中需要发送电话号码时，贩子会混淆这个号码。他们使用一个我们称之为“跳过五”的算法，因为如果你跳过 5，每个数字都会变成美国电话键盘另一侧的配对数字。在这个练习中，我们将讨论如何使用这个算法加密消息，然后我们将看到如何使用它来解密加密的消息，你明白吗？ | ![图片](img/4-unnumb-1.png)  |
| --- | --- |

如果我们从 1 按钮开始跳过 5，我们就会到达 9。6 跳过 5 变成 4，以此类推。数字 5 和 0 会相互交换。

在这个练习中，我们将编写一个名为 jump.py 的 Python 程序，它将接受一些文本作为位置参数。文本中的每个数字都将使用此算法进行编码。所有非数字文本将保持不变。这里有一些例子：

```
$ ./jump.py 867-5309
243-0751
$ ./jump.py 'Call 1-800-329-8044 today!'
Call 9-255-781-2566 today!
```

你需要某种方式来检查输入文本中的每个字符以识别数字--你将学习如何使用 `for` 循环来做这件事。然后你将看到如何将 `for` 循环重写为“列表推导式”。你需要某种方式将像 1 这样的数字与 9 这样的数字关联起来，等等--你将学习到 Python 中称为“字典”的数据结构，它将允许你做到这一点。

在本章中，你将学习到

+   创建一个字典

+   使用 `for` 循环和列表推导式处理文本，逐字符处理

+   检查字典中是否存在项

+   从字典中检索值

+   打印一个新的字符串，用编码后的值替换数字

在我们开始编写代码之前，你需要了解 Python 的字典。

## 4.1 字典

| Python 字典允许我们将一些“东西”（一个“键”）与另一些“东西”（一个“值”）相关联。实际的字典就是这样做的。如果我们查找像“quirky”这样的词在字典中（[www.merriam-webster.com/dictionary/ quirky](http://www.merriam-webster.com/dictionary/quirky)），我们可以找到一个定义，如图 4.1 所示。我们可以将这个词本身视为“键”，将定义视为“值”。 | ![图片](img/4-unnumb-2.png)  |
| --- | --- |

![图片](img/4-1.png)

图 4.1 你可以通过在字典中查找来找到单词的定义。

字典实际上提供了关于单词的很多信息，例如发音、词性、派生词、历史、同义词、变体拼写、词源、首次使用等。（我真的喜欢字典。）每个属性都有一个值，因此我们也可以将单词的字典条目视为另一个“字典”（见图 4.2）。

![图片](img/4-2.png)

图 4.2 “quirky”的条目可以包含比单个定义更多的内容。

让我们看看如何使用 Python 的字典来超越单词定义。

### 4.1.1 创建字典

| 在电影《蒙提·派森与圣杯》中，亚瑟王和他的骑士们必须穿越死亡之桥。任何想要过桥的人都必须正确回答守护者的三个问题。那些失败的人将被投入永恒的深渊。 | ![](img/4-unnumb-3.png) |
| --- | --- |

让我们骑马前往卡美洛……不，抱歉，让我们创建并使用一个字典来跟踪问题和答案作为键/值对。再次提醒，我希望你打开你的`python3`或 IPython 交互式解释器或 Jupyter 笔记本，并亲自输入以下内容。

兰斯洛特先开始。我们可以使用`dict()`函数为他创建一个空的答案字典。

```
>>> answers = dict()
```

或者我们可以使用空的花括号（两种方法等效）：

```
>>> answers = {}
```

| 守护者的第一个问题是，“你叫什么名字？”兰斯洛特回答，“我叫卡美洛的兰斯洛特爵士。”我们可以通过使用方括号（`[]`--不是花括号！）和字面字符串`'name'`来将键`'name'`添加到`answers`字典中：

```
>>> answers['name'] = 'Sir Lancelot'
```

| ![](img/4-unnumb-4.png) |
| --- |

![](img/4-3.png)

图 4.3 字典被打印在花括号内。键与值之间用冒号分隔。

如果你输入`answers`并在交互式解释器中按 Enter 键，Python 将显示一个花括号结构（见图 4.3），以指示这是一个`dict`：

```
>>> answers
{'name': 'Sir Lancelot'}
```

你可以使用`type()`函数来验证这一点：

```
>>> type(answers)
<class 'dict'>
```

接下来，守护者问道，“你的任务是做什么？”兰斯洛特回答，“寻找圣杯。”让我们将“quest”添加到`answers`中：

```
>>> answers['quest'] = 'To seek the Holy Grail'
```

| 没有返回值来告诉我们发生了什么，所以再次输入`answers`来检查变量，以确保新键/值已添加：

```
>>> answers
{'name': 'Sir Lancelot', 'quest': 'To seek theHoly Grail'}
```

最后，守护者问道，“你最喜欢的颜色是什么？”兰斯洛特回答，“蓝色。” | ![](img/4-unnumb-5.png) |

```
>>> answers['favorite_color'] = 'blue'
>>> answers
{'name': 'Sir Lancelot', 'quest': 'To seek the Holy Grail', 'favorite_color': 'blue'}
```

注意我使用的是“favorite_color”（带下划线）作为键，但我可以使用“favorite color”（带空格）或“FavoriteColor”或“Favorite color，”但每个都会是一个单独且不同的字符串，或键。我更喜欢使用 PEP 8 命名约定来为字典键、变量和函数命名。PEP 8，即“Python 代码风格指南”（[www.python.org/dev/peps/pep-0008/](http://www.python.org/dev/peps/pep-0008/))，建议使用小写名称，单词之间用下划线分隔。

如果你知道所有答案，你可以使用`dict()`函数并按照以下语法创建`answers`，其中你不需要引用键，键与值之间用等号分隔：

```
>>> answers = dict(name='Sir Lancelot', quest='To seek the Holy Grail', favorite_color='blue')
```

或者你可以使用以下语法，使用花括号`{}`，其中键必须引用，并且它们后面跟着一个冒号（`:`）：

```
>>> answers = {'name': 'Sir Lancelot', 'quest': 'To seek the Holy Grail', 'favorite_color': 'blue'}
```

将`answers`字典想象成一个盒子，里面装着键/值对，描述了兰斯洛特的答案（见图 4.4），就像“古怪”字典一样，它包含了关于那个单词的所有信息。

![](img/4-4.png)

图 4.4 就像“古怪”的字典条目一样，Python 字典可以包含许多键/值对。

### 4.1.2 访问字典值

要检索值，您使用方括号内的键名。例如，您可以这样获取`name`：

```
>>> answers['name']
'Sir Lancelot'
```

| 让我们请求他的“年龄”：

```
>>> answers['age']
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError: 'age'
```

如您所见，如果您请求一个不存在的字典键，将会引发一个异常！| ![图片](img/4-unnumb-6.png) |

就像字符串和列表一样，您可以使用`x in y`来首先检查键是否存在于`dict`中：

```
>>> 'quest' in answers
True
>>> 'age' in answers
False
```

| ![图片](img/4-unnumb-7.png) | `dict.get()`方法是一种*安全*的方式来请求一个值：

```
>>> answers.get('quest')
'To seek the Holy Grail'
```

当请求的键不在`dict`中时，它将返回特殊值`None`：

```
>>> answers.get('age')
```

|

这不会打印任何内容，因为 REPL 不会打印`None`，但我们可以检查`type()`。注意，`None`的类型是`NoneType`：

```
>>> type(answers.get('age'))
<class 'NoneType'>
```

| 您可以向`dict.get()`传递一个可选的第二个参数，该参数是如果键不存在时返回的值：

```
>>> answers.get('age', 'NA')
'NA'
```

这对于解决方案来说很重要，因为我们只需要表示 0-9 这些字符。| ![图片](img/4-unnumb-8.png) |

### 4.1.3 其他字典方法

如果您想知道字典“有多大”，`dict`上的`len()`（长度）函数会告诉您有多少键/值对：

```
>>> len(answers)
3
```

`dict.keys()`方法将只给出键：

```
>>> answers.keys()
dict_keys(['name', 'quest', 'favorite_color'])
```

而`dict.values()`将只给出值：

```
>>> answers.values()
dict_values(['Sir Lancelot', 'To seek the Holy Grail', 'blue'])
```

经常我们希望两者都有，所以您可能会看到这样的代码：

```
>>> for key in answers.keys():
...     print(key, answers[key])
...
name Sir Lancelot
quest To seek the Holy Grail
favorite_color blue
```

更简单的方法是使用`dict.items()`方法，它将返回一个包含每个键/值对的新`list`：

```
>>> answers.items()
dict_items([('name', 'Sir Lancelot'), ('quest', 'To seek the Holy Grail'),
('favorite_color', 'blue')])
```

前面的`for`循环也可以使用`dict.items()`方法来编写：

```
>>> for key, value in answers.items():      ①
 ...     print(f'{key:15} {value}')         ②
...
name            Sir Lancelot
quest           To seek the Holy Grail
favorite_color  blue
```

① 将每个键/值对解包到变量 key 和 value 中（见图 4.5）。注意，您不必称它们为 key 和 value。您可以使用 k 和 v 或问题与答案。

② 在 15 个字符宽的左对齐字段中打印键。值按正常方式打印。

![图片](img/4-5.png)

图 4.5 我们可以将`dict.items()`返回的键/值对解包到变量中。

在 REPL 中，您可以执行`help(dict)`来查看所有可用的方法，如`dict.pop()`，它删除一个键/值，或`dict.update()`，它将一个字典与另一个合并。

提示：`dict`中的每个键都是唯一的。

这意味着如果您为给定的键设置两次值，

```
>>> answers = {}
>>> answers['favorite_color'] = 'blue'
>>> answers
{'favorite_color': 'blue'}
```

您将不会有两个条目，而是一个带有*第二个*值的条目：

```
>>> answers['favorite_color'] = 'red'
>>> answers
{'favorite_color': 'red'}
```

键不必是字符串--您也可以使用像`int`和`float`这样的数字类型。您使用的任何值都必须是不可变的。例如，列表不能使用，因为它们是可变的，就像您在上一章中看到的。随着我们进一步学习，您将了解哪些类型是不可变的。

## 4.2 编写 jump.py

现在让我们开始编写我们的程序。你需要在 04_jump_the_five 目录下创建一个名为 jump.py 的程序，这样你就可以使用那里的 test.py 了。图 4.6 显示了输入和输出的示意图。请注意，你的程序只会影响文本中的数字。任何不是数字的内容都将保持不变。

![4-6](img/4-6.png)

图 4.6 jump.py 程序的字符串图。输入文本中的任何数字都将更改为输出文本中的相应数字。

当你的程序没有参数、`-h`或`--help`时，它应该打印一个使用消息：

```
$ ./jump.py -h
usage: jump.py [-h] str

Jump the Five

positional arguments:
  str         Input text

optional arguments:
  -h, --help  show this help message and exit
```

注意，我们将处理“数字”的文本表示，所以字符串`'1'`将被转换为字符串`'9'`。我们不会将实际的整数值`1`更改为整数值`9`。在确定如何在表 4.1 中表示替换时，请记住这一点。

表 4.1 文本中数字字符的编码表

|

```
1 => 9
2 => 8
3 => 7
4 => 6
5 => 0
6 => 4
7 => 3
8 => 2
9 => 1
0 => 5
```

| ![4-table](img/4-table.png) |
| --- |

你会如何使用`dict`来表示这个？尝试在 REPL 中创建一个名为`jumper`的`dict`，包含前面的键/值对，然后看看以下`assert`语句是否会抛出异常。记住，如果语句为`True`，`assert`将返回无内容。

```
>>> assert jumper['1'] == '9'
>>> assert jumper['5'] == '0'
```

接下来，你需要一种方法来遍历每个字符。我建议你使用一个`for`循环，如下所示：

```
>>> for char in 'ABC123':
...     print(char)
...
A
B
C
1
2
3
```

而不是打印`char`，打印`jumper`表中`char`的值，或者打印`char`本身。查看`dict.get()`方法！另外，如果你阅读了`help(print)`，你会看到有一个`end`选项可以替换粘附在末尾的换行符。

这里有一些其他的提示：

+   数字可以出现在文本的任何位置，所以我建议你使用`for`循环逐个字符处理输入。

+   给定任意一个字符，你如何在你的表中查找它？

+   如果字符在你的表中，你如何获取其值（即翻译）？

+   如何在不打印换行的情况下`print()`翻译或值？查看 REPL 中的`help(print)`来了解`print()`的选项。

+   如果你阅读了 Python 的`str`类的`help(str)`，你会看到有一个`str.replace()`方法。你能使用它吗？

在查看解决方案之前，先花时间自己编写程序。使用测试来指导你。

## 4.3 解决方案

这里有一个满足测试的解决方案。在讨论这个第一个版本之后，我会展示一些变体。

```
#!/usr/bin/env python3
"""Jump the Five"""

import argparse

# --------------------------------------------------
def get_args():                                                     ①
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Jump the Five',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('text', metavar='str', help='Input text')   ②

    return parser.parse_args()

# --------------------------------------------------
def main():                                                         ③
    """Make a jazz noise here"""

    args = get_args()                                               ④
    jumper = {'1': '9', '2': '8', '3': '7', '4': '6', '5': '0',     ⑤
              '6': '4', '7': '3', '8': '2', '9': '1', '0': '5'}

    for char in args.text:                                          ⑥
        print(jumper.get(char, char), end='')                       ⑦
    print()                                                         ⑧

# --------------------------------------------------
if __name__ == '__main__':
    main()                                                          ⑨
```

① 首先定义 get_args()函数，这样我在阅读程序时容易找到。

② 定义一个名为“text”的位置参数。

③ 定义一个名为 main()的主函数，程序从这里开始。

④ 从 get_args()获取命令行参数。

⑤ 创建一个查找表字典。

⑥ 处理输入文本中的每个字符。

⑦ 打印“jumper”表中的字符值或字符本身。将“end”值更改为 print()以避免添加换行符。

⑧ 在处理完字符后打印一个换行符。

⑨ 如果程序在“main”命名空间中，则调用`main()`函数。

## 4.4 讨论

让我们将这个程序分解成大的概念，比如我们如何定义参数，定义和使用字典，处理输入文本，以及打印输出。

### 4.4.1 定义参数

如同往常，首先定义`get_args()`函数。程序需要定义一个位置参数。由于我期望一些“文本”，我将参数命名为`'text'`，然后将其分配给一个名为`text`的变量：

```
parser.add_argument('text', metavar='str', help='Input text')
```

虽然这看起来相当明显，但我认为给事物命名以反映其本质非常重要。也就是说，请不要将参数的名称保留为`'positional'`--这并不能描述它*是什么*。

使用`argparse`处理这样一个简单的程序可能看起来有些过度，但它处理了正确*数量*和*类型*的参数验证以及生成帮助文档，所以这是值得努力的。

### 4.4.2 使用字典进行编码

我建议你可以将替换表表示为一个`dict`，其中每个数字`key`在`dict`中都有其对应的`value`。例如，我知道如果我从 1 跳过 5，我应该落在 9 上：

```
>>> jumper = {'1': '9', '2': '8', '3': '7', '4': '6', '5': '0',
...           '6': '4', '7': '3', '8': '2', '9': '1', '0': '5'}
>>> jumper['1']
'9'
```

由于只有 10 个数字需要编码，这可能是编写它的最简单方法。注意，数字被引号包围，因此它们实际上是`str`类型，而不是`int`（整数）。我这样做是因为我将从`str`中读取字符。如果我将它们作为实际数字存储，我必须使用`int()`函数强制转换`str`类型：

```
>>> type('4')
<class 'str'>
>>> type(4)
<class 'int'>
>>> type(int('4'))
<class 'int'>
```

### 4.4.3 以各种方式处理一系列项目

正如你之前看到的，Python 中的字符串和列表在索引方式上很相似。字符串和列表本质上都是元素的序列--字符串是字符的序列，而列表可以是任何东西的序列。

处理任何项目序列（在这里是字符串中的字符）有几种不同的方法。

#### 方法 1：使用 for 循环打印()每个字符

正如我在介绍中建议的，我们可以使用`for`循环处理`text`中的每个字符。首先，我可能首先检查文本中的每个字符是否在`jumper`表中，使用`x in y`结构：

```
>>> text = 'ABC123'
>>> for char in text:
...     print(char, char in jumper)
...
A False
B False
C False
1 True
2 True
3 True
```

注意 当`print()`被赋予多个参数时，它将在每段文本之间放置一个空格。您可以使用`sep`参数来更改这一点。阅读`help(print)`以了解更多信息。

现在，让我们尝试翻译这些数字。我可以使用一个`if`表达式，如果`char`存在，则从`jumper`表中打印值，否则打印`char`：

```
>>> for char in text:
...     print(char, jumper[char] if char in jumper else char)
...
A A
B B
C C
1 9
2 8
3 7
```

检查每个字符确实有些费劲，但这是必要的，因为例如，字母“A”不在`jumper`中。如果我尝试检索该值，我会得到一个异常：

```
>>> jumper['A']
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError: 'A'
```

`dict.get()` 方法允许我在键存在时安全地请求一个值。请求 “A” 不会产生异常，但也不会在 REPL 中显示任何内容，因为它返回 `None` 值：

```
>>> jumper.get('A')
```

如果我们尝试 `print()` 值，会更容易看到：

```
>>> for char in text:
...     print(char, jumper.get(char))
...
A None
B None
C None
1 9
2 8
3 7
```

我可以向 `dict.get()` 提供第二个可选参数，即当键不存在时返回的默认值。在这个程序中，当字符不在 `jumper` 中时，我想打印该字符本身。例如，如果我有 “A”，我想打印 “A”：

```
>>> jumper.get('A', 'A')
'A'
```

但如果我有 “5”，我想打印 “0”：

```
>>> jumper.get('5', '5')
'0'
```

我可以用它来处理所有字符：

```
>>> for char in text:
...     print(jumper.get(char, char))
...
A
B
C
9
8
7
```

我不希望在每个字符后打印换行符，所以我可以使用 `end=''` 来告诉 Python 在 `end` 处放置空字符串而不是换行符。

当我在 REPL 中运行这段代码时，输出看起来会有些奇怪，因为我必须按下 Enter 键来运行 `for` 循环。然后我会剩下 `ABC987`，没有换行符，然后是 `>>>` 提示符：

```
>>> for char in text:
...     print(jumper.get(char, char), end='')
...
ABC987>>>
```

在你的代码中，你将不得不添加另一个 `print()`。

你可以改变在 `end` 处添加的内容，并且你可以不带参数 `print()` 来打印换行符。`print()` 还可以做很多其他非常酷的事情，所以我鼓励你阅读 `help(print)` 并尝试它们。

#### 方法 2：使用 for 循环构建新的字符串

你可以以几种其他方式解决这个问题。虽然探索我们可以用 `print()` 做的所有事情很有趣，但那段代码有点丑陋。我认为创建一个 `new_text` 变量并使用它来调用一次 `print()` 会更干净：

```
def main():
    args = get_args()
    jumper = {'1': '9', '2': '8', '3': '7', '4': '6', '5': '0',
              '6': '4', '7': '3', '8': '2', '9': '1', '0': '5'}
    new_text = ''                                                ①
    for char in args.text:                                       ②
        new_text += jumper.get(char, char)                       ③
    print(new_text)                                              ④
```

① 创建一个空的 new_text 变量。

② 使用相同的 for 循环。

③ 将编码后的数字或原始字符追加到 new_text 中。

④ 打印新的文本。

在这个版本中，我首先将 `new_text` 设置为空字符串：

```
>>> new_text = ''
```

我使用相同的 `for` 循环来处理 `text` 中的每个字符。每次循环迭代，我使用 `+=` 将等式的右侧追加到左侧。`+=` 将右侧的值添加到左侧的变量中：

```
>>> new_text += 'a'
>>> assert new_text == 'a'
>>> new_text += 'b'
>>> assert new_text == 'ab'
```

在右侧，我使用 `jumper.get()` 方法。每个字符将被追加到 `new_text` 中，如图 4.7 所示。

```
>>> new_text = ''
>>> for char in text:
...     new_text += jumper.get(char, char)
...
```

![](img/4-7.png)

图 4.7 `+=` 运算符将右侧的字符串追加到左侧的变量中。

现在，我可以使用新值调用一次 `print()`。

```
>>> print(new_text)
ABC987
```

#### 方法 3：使用 for 循环构建新的列表

这种方法与前面的一种相同，但 `new_text` 不是 `str`，而是一个 `list`：

```
def main():
    args = get_args()
    jumper = {'1': '9', '2': '8', '3': '7', '4': '6', '5': '0',
              '6': '4', '7': '3', '8': '2', '9': '1', '0': '5'}
    new_text = []                                    ①
    for char in args.text:                           ②
        new_text.append(jumper.get(char, char))      ③
    print(''.join(new_text))                         ④
```

① 将 new_text 初始化为一个空列表。

② 遍历文本中的每个字符。

③ 将 jumper.get() 调用的结果追加到 new_text 变量中。

④ 使用空字符串连接 new_text 来创建一个新的字符串以打印。

在我们阅读这本书的过程中，我会不断地提醒你 Python 如何相似地处理字符串和列表。在这里，我使用`new_text`与之前完全相同，从一个空的结构开始，然后为每个字符使其更长。实际上，我可以使用完全相同的`+=`语法而不是`list.append()`方法：

```
for char in args.text:
    new_text += jumper.get(char, char)
```

在`for`循环完成后，我将所有需要重新组合的新字符使用`str.join()`放入一个新的字符串中，然后我可以`print()`它。

#### 方法 4：将 for 循环转换为列表推导式

一个更简短的解决方案使用列表推导式，它基本上是一个位于方括号`[]`中的一行`for`循环，它会产生一个新的`list`（见图 4.8）。

```
def main():
    args = get_args()
    jumper = {'1': '9', '2': '8', '3': '7', '4': '6', '5': '0',
              '6': '4', '7': '3', '8': '2', '9': '1', '0': '5'}
    print(''.join([jumper.get(char, char) for char in args.text]))
```

![图 4.8](img/4-8.png)

图 4.8 列表推导式将生成一个新`list`，其中包含使用`for`语句迭代的结果。

列表推导式是从`for`循环反向读取的，但它包含了所有内容。它只有一行代码，而不是四行！

```
>>> text = '867-5309'
>>> [jumper.get(char, char) for char in text]
['2', '4', '3', '-', '0', '7', '5', '1']
```

你可以使用`str.join()`在空字符串上，将那个`list`转换成一个新的字符串，然后你可以`print()`它：

```
>>> print(''.join([jumper.get(char, char) for char in text]))
243-0751
```

列表推导式的目的是创建一个新的列表，这是我们之前使用`for`循环代码试图做到的。列表推导式更有意义，并且使用的代码行数更少。

#### 方法 5：使用 str.translate()函数

最后一种方法使用`str`类中的一个非常强大的方法来一步改变所有字符：

```
def main():
    args = get_args()
    jumper = {'1': '9', '2': '8', '3': '7', '4': '6', '5': '0',
              '6': '4', '7': '3', '8': '2', '9': '1', '0': '5'}
    print(args.text.translate(str.maketrans(jumper)))
```

`str.translate()`的参数是一个转换表，它描述了每个字符应该如何被转换。这正是`jumper`所做的事情。

```
>>> text = 'Jenny = 867-5309'
>>> text.translate(str.maketrans(jumper))
'Jenny = 243-0751'
```

我将在第八章中更详细地解释这一点。

### 4.4.4 （不）使用 str.replace()

我之前问过你是否可以使用`str.replace()`来改变所有的数字。结果发现你不能，因为你将改变一些值两次，最终它们会回到原始值。

看看我们是如何从这个字符串开始的：

```
>>> text = '1234567890'
```

当你将“1”改为“9”时，现在你有两个 9：

```
>>> text = text.replace('1', '9')
>>> text
'9234567890'
```

这意味着当你尝试将所有的 9 变成 1 时，你最终会得到两个 1。第一个位置上的 1 变成了 9，然后又变回 1：

```
>>> text = text.replace('9', '1')
>>> text
'1234567810'
```

所以如果你逐个数字地遍历“1234567890”并尝试使用`str.replace()`来改变它们，你最终会得到值“1234543215”：

```
>>> text = '1234567890'
>>> for n in jumper.keys():
...     text = text.replace(n, jumper[n])
...
>>> text
'1234543215'
```

但正确编码的字符串是“9876043215”。`str.translate()`函数存在就是为了一步改变所有值，同时不改变不变的字符。

## 4.5 进一步学习

+   尝试创建一个类似的程序，用字符串来编码数字（例如，“5”变成“five”，“7”变成“seven”）。务必在`test.py`中编写必要的测试来检查你的工作！

+   如果将程序的输出反馈到程序中会发生什么？例如，如果你运行`./jump.py` `12345`，你应该得到`98760`。如果你运行`./jump.py` `98760`，你能恢复原始数字吗？这被称为*round-tripping*，这是编码和解码文本的算法中常见的操作。

## 摘要

+   您可以使用 `dict()` 函数或使用空的花括号 (`{}`) 来创建一个新的字典。

+   您可以通过在方括号内使用键或使用 `dict.get()` 方法来检索字典的值。

+   对于名为 `x` 的 `dict`，您可以使用 `'key'` `in` `x` 来判断一个键是否存在。

+   您可以使用 `for` 循环遍历 `str` 的字符，就像您遍历 `list` 的元素一样。您可以将字符串视为字符的列表。

+   `print()` 函数接受可选的关键字参数，如 `end=''`，您可以使用它来在屏幕上打印一个值而不换行。
