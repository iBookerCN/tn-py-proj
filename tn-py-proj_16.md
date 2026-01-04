# 15 肯塔基修士：更多正则表达式

| 我在美国南部长大，那里我们倾向于省略以“ing”结尾的单词的最后一个“g”，比如用“cookin’”而不是“cooking”。我们还说“y’all”作为第二人称复数代词，这很有道理，因为标准英语缺少一个独特的词来表示这个。在这个练习中，我们将编写一个名为 friar.py 的程序，它将接受一些输入作为单个位置参数，并通过将两个音节以“ing”结尾的单词的最后一个“g”替换为撇号（'）以及将“you”改为“y’all”来转换文本。诚然，我们无法知道我们是在改变第一人称还是第二人称的“you”，但这仍然是一个有趣的挑战。 | ![](img/15-unnumb-1.png)  |
| --- | --- |

图 15.1 是一个字符串图，它将帮助你看到输入和输出。当没有参数或使用`-h`或`--help`标志运行时，你的程序应该显示以下用法说明：

```
$ ./friar.py -h
usage: friar.py [-h] text

Southern fry text

positional arguments:
  text        Input text or file

optional arguments:
  -h, --help  show this help message and exit
```

![](img/15-1.png)

图 15.1 我们的程序将修改输入文本，使其带有南方口音。

我们只会改变带有*两个音节*的“-ing”单词，所以“cooking”变成“cookin’”，但“swing”将保持不变。我们识别两个音节“-ing”单词的启发式方法是检查单词中“-ing”结尾之前的部分，看看它是否包含元音，在这个例子中包括“y”。我们可以将“cooking”分成“cook”和“ing”，因为“cook”中有一个“o”，所以我们应该去掉最后的“g”：

```
$ ./friar.py Cooking
Cookin'
```

当我们从“swing”中移除“ing”时，我们剩下的是“sw”，它不包含元音，所以它将保持不变：

```
$ ./friar.py swing
swing
```

当将“you”改为“y’all”时，请注意保持第一个字母的大小写不变。例如，“You”应该变成“Y’all”：

```
$ ./friar.py you
y'all
$ ./friar.py You
Y'all
```

与之前的几个练习一样，输入可能指定了一个文件，在这种情况下，你应该读取该文件以获取输入文本。为了通过测试，你需要保留输入的行结构，所以我建议你逐行读取文件。给定这个输入，

```
$ head -2 inputs/banner.txt
O! Say, can you see, by the dawn's early light,
What so proudly we hailed at the twilight's last gleaming -
```

输出应该有相同的换行符：

```
$ ./friar.py inputs/banner.txt | head -2
O! Say, can y'all see, by the dawn's early light,
What so proudly we hailed at the twilight's last gleamin' -
```

对我来说，以这种方式转换文本非常有趣，但也许我只是有点奇怪：

```
$ ./friar.py inputs/raven.txt
Presently my soul grew stronger; hesitatin' then no longer,
“Sir,” said I, “or Madam, truly your forgiveness I implore;
But the fact is I was nappin', and so gently y'all came rappin',
And so faintly y'all came tappin', tappin' at my chamber door,
That I scarce was sure I heard y'all” - here I opened wide the door: -
Darkness there and nothin' more.
```

在这个练习中，你将

|

+   了解更多关于使用正则表达式的信息

+   使用`re.match()`和`re.search()`分别找到锚定到字符串开头或字符串任何位置的图案

+   学习正则表达式中的`$`符号如何将模式锚定到字符串的*末尾*

+   学习如何使用`re.split()`来分割字符串

+   探索如何编写一个手动解决方案来查找两个音节的“-ing”单词或单词“you”

| ![](img/15-unnumb-2.png)  |
| --- |

## 15.1 编写 friar.py

与往常一样，我建议你从`new.py` `friar.py`开始，或者将模板/模板.py 文件复制到 15_friar/friar.py。我建议你从一个简单的程序版本开始，该程序会回显命令行中的输入：

```
$ ./friar.py cooking
cooking
```

或者从一个文件中：

```
$ ./friar.py inputs/blake.txt
Father, father, where are you going?
 Oh do not walk so fast!
Speak, father, speak to your little boy,
 Or else I shall be lost.
```

我们需要逐行逐字地处理输入。你可以使用`str.splitlines()`方法来获取输入的每一行，然后使用`str.split()`方法在空格上拆分行，将其拆分为类似单词的单元。这段代码，

```
for line in args.text.splitlines():
    print(line.split())
```

应该生成以下输出：

```
$ ./friar.py tests/blake.txt
['Father,', 'father,', 'where', 'are', 'you', 'going?']
['Oh', 'do', 'not', 'walk', 'so', 'fast!']
['Speak,', 'father,', 'speak', 'to', 'your', 'little', 'boy,']
['Or', 'else', 'I', 'shall', 'be', 'lost.']
```

如果你仔细观察，处理这些类似单词的单元将会很困难，因为相邻的标点符号仍然附着在单词上，例如`'Father,'`和`'going?'`。在空格上拆分文本是不够的，所以我将向你展示如何使用正则表达式拆分文本。

### 15.1.1 使用正则表达式拆分文本

正如第十四章所述，我们需要`import` `re`来使用正则表达式：

```
>>> import re
```

为了演示目的，我将`text`设置为第一行：

```
>>> text = 'Father, father, where are you going?'
```

默认情况下，`str.split()`在空格上拆分文本。请注意，用于拆分的任何文本都将从结果中缺失，因此这里没有空格：

```
>>> text.split()
['Father,', 'father,', 'where', 'are', 'you', 'going?']
```

你可以向`str.split()`传递一个可选值来指示你想要用于拆分的字符串。如果我们选择逗号，我们将得到三个字符串而不是六个。注意，结果列表中没有逗号，因为那是`str.split()`的参数：

```
>>> text.split(',')
['Father', ' father', ' where are you going?']
```

`re`模块有一个名为`re.split()`的函数，其工作方式类似。我建议你阅读`help(re.split)`，因为这个函数非常强大且灵活。就像我们在第十四章中使用的`re.match()`函数一样，这个函数至少需要一个`pattern`和一个`string`。我们可以使用`re.split()`与逗号一起使用，以获得与`str.split()`相同的输出，并且，像之前一样，结果中没有逗号：

```
>>> re.split(',', text)
['Father', ' father', ' where are you going?']
```

### 15.1.2 简写类

我们寻找的是看起来像“单词”的东西，因为它们由通常出现在单词中的字符组成。那些*不*通常出现在单词中的字符（如标点符号）是我们想要用于拆分的。你之前已经看到，我们可以通过在方括号内放置字面值来创建一个*字符类*，例如`'[aeiou]'`用于元音。如果我们创建一个包含所有非字母字符的字符类会怎样？我们可以这样做：

```
>>> import string
>>> ''.join([c for c in string.printable if c not in string.ascii_letters])
'0123456789!"#$%&\'()*+,-./:;<=>?@[\\]^_`{|}~ \t\n\r\x0b\x0c'
```

这将不是必要的，因为几乎每个正则表达式引擎的实现都定义了简写字符类。表 15.1 列出了一些最常见的简写类以及它们如何以长写形式表示。

表 15.1 正则表达式简写类

| 字符类 | 简写 | 其他写法 |
| --- | --- | --- |
| 数字 | `\d` | `[0123456789]`，`[0-9]` |
| 空白字符 | `\s` | `[ \t\n\r\x0b\x0c]`，与`string.whitespace`相同 |
| 单词字符 | `\w` | `[a-zA-Z0-9_-]` |

注意，正则表达式语法的基本风味被从 Unix 命令行工具如`awk`到像 Perl、Python 和 Java 这样的语言中的正则表达式支持所识别。一些工具为它们的正则表达式添加了扩展，这些扩展可能不会被其他工具理解。例如，曾经有一段时间，Perl 的正则表达式引擎添加了许多新想法，这些想法最终成为了一个被称为“PCRE”（Perl 兼容正则表达式）的方言。并不是所有理解正则表达式的工具都会理解每种正则表达式的风味，但在我多年的正则表达式编写和使用经验中，我很少遇到这个问题。

简写`\d`表示任何*数字*，等同于`'[0123456789]'`。我可以使用`re.search()`方法在字符串的任何位置查找任何数字。在下面的例子中，它会在字符串`'abc123!'`中找到字符`'1'`，因为这是字符串中的第一个数字（见图 15.2）：

```
>>> re.search('\d', 'abc123!')
<re.Match object; span=(3, 4), match='1'>
```

![图片](img/15-2.png)

图 15.2 数字简写将匹配任何单个数字。

这与使用长版本相同（见图 15.3）：

```
>>> re.search('[0123456789]', 'abc123!')
<re.Match object; span=(3, 4), match='1'>
```

![图片](img/15-3.png)

图 15.3 我们也可以创建一个包含所有数字的字符类。

它也等同于使用字符范围`'[0-9]'`的版本（见图 15.4）：

```
>>> re.search('[0-9]', 'abc123!')
<re.Match object; span=(3, 4), match='1'>
```

![图片](img/15-4.png)

图 15.4 字符类可以使用一系列连续的值，如 0-9。

要找到一行中的*一个或多个连续的数字*，请添加加号（见图 15.5）：

```
>>> re.search('\d+', 'abc123!')
<re.Match object; span=(3, 6), match='123'>
```

![图片](img/15-5.png)

图 15.5 加号意味着匹配前面表达式的*一个或多个*。

`\w`简写意味着“任何类似单词的字符。”它包括所有的阿拉伯数字，英语字母表中的字母，破折号（`'-'`）和下划线（`'_'`）。字符串中的第一个匹配是`'a'`（见图 15.6）：

```
>>> re.search('\w', 'abc123!')
<re.Match object; span=(0, 1), match='a'>
```

![图片](img/15-6.png)

图 15.6 简写为单词字符的是`\w`。

如果你像图 15.7 中那样添加加号，它将匹配一行中的一个或多个单词字符，包括`abc123`但不包括感叹号（`!`）：

```
>>> re.search('\w+', 'abc123!')
<re.Match object; span=(0, 6), match='abc123'>
```

![图片](img/15-7.png)

图 15.7 添加加号以匹配一个或多个单词字符。

### 15.1.3 否定简写类

你可以通过在字符类中立即放置撇号来补充或“否定”一个字符类，如图 15.8 所示。一个或多个不是数字的字符是`'[⁰-9]+'`。有了它，就能找到`'abc'`：

```
>>> re.search('[⁰-9]+', 'abc123!')
<re.Match object; span=(0, 3), match='abc'>
```

![图片](img/15-8.png)

图 15.8 在字符类中紧挨着字符的地方放置一个撇号将否定或补充字符。这个正则表达式匹配非数字。

非数字的简写类`[⁰-9]+`也可以写成`\D+`，如图 15.9 所示：

```
>>> re.search('\D+', 'abc123!')
<re.Match object; span=(0, 3), match='abc'>
```

![图片](img/15-9.png)

图 15.9 简写`\D+`匹配一个或多个非数字。

非单词字符的简写是`\W`，它将匹配感叹号（见图 15.10）：

```
>>> re.search('\W', 'abc123!')
<re.Match object; span=(6, 7), match='!'>
```

![图片](img/15-10.png)

图 15.10 `\W`将匹配任何不是字母、数字、下划线或破折号的字符。

表 15.2 总结了这些简写类以及它们如何扩展。

表 15.2 否定正则表达式简写类

| 字符类 | 简写 | 其他写法 |
| --- | --- | --- |
| 非数字 | `\D` | `[⁰¹²³⁴⁵⁶⁷⁸⁹]`, `[⁰-9]` |
| 非空白字符 | `\S` | `[^ \t\n\r\x0b\x0c]` |
| 非单词字符 | `\W` | `[^a-zA-Z0-9_-]` |

### 15.1.4 使用 re.split() 和捕获的正则表达式

我们可以使用 `\W` 作为 `re.split()` 的参数：

```
>>> re.split('\W', 'abc123!')
['abc123', '']
```

注意，如果我们在程序中的正则表达式中使用 `'\W'`，Pylint 会抱怨，返回消息“字符串中的异常反斜杠：`'\W'`。字符串常量可能缺少 `r` 前缀。”我们可以使用 `r` 前缀来创建一个“原始”字符串，其中 Python 不会像解释 `\n` 为换行符或 `\r` 为回车符那样解释 `\W`。从现在开始，我将使用 r-string 语法来创建原始字符串。

然而，有一个问题，因为 `re.split()` 的结果 *省略了匹配模式的字符串*。这里我们丢失了感叹号！如果我们仔细阅读 `help(re.split)`，我们可以找到解决方案：

如果在 [模式] 中使用 **捕获括号**，那么模式中所有组的文本也将作为结果列表的一部分返回。

在第十四章中，我们使用了捕获括号来告诉正则表达式引擎“记住”某些模式，比如辅音(s)、元音以及单词的其余部分。当正则表达式匹配时，我们能够使用 `match.groups()` 来检索由模式找到的字符串。在这里，我们将使用括号围绕模式来 `re.split()`，这样匹配模式的字符串也将被返回：

```
>>> re.split(r'(\W)', 'abc123!')
['abc123', '!', '']
```

如果我们在 `text` 上尝试这样做，结果是匹配和不匹配正则表达式的字符串的 `list`：

```
>>> re.split(r'(\W)', text)
['Father', ',', '', ' ', 'father', ',', '', ' ', 'where', ' ', 'are', ' ', 'you', ' ', 'going', '?', '']
```

我想通过在正则表达式中添加 `+` 来将所有非单词字符组合在一起（见图 15.11）：

```
>>> re.split(r'(\W+)', text)
['Father', ', ', 'father', ', ', 'where', ' ', 'are', ' ', 'you', ' ', 'going', '?', '']
```

![](img/15-11.png)

图 15.11 `re.split()` 函数可以使用捕获的正则表达式返回匹配正则表达式和不匹配的部分。

这真是太酷了！现在我们有了处理每个 *实际* 单词及其之间位的方法。

### 15.1.5 编写 fry() 函数

我们下一步要编写一个函数，该函数将决定是否以及如何修改 **仅一个单词**。也就是说，我们不会考虑如何一次性处理所有文本，而是会考虑一次处理一个单词。我们可以称这个函数为 `fry()`。

为了帮助我们思考这个函数应该如何工作，让我们先编写 `test_fry()` 函数和实际 `fry()` 函数的存根，该存根只包含单个命令 `pass`，它告诉 Python 不做任何事情。为了开始这个，你可以将以下内容粘贴到你的程序中：

```
def fry(word):
    pass                                   ①

def test_fry():                            ②
    assert fry('you') == "y'all"           ③
    assert fry('You') == "Y'all"           ④
    assert fry('fishing') == "fishin'"     ⑤
    assert fry('Aching') == "Achin'"       ⑥
    assert fry('swing') == "swing"         ⑦
```

① `pass` 是一种什么也不做的做法。你可以称之为“无操作”或“NO-OP”，它看起来有点像“NOPE”，这也是另一种记住它什么也不做的记忆方法。我们只是将这个 `fry()` 函数定义为占位符，这样我们就可以编写测试。

② `test_fry()`函数将通过我们期望改变或不变的单词。我们无法检查每个单词，所以我们将依赖于抽查主要情况。

③ “you”这个词应该变成“y’all”。

④ 确保保留单词的大写形式。

⑤ 这是一个双音节“-ing”词，应该通过去掉最后的“g”来改为撇号形式。

⑥ 这是一个以元音开头的双音节“-ing”词，也应该同样进行修改。

⑦ 这是一个单音节“-ing”词，不应该改变。

现在运行`pytest` `friar.py`来查看，正如预期的那样，测试将失败：

```
=================================== FAILURES ===================================
___________________________________ test_fry ___________________________________

    def test_fry():
>       assert fry('you') == "y'all"       ①
E       assert None == "y'all"             ②
E        +  where None = fry('you')

friar.py:47: AssertionError
=========================== 1 failed in 0.08 seconds ===========================
```

① 第一个测试失败了。

② `fry('you')`的结果是 None，这不等于“y’all”。

让我们把我们的`fry()`函数修改一下来处理这个字符串：

```
def fry(word):
    if word == 'you':
        return "y'all"
```

现在让我们再次运行我们的测试：

```
=================================== FAILURES ===================================
___________________________________ test_fry ___________________________________

    def test_fry():
        assert fry('you') == "y'all"     ①
>       assert fry('You') == "Y'all"     ②
E       assert None == "Y'all"           ③
E        +  where None = fry('You')

friar.py:49: AssertionError
=========================== 1 failed in 0.16 seconds ===========================
```

① 现在第一个测试通过了。

② 第二个测试失败，因为“You”是大写的。

③ 函数返回了 None，但应该返回“Y’all”。

让我们处理这些问题：

```
def fry(word):
    if word == 'you':
        return "y'all"
    elif word == 'You':
        return "Y'all"
```

如果你现在运行测试，你会看到前两个测试通过；然而，我肯定对这个解决方案不满意。代码中已经有很多重复的部分。我们能找到一个更优雅的方式来匹配“you”和“You”，并且仍然返回正确的大写答案吗？是的，我们可以！

```
def fry(word):
    if word.lower() == 'you':
        return word[0] + "'all"
```

更好的是，我们可以写一个正则表达式！在“you”和“You”之间有一个区别——即“y”或“Y”，我们可以使用字符类`'[yY]'`来表示（见图 15.12）。这将匹配小写版本：

```
>>> re.match('[yY]ou', 'you')
<re.Match object; span=(0, 3), match='you'>
```

![图 15-12](img/15-12.png)

图 15.12 我们可以使用字符类来匹配小写和大写的 Y。

它也会匹配大写版本（见图 15.13）：

```
>>> re.match('[yY]ou', 'You')
<re.Match object; span=(0, 3), match='You'>
```

![图 15-13](img/15-13.png)

图 15.13 这个正则表达式将匹配“you”和“You”。

现在我们想在返回值中重用初始字符（无论是“y”还是“Y”）。我们可以通过将其放入括号中来*捕获*它。尝试使用这个想法重写你的`fry()`函数，并在通过前两个测试后再继续：

```
>>> match = re.match('([yY])ou', 'You')
>>> match.group(1) + "'all"
"Y'all"
```

下一步是处理像“fishing”这样的单词：

```
=================================== FAILURES ===================================
___________________________________ test_fry ___________________________________

    def test_fry():
        assert fry('you') == "y'all"
        assert fry('You') == "Y'all"
>       assert fry('fishing') == "fishin'"       ①
E       assert None == "fishin'"                 ②
E        +  where None = fry('fishing')

friar.py:52: AssertionError
=========================== 1 failed in 0.10 seconds ===========================
```

① 第三个测试失败了。

② `fry('fishing')`的返回值是 None，但预期的值是“fishin’”。

我们如何识别以“ing”结尾的单词？使用`str.endswith()`函数：

```
>>> 'fishing'.endswith('ing')
True
```

一个用于在字符串末尾查找“ing”的正则表达式会在表达式的末尾使用`$`（发音为“美元”）来*锚定*表达式，使其与字符串的末尾对齐（见图 15.14）：

```
>>> re.search('ing$', 'fishing')
<re.Match object; span=(4, 7), match='ing'>
```

![图 15-14](img/15-14.png)

图 15.14 美元符号表示单词的结束。

如图 15.15 所示，我们可以使用字符串切片来获取最后一个索引`-1`之前的所有字符，然后添加一个撇号。

将以下内容添加到你的`fry()`函数中，看看你能通过多少测试：

```
if word.endswith('ing'):
    return word[:-1] + "'"
```

![图 15-15](img/15-15.png)

图 15.15 使用字符串切片获取最后一个字母之前的所有字母并添加撇号。

或者你可以在正则表达式中使用一个分组来捕获单词的前半部分（见图 15.16）：

```
>>> match = re.search('(.+)ing$', 'fishing')
>>> match.group(1) + "in'"
"fishin'"
```

![图 15-16](img/15-16.png)

图 15.16 使用捕获组以便我们可以访问匹配的字符串

你应该能够得到这样的结果：

```
=================================== FAILURES ===================================
___________________________________ test_fry ___________________________________

    def test_fry():
        assert fry('you') == "y'all"
        assert fry('You') == "Y'all"
        assert fry('fishing') == "fishin'"
        assert fry('Aching') == "Achin'"
>       assert fry('swing') == "swing"        ①
E       assert "swin'" == 'swing'             ②
E         - swin'                             ③
E         ?     ^
E         + swing
E         ?     ^

friar.py:59: AssertionError
=========================== 1 failed in 0.10 seconds ===========================
```

① 这个测试失败了。

② fry('swing')的结果是“swin'”，但它应该是“swing”。

③ 有时测试结果能够突出显示失败的确切点。这里你被展示出有一个撇号（'）而不是应该有的“g”。

我们需要一种方法来识别有两个音节的单词。我之前提到我们将使用一种启发式方法，该方法查找单词“ing”结尾部分之前的元音`'[aeiouy]'`，如图 15.17 所示。另一个正则表达式可以做到这一点：

```
>>> match = re.search('(.+)ing$', 'fishing')        ①
>>> first = match.group(1)                          ②
>>> re.search('[aeiouy]', first)                    ③
<re.Match object; span=(1, 2), match='i'>           ④
```

① 正则表达式中的(.+)将匹配并捕获一个或多个紧跟“ing”字符的任何字符。re.search()的返回值将是一个 re.Match 对象，如果找到了模式，或者 None，表示没有找到。

② 我们知道这里将有一个匹配值，所以我们可以使用 match.group(`1`)来获取第一个捕获组，它将是“ing”之前立即的任何内容。在实际代码中，我们应该检查 match 是否不是 None，否则尝试在 None 上执行 group 方法会引发异常。

③ 我们可以在字符串的前部分使用 re.search()来查找元音。

④ 由于 re.search()的返回值是一个 re.Match 对象，我们知道第一部分有一个元音，所以这个单词看起来有两个音节。

![](img/15-17.png)

图 15.17 寻找以“ing”结尾的双音节词的一种可能方法是查找单词前部分的元音。

如果单词匹配这个测试，则返回将最终“g”替换为撇号的单词；否则，返回未更改的单词。我建议你完成所有`test_fry()`测试后再继续。

### 15.1.6 使用 fry()函数

现在你的程序应该能够

1.  从命令行或文件读取输入

1.  逐行读取输入

1.  将每一行拆分为单词和非单词

1.  `fry()`任何单个单词

下一步是将`fry()`函数应用于所有类似单词的单元。我希望你能看到一种熟悉的模式出现——将函数应用于列表的所有元素！你可以使用一个`for`循环：

```
for line in args.text.splitlines():                   ①
    words = []                                        ②
    for word in re.split(r'(\W+)', line.rstrip()):    ③
        words.append(fry(word))                       ④
    print(''.join(words))                             ⑤
```

① 使用 str.splitlines()保留 args.text 中的换行结构。

② 创建一个 words 变量来存储转换后的单词。

③ 将每一行拆分为单词和非单词。

④ 将炸过的单词添加到 words 列表中。

⑤ 打印一个由连接的单词组成的新字符串。

（或者类似的东西）应该足够好，可以通过测试。一旦你有一个版本可以工作，看看你是否可以将其重写为列表推导式和`map()`。

好吧！现在是时候全力以赴写这个了。

## 15.2 解决方案

这让我想起了罗宾汉的伙伴弗莱尔·图克被诺丁汉郡长逮捕的时候。弗莱尔被判在油中煮沸，他回答说“你不能煮我，我是一个修士！”

```
#!/usr/bin/env python3
"""Kentucky Friar"""

import argparse
import os
import re

# --------------------------------------------------
def get_args():
    """get command-line arguments"""
    parser = argparse.ArgumentParser(
        description='Southern fry text',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('text', metavar='text', help='Input text or file')

    args = parser.parse_args()

    if os.path.isfile(args.text):                                      ①
        args.text = open(args.text).read()

    return args

# --------------------------------------------------
def main():
    """Make a jazz noise here"""

    args = get_args()                                                  ②

    for line in args.text.splitlines():                                ③
        print(''.join(map(fry, re.split(r'(\W+)', line.rstrip()))))    ④

# --------------------------------------------------
def fry(word):                                                         ⑤
    """Drop the `g` from `-ing` words, change `you` to `y'all`"""

    ing_word = re.search('(.+)ing$', word)                             ⑥
    you = re.match('([Yy])ou$', word)                                  ⑦

    if ing_word:                                                       ⑧
        prefix = ing_word.group(1)                                     ⑨
        if re.search('[aeiouy]', prefix, re.IGNORECASE):               ⑩
            return prefix + "in'"                                      ⑪
    elif you:                                                          ⑫
        return you.group(1) + "'all"                                   ⑬

    return word                                                        ⑭

# --------------------------------------------------
def test_fry():                                                        ⑮
    """Test fry"""

    assert fry('you') == "y'all"
    assert fry('You') == "Y'all"
    assert fry('fishing') == "fishin'"
    assert fry('Aching') == "Achin'"
    assert fry('swing') == "swing"

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① 如果参数是文件，则用文件内容替换文本值。

② 获取命令行参数。此时文本值将是命令行文本或文件内容。

③ 使用 str.splitlines()方法来保留输入文本中的换行符。

④ 将通过正则表达式分割的文本片段通过 fry()函数映射，该函数将返回所需修改的单词。使用 str.join()将结果列表转换回字符串以打印。

⑤ 定义一个 fry()函数，该函数将处理一个单词。

⑥ 搜索锚定在单词末尾的“ing”。使用捕获组来记住“ing”之前的字符串部分。

⑦ 从单词的开头搜索“you”或“You”，并将[yY]的交替捕获在组中。

⑧ 检查“ing”的搜索是否返回了匹配项。

⑨ 获取前缀（“ing”之前的部分），它在组号 1 中。

⑩ 在前缀中执行对元音（加上“y”）的不区分大小写的搜索。如果没有找到任何内容，None 将被返回，这在布尔上下文中评估为 False。如果返回了匹配项，则非 None 值将评估为 True。

⑪ 将“in”附加到前缀上并将其返回给调用者。

⑫ 检查“you”的匹配是否成功。

⑬ 返回捕获的第一个字符加上“’all。”

⑭ 否则，返回未更改的单词。

⑮ fry()函数的测试

## 15.3 讨论

再次强调，`get_args()`中没有新的内容，所以我们直接转到将文本拆分为行。在几个先前的练习中，我使用了一种将输入文件读取到`args.text`值的技术。如果输入来自文件，则每行文本之间将有新行分隔。我建议使用`for`循环来处理`str.splitlines()`返回的每一行输入文本以保留输出中的换行符。我还建议你从一个`for`循环开始，以处理`re.split()`返回的每个单词单元：

```
for line in args.text.splitlines():
    words = []
    for word in re.split(r'(\W+)', line.rstrip()):
        words.append(fry(word))
    print(''.join(words))
```

如果我们将第二个`for`循环替换为列表推导式，那么这五行代码可以缩减为两行：

```
for line in args.text.splitlines():
    print(''.join([fry(w) for w in re.split(r'(\W+)', line.rstrip())]))
```

或者，使用`map()`可能会稍微短一些：

```
for line in args.text.splitlines():
    print(''.join(map(fry, re.split(r'(\W+)', line.rstrip()))))
```

另一种稍微提高可读性的方法是使用`re.compile()`函数来编译正则表达式。当你在`for`循环中使用`re.split()`函数时，正则表达式必须每次迭代重新编译。通过首先编译正则表达式，编译只发生一次，所以你的代码（可能只是稍微）更快。更重要的是，我认为这稍微容易阅读一些，而且当正则表达式更复杂时，好处更大：

```
splitter = re.compile(r'(\W+)')
for line in args.text.splitlines():
    print(''.join(map(fry, splitter.split(line.rstrip()))))
```

### 15.3.1 手动编写 fry()函数

当然，你不需要编写一个`fry()`函数。但无论你如何编写解决方案，我希望你为它编写了测试！

以下版本与我之前在章节中提出的一些建议相当接近。这个版本没有使用正则表达式：

```
def fry(word):
    """Drop the `g` from `-ing` words, change `you` to `y'all`"""

    if word.lower() == 'you':                                        ①
        return word[0] + "'all"                                      ②

    if word.endswith('ing'):                                         ③
        if any(map(lambda c: c.lower() in 'aeiouy', word[:-3])):     ④
            return word[:-1] + "'"                                   ⑤
        else:
            return word                                              ⑥

    return word                                                      ⑦
```

① 将单词转换为小写并查看它是否匹配“you。”

② 如果是这样，则返回第一个字符（以保留大小写）加上“’all。”

③ 检查单词是否以“ing”结尾。

④ 检查是否确实有任何元音在“ing”后缀之前的单词中。

⑤ 如果是这样，则返回从最后一个索引加上的撇号之前的单词。

⑥ 否则，返回未改变的单词。

⑦ 如果单词既不是“ing”结尾也不是“you”结尾，则返回其未改变的形式。

让我们花点时间来欣赏 `any()` 函数，因为它是我最喜欢的之一。前面的代码使用 `map()` 来检查每个元音是否存在于“ing”结尾的 `word` 部分中：

```
>>> word = "cooking"
>>> list(map(lambda c: (c, c.lower() in 'aeiouy'), word[:-3]))
[('c', False), ('o', True), ('o', True), ('k', False)]
```

“cooking”的第一个字符是“c”，它不在元音字符串中。接下来的两个字符（“o”）在元音中存在，但“k”不在。

让我们将其简化为仅包含 `True`/`False` 值：

```
>>> list(map(lambda c: c.lower() in 'aeiouy', word[:-3]))
[False, True, True, False]
```

现在我们可以使用 `any` 来告诉我们是否有任何值是 `True`：

```
>>> any([False, True, True, False])
True
```

这与使用 `or` 连接值相同：

```
>>> False or True or True or False
True
```

`all()` 函数仅在所有值都为真时返回 `True`：

```
>>> all([False, True, True, False])
False
```

这与使用 `and` 连接这些值相同：

```
>>> False and True and True and False
False
```

如果一个元音出现在 `word` 的第一部分，我们就确定这是一个（可能是）双音节词，并且我们可以返回将最后的“g”替换为撇号的 `word`。否则，我们返回未改变的 `word`：

```
if any(map(lambda c: c.lower() in 'aeiouy', word[:-3])):
    return word[:-1] + "'"
else:
    return word
```

这种方法工作得很好，但它相当手动，因为我们必须编写相当多的代码来找到我们的模式。

### 15.3.2 使用正则表达式编写 `fry()` 函数

让我们回顾一下使用正则表达式版本的 `fry()` 函数：

```
def fry(word):
    """Drop the `g` from `-ing` words, change `you` to `y'all`"""

    ing_word = re.search('(.+)ing$', word)                  ①
    you = re.match('([Yy])ou$', word)                       ②

    if ing_word:                                            ③
        prefix = ing_word.group(1)                          ④
        if re.search('[aeiouy]', prefix, re.IGNORECASE):    ⑤
            return prefix + "in'"                           ⑥
    elif you:                                               ⑦
        return you.group(1) + "'all"                        ⑧

    return word                                             ⑨
```

① 模式 '(.+)ing$' 匹配一个或多个任何字符后跟“ing”。美元符号将模式锚定到字符串的末尾，因此这是在寻找以“ing”结尾的字符串，但字符串不能仅仅是“ing”，因为它前面至少要有一些内容。括号捕获了“ing”之前的部分。

② `re.match()` 从给定单词的开头开始匹配，它正在寻找一个大小写字母“y”后跟“ou”，然后是字符串的结尾（$）。

③ 如果 `ing_word` 是 `None`，这意味着它没有匹配成功。如果它不是 `None`（所以它是“真值”），这意味着它是一个我们可以使用的 `re.Match` 对象。

④ 前缀是我们在括号中包装的部分。因为它是最先的一组括号，我们可以使用 `ing_word.group(1)` 来获取它。

⑤ 我们使用 `re.search()` 在前缀中搜索任何元音（加上“y”），并且以不区分大小写的方式进行。记住，`re.match()` 会从单词的开头开始匹配，这不是我们想要的。

⑥ 返回前缀加上字符串“in”，以去除最后的“g”。

⑦ 如果对“you”模式的 `re.match()` 失败，则“you”将为 `None`。如果它不是 `None`，则表示匹配成功，“you”是一个 `re.Match` 对象。

⑧ 我们使用括号来捕获第一个字符，以保持大小写。也就是说，如果单词是“You”，我们希望返回“Y’all”。在这里，我们返回第一个组加上字符串“’all”。

⑨ 如果单词既没有匹配到双音节“ing”模式也没有匹配到单词“you”，则返回未改变的单词。

| 我可能已经使用正则表达式有 20 年了，所以这个版本对我来说似乎比手动版本简单得多。你可能感觉不同。如果你是正则表达式的新手，相信我，它们非常值得努力去学习。没有它们，我绝对无法完成我的大部分工作。 | ![图片](img/15-unnumb-15.png) |
| --- | --- |

## 15.4 进一步学习

+   你也可以将“your”替换为“y’all’s”。例如，“你的裤子在哪里？”可以变成“y’all’s 裤子在哪里？”

+   将“准备”或“准备中”改为“fixin’”，例如，“我正在准备吃饭”改为“我 fixin’要吃饭”。同时，将字符串“think”改为“reckon”，例如，“我觉得这个很有趣”改为“我 reckon 这个很有趣。”你也应该将“thinking”改为“reckoning”，然后它应该变成“reckonin’”。这意味着你需要进行两次遍历来更改，或者在一次遍历中找到“think”和“thinking”。

+   为另一种地区方言制作程序的版本。我在波士顿住了一段时间，真的很喜欢一直说“wicked”而不是“very”，就像“IT’S WICKED COLD OUT！”一样。

## 摘要

+   正则表达式可以用来在文本中查找模式。这些模式可能相当复杂，比如在单词字符分组之间非单词字符的分组。

+   `re`模块有一些非常实用的函数，如`re.match()`，用于在文本的开始处查找模式，`re.search()`用于在文本的任何位置查找模式，`re.split()`用于在模式上分割文本，以及`re.compile()`用于编译正则表达式，这样你可以重复使用它。

+   如果你使用捕获括号在`re.split()`的模式上，捕获的分割模式将包含在返回值中。这允许你使用由模式描述的字符串来重建原始字符串。
