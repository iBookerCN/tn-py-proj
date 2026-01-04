# 2 鹰巢：处理字符串

| 警告，你那愚蠢的圆脸小丑！你是这个岗哨的桶匠。你懂我的意思吗，你这笨拙的傻瓜？！啊，你是陆地上的家伙！好吧，那么，你就是船上的瞭望员--系在帆船桅杆顶部的那个小桶。你的任务是观察有趣或危险的事物，比如可以掠夺的船或需要避免的冰山。当你看到像 narwhal 这样的东西时，你应该大声喊出，“Ahoy，船长，*a narwhal* 在左舷前方！”如果你看到章鱼，你会喊出“Ahoy，船长，*an octopus* 在左舷前方！”（我们将假设这个练习中一切都是“在左舷前方”。这是一个很好的地方。） | ![](img/2-unnumb-1.png) |
| --- | --- |

从现在开始，每一章都将提出一个编码挑战，你应该自己完成。我将讨论解决这些问题所需的关键思想，以及如何使用提供的测试来确定程序是否正确。你应该在本地有一个 Git 仓库的副本（参见书中引言中的设置说明），你应该在该章节的目录中编写每个程序。例如，本章的程序应该编写在 02_crowsnest 目录中，那里有程序的测试。

在本章中，我们将开始使用字符串。到本章结束时，你将能够

+   创建一个程序，接受一个位置参数并生成用法文档

+   根据程序的输入创建一个新的输出字符串

+   运行测试套件

你的程序应该命名为 crowsnest.py。它将接受一个位置参数，并将给定的参数打印在“Ahoy”部分中，根据参数是否以辅音或元音开头，打印“a”或“an”。

也就是说，如果输入“narwhal”，它应该这样做：

```
$ ./crowsnest.py narwhal
Ahoy, Captain, a narwhal off the larboard bow!
```

如果输入“octopus”，

```
$ ./crowsnest.py octopus
Ahoy, Captain, an octopus off the larboard bow!
```

这意味着你需要编写一个程序，该程序可以在命令行接受一些输入，确定适当的冠词（“a”或“an”）用于输入，并打印出一个字符串，将这两个值放入“Ahoy”短语中。

## 2.1 开始

你可能已经准备好开始编写程序了！好吧，再等一会儿，四肢公爵。我们需要讨论你如何使用测试来知道你的程序何时在运行，以及你可能如何开始编程。

### 2.1.1 如何使用测试

“最大的老师，失败是。”

--Yoda

在代码仓库中，我包括了将指导你编写程序的测试。在你写下第一行代码之前，我希望你运行这些测试，这样你可以查看第一个失败的测试：

```
$ cd 02_crowsnest
$ make test
```

你也可以用`pytest` `-xv` `test.py`来代替`make` `test`。在输出中，你会看到这样一行：

```
$ pytest -xv test.py
============================= test session starts ==============================
...
collected 6 items

test.py::test_exists FAILED                                              [ 16%] ①
```

① 这个测试失败了。在此之后还有更多的测试，但由于 pytest 的-x 标志，测试在这里停止。

你还会看到很多其他输出，试图说服你预期的文件 crowsnest.py 不存在。学习阅读测试输出本身就是一个技能——它需要大量的练习，所以尽量不要感到不知所措。在我的终端（Mac 上的 iTerm），`pytest`的输出显示颜色和粗体打印以突出关键失败。粗体红色文字通常是我开始的地方，但你的终端可能会有不同的表现。

让我们看看输出。一开始可能看起来有点令人畏惧，但你会习惯于阅读消息并找到你的错误。

```
=================================== FAILURES ===================================
_________________________________ test_exists __________________________________

    def test_exists():                                                           ①
        """exists"""

>       assert os.path.isfile(prg)                                               ②
E       AssertionError: assert False                                             ③
E        +  where False = <function isfile at 0x1086f1310>('./crowsnest.py')
E        +    where <function isfile at 0x1086f1310> = <module 'posixpath' 
from '/Library/Frameworks/Python.framework/Versions/3.8/lib/python3.8/posixpath.py'>.isfile
E        +      where <module 'posixpath' from 
'/Library/Frameworks/Python.framework/Versions/3.8/lib/python3.8/posixpath.py'> = os.path

test.py:22: AssertionError
!!!!!!!!!!!!!!!!!!!!!!!!!! stopping after 1 failures !!!!!!!!!!!!!!!!!!!!!!!!!!! ④
============================== 1 failed in 0.05s ===============================
```

① 这是 test.py 中实际运行的代码。它是一个名为 test_exists()的函数。

② 这行开头的大于号“>”表示错误开始于此行。测试正在检查是否存在名为 crowsnest.py 的文件。如果你还没有创建它，预期它会按预期失败。

③ 这行开头的大写字母“E”是你要阅读的“错误”。理解测试试图告诉你什么非常困难，但本质上./crowsnest.py 文件不存在。

④ 这警告说，在第一次失败之后将不再运行更多测试。这是因为我们使用带有停止在第一次失败时停止测试的标志来运行它。

书中每个程序的第一个测试都检查预期的文件是否存在，所以让我们创建它！

### 2.1.2 使用 new.py 创建程序

为了通过第一个测试，你需要在 test.py 所在的 02_crowsnest 目录内创建一个名为 crowsnest.py 的文件。虽然从头开始编写是完全可行的，但我建议你使用 new.py 程序打印一些你将在每个练习中需要的有用样板代码。

从存储库的顶层，你可以运行以下命令来创建新的程序。

```
$ bin/new.py 02_crowsnest/crowsnest.py
Done, see new script "02_crowsnest/crowsnest.py."
```

如果你不想使用 new.py，你可以复制 template/template.py 程序：

```
$ cp template/template.py 02_crowsnest/crowsnest.py
```

现在，你应该有一个工作程序的轮廓，该程序可以接受命令行参数。如果你不带参数运行你的 new crowsnest.py，它将打印出如下简短的用法说明（注意“用法”是输出的第一个单词）：

```
$ ./crowsnest.py
usage: crowsnest.py [-h] [-a str] [-i int] [-f FILE] [-o] str
crowsnest.py: error: the following arguments are required: str
```

用`./crowsnest.py` `--help`运行它。它还会打印出更长的帮助信息。

注意：这些不是我们程序的正确参数，只是 new.py 提供的默认示例。你需要修改它们以适应这个程序。

### 2.1.3 编写、测试、重复

你刚刚创建了程序，所以你应该能够通过第一个测试。我希望你将发展出的循环是写一小段代码——最多一或两行——然后运行程序或测试以查看你的进度。

让我们再次运行测试：

```
$ make test
pytest -xv test.py
============================= test session starts ==============================
...
collected 6 items

test.py::test_exists PASSED                                              [ 16%] ①
test.py::test_usage PASSED                                               [ 33%] ②
test.py::test_consonant FAILED                                           [ 50%] ③
```

① 预期的文件存在，所以这个测试通过了。

② 程序将响应-h 和--help。帮助信息实际上是不正确的并不重要。测试只是在检查你似乎有一个可以运行并处理帮助标志的程序轮廓。

③ `test_consonant()` 测试失败。这没关系！我们甚至还没有开始编写实际的程序，但至少我们有一个开始的地方。

如你所见，创建一个新的程序`new.py`将使你通过前两个测试：

1.  程序存在吗？是的，你刚刚创建了它。

1.  当你请求帮助时，程序会打印帮助信息吗？是的，你之前没有参数地运行了它，并使用了`--help`标志，你看到了它会生成帮助信息。

现在你有一个可以接受一些参数（但不是正确的参数）的工作程序。接下来，你需要让你的程序接受需要宣布的“独角兽”或“章鱼”值。我们将使用命令行参数来实现这一点。

### 2.1.4 定义你的参数

图 2.1 一定会让你感到震惊，展示了程序的输入（或*参数*）和输出。我们将在这本书的整个过程中使用这些图表来想象代码和数据是如何一起工作的。在这个程序中，输入是一个单词，输出是与正确冠词结合的短语，包含该单词。

![](img/2-1.png)

图 2.1 程序的输入是一个单词，输出是这个单词加上它的正确冠词（以及一些其他内容）。

我们需要修改获取参数的程序部分——名为`get_args()`的合适函数。这个函数使用`argparse`模块来解析命令行参数，而我们的程序需要接受一个单一的、位置参数。如果你不确定“位置参数”是什么，请务必阅读附录，特别是 A.4.1 节。

模板创建的`get_args()`函数将第一个参数命名为`positional`。记住，位置参数是通过它们的顺序定义的，并且不以短横线开头命名。你可以删除除了位置参数`word`之外的所有参数。修改你的程序中的`get_args()`部分，直到它能够打印出这个用法：

```
$ ./crowsnest.py
usage: crowsnest.py [-h] word
crowsnest.py: error: the following arguments are required: word
```

同样，它应该为`-h`或`--help`标志打印更长的用法文档：

```
$ ./crowsnest.py -h
usage: crowsnest.py [-h] word

Crow's Nest -- choose the correct article

positional arguments:
  word        A word                             ①

optional arguments:
  -h, --help  show this help message and exit    ②
```

① 你需要定义一个单词参数。注意，它被列为位置参数。

② `-h` 和 `--help` 标志是由`argparse`自动创建的。你不允许将这些用作选项。它们用于创建你程序的文档。

*不要继续，直到你的用法与前面的匹配！*

当你的程序打印正确的用法时，你可以在`main`函数内部获取`word`参数。修改你的程序，使其能够打印`word`：

```
def main():
    args = get_args()
    word = args.word
    print(word)
```

然后测试它是否工作：

```
$ ./crowsnest.py narwhal
narwhal
```

现在再次运行你的测试。你应该仍然通过两个测试，而第三个测试失败。让我们看看测试失败的原因：

```
=================================== FAILURES ===================================
________________________________ test_consonant ________________________________

    def test_consonant():
        """brigantine -> a brigantine"""

        for word in consonant_words:
            out = getoutput(f'{prg} {word}')                                      ①
>           assert out.strip() == template.format('a', word)                      ②
E           AssertionError: assert 'brigantine' == 'Ahoy, Captai...larboard bow!' ③
E             - brigantine                                                        ④
E             + Ahoy, Captain, a brigantine off the larboard bow!                 ⑤
```

① 现在理解这一行并不是非常重要，但 getoutput() 函数正在运行带有单词的程序。我们将在本章讨论 f-string。程序运行的输出将进入 out 变量，该变量将用于查看程序是否为给定的单词创建了正确的输出。这个函数中的代码没有任何你应该担心能够编写的内容。

② 以“>”开头的行显示了产生错误的代码。程序输出与预期字符串进行比较。由于它不匹配，断言产生了异常。

③ 这行以“E”开头，表示错误。

④ 以连字符（-）开头的行是测试运行时使用参数“brigantine”得到的输出——它返回了单词“brigantine”。

⑤ 以加号（+）开头的行是测试预期的内容：“Ahoy, Captain, a brigantine off the larboard bow!”

因此，我们需要将 `word` 放入“Ahoy”短语中。我们如何做到这一点？

### 2.1.5 连接字符串

将字符串拼接在一起称为*连接*或*拼接*字符串。为了演示，我将直接将一些代码输入到 Python 解释器中。我希望你一起输入。不，真的！输入你看到的一切，并亲自尝试。

打开终端并输入 `python3` 或 `ipython` 以启动交互式解释器。交互式解释器是一个读取-评估-打印-循环——Python 将会读取输入的每一行，评估它，并在循环中打印结果。以下是我系统上的样子：

```
$ python3
Python 3.8.1 (v3.8.1:1b293b6006, Dec 18 2019, 14:08:53)
[Clang 6.0 (clang-600.0.57)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

“>>>” 是你可以输入代码的提示符。记住**不要**输入那部分！要退出交互式解释器，可以输入 `quit()` 或按 Ctrl-D（控制键加上字母 *D*）。

注意：你可能更喜欢使用 Python 的 IDLE（集成开发和学习环境）程序、IPython 或 Jupyter 笔记本来与语言交互。我将在整本书中坚持使用 python3 交互式解释器。

让我们从将变量 `word` 赋值为`'narwhal'`开始。在交互式解释器中，输入 `word` `=` `'narwhal'` 并按回车键：

```
>>> word = 'narwhal'
```

注意，你可以在 `=` 的周围放置任意多（或没有）空格，但传统、可读性（以及帮助你找到代码中错误的工具，如 Pylint 和 Flake8）要求你在两侧使用恰好一个空格。

如果你输入 `word` 并按回车键，Python 将打印 `word` 的当前值：

```
>>> word
'narwhal'
```

现在输入 `werd` 并按回车键：

```
>>> werd
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'werd' is not defined
```

警告：没有 `werd` 变量，因为我们还没有将 `werd` 设置为任何值。使用未定义的变量会导致异常，这会使你的程序崩溃。当你为它赋值时，Python 会愉快地为你创建 `werd`。

我们需要在两个其他字符串之间插入 `word`。`+` 运算符可以用来连接字符串：

```
>>> 'Ahoy, Captain, a ' + word + ' off the larboard bow!'
'Ahoy, Captain, a narwhal off the larboard bow!'
```

如果你将程序更改为 `print()` 该字符串而不是仅仅打印 `word`，你应该能够通过四个测试：

```
test.py::test_exists PASSED                                              [ 16%]
test.py::test_usage PASSED                                               [ 33%]
test.py::test_consonant PASSED                                           [ 50%]
test.py::test_consonant_upper PASSED                                     [ 66%]
test.py::test_vowel FAILED                                               [ 83%]
```

如果你仔细观察失败，你会看到这个：

```
E             - Ahoy, Captain, a aviso off the larboard bow!
E             + Ahoy, Captain, an aviso off the larboard bow!
E             ?                 +
```

我们在`word`之前硬编码了“a”，但实际上我们需要确定是否根据`word`是否以元音字母开头来使用“a”或“an”。我们该如何做到这一点？

### 2.1.6 变量类型

在我们进一步深入之前，我需要稍微退一步，指出我们的`word`变量是一个**字符串**。Python 中的每个变量都有一个**类型**，它描述了它所持有的数据类型。因为我们把`word`的值放在引号中（`'narwhal'`），所以`word`包含一个**字符串**，Python 用名为`str`的类来表示。（**类**是我们可以使用的一组代码和函数。）

`type()`函数会告诉你 Python 认为某个数据是什么类型：

```
>>> type(word)
<class 'str'>
```

无论何时你在单引号（''）或双引号（""）中放置一个值，Python 都会将其解释为`str`：

```
>>> type("submarine")
<class 'str'>
```

警告 如果你忘记了引号，Python 将会寻找一些名为该名称的变量或函数。如果没有名为该名称的变量或函数，将会引发异常：

```
>>> word = narwhal
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'narwhal' is not defined
```

异常很不好，我们将尝试编写避免它们或至少能够优雅地处理它们的代码。

### 2.1.7 获取字符串的一部分

回到我们的问题。我们需要根据`word`的第一个字符是元音字母还是辅音字母，在给定的`word`前放置“a”或“an”。

在 Python 中，我们可以使用方括号和索引来从字符串中获取单个字符。索引是序列中元素的位置数值，我们必须记住索引是从`0`开始的。

|

```
>>> word = 'narwhal'
>>> word[0]
'n'
```

你也可以对字面量字符串值进行索引：

```
>>> 'narwhal'[0]
'n'
```

| ![图片](img/2-unnumb-2.png) |
| --- |

| 因为索引值从 0 开始，这意味着最后一个索引是字符串**长度减一**，这通常很令人困惑。 “narwhal”的长度是 7，但最后一个字符是在索引`6`处找到的：

```
>>> word[6]
'l'
```

| ![图片](img/2-unnumb-3.png) |
| --- |

| 你也可以使用负索引数字从末尾开始计数，所以最后一个索引也是`-1`：

```
>>> word[-1]
'l'
```

| ![图片](img/2-unnumb-4.png) |
| --- |

| 你可以使用**切片表示法** `[start:stop]` 来获取字符范围。`start`和`stop`都是可选的。`start`的默认值是`0`（字符串的开始），而`stop`的值**不包括**在内：

```
>>> word[:3]
'nar'
```

| ![图片](img/2-unnumb-5.png) |
| --- |

`stop`的默认值是字符串的末尾：

```
>>> word[3:]
'whal'
```

在下一章中，你会看到这与切片列表的语法相同。字符串（某种程度上）是字符的列表，所以这并不奇怪。

### 2.1.8 在 REPL 中寻找帮助

`str` 类有很多我们可以用来处理字符串的函数，但它们是什么？编程的大部分内容是知道如何提问和在哪里寻找答案。你可能经常听到的一个常见说法是“RTFM”——阅读详细手册。Python 社区已经创建了大量的文档，所有这些文档都可以在 [`docs.python.org/3/`](https://docs.python.org/3/) 找到。你需要经常查阅文档来提醒自己（并发现）如何使用某些函数。字符串类的文档在这里：[`docs.python.org/3/library/string.html`](https://docs.python.org/3/library/string.html)。

| 我更喜欢直接在 REPL 中阅读文档，在这种情况下，通过输入 `help(str)`：

```
>>> help(str)
```

| ![](img/2-unnumb-6.png) |
| --- |

在 `help` 中，你可以使用键盘上的上箭头和下箭头在文本中上下移动。你也可以按空格键或字母 *F*（有时是 Ctrl-F）跳转到下一页，按字母 *B*（有时是 Ctrl-B）跳转到上一页。你可以通过按 `/` 然后输入你想找到的文本来搜索文档。如果你在搜索后按 *N*（代表“下一个”），你会跳到下一个找到该字符串的地方。要离开帮助，请按 *Q*（代表“退出”）。

### 2.1.9 字符串方法

| 现在我们知道 `word` 是一个字符串 (`str`)，我们就可以调用变量上的所有这些非常有用的方法。（*方法* 是属于变量，如 `word` 的函数。）例如，如果我想大声说出我们有一个独角鲸的事实，我可以用大写字母打印出来。如果我在帮助文档中搜索，我会看到有一个名为 `str.upper()` 的函数。下面是如何 *调用* 或 *执行* 该函数的方法：

```
>>> word.upper()
'NARWHAL'
```

| ![](img/2-unnumb-7.png) |
| --- |

你必须包含括号，`()`，否则你就是在谈论 *函数本身*：

```
>>> word.upper
<built-in method upper of str object at 0x10559e500>
```

这实际上在以后使用像 `map()` 和 `filter()` 这样的函数时会很有用，但就现在而言，我们希望 Python 在变量 `word` 上执行 `str.upper()` 函数，所以我们添加了括号。请注意，该函数返回单词的大写版本，但 *不会* 改变 `word` 的值：

```
>>> word
'narwhal'
```

另有一个名为 `str.isupper()` 的 `str` 函数，其名称有助于你知道这将返回一个真/假类型的答案。让我们试一试：

```
>>> word.isupper()
False
```

我们可以将方法链接在一起，如下所示：

```
>>> word.upper().isupper()
True
```

这很有道理。如果我将 `word` 转换为大写，那么 `word.isupper()` 就会返回 `True`。

| 我觉得 `str` 类没有包含一个获取字符串长度的方法很奇怪。为此，我们必须使用一个单独的函数，称为 `len()`，代表“长度”：

```
>>> len('narwhal')
7
>>> len(word)
7
```

| ![](img/2-unnumb-8.png) |
| --- |

你是自己将这些内容输入到 Python 中的吗？我建议你这样做！在 `str` 的帮助文档中找到其他方法，并尝试使用它们。

### 2.1.10 字符串比较

你现在知道如何通过使用 `word[0]` 来获取 `word` 的第一个字母。让我们将它赋值给变量 `char`：

```
>>> word = 'octopus'
>>> char = word[0]
>>> char
'o'
```

如果你检查新`char`变量的`type()`，它是一个`str`。即使是单个字符，Python 也会将其视为字符串：

```
>>> type(char)
<class 'str'>
```

现在，我们需要弄清楚`char`是元音还是辅音。我们将说字母“a”、“e”、“i”、“o”和“u”构成了我们的“元音”集合。你可以使用`==`来比较字符串：

```
>>> char == 'a'
False
>>> char == 'o'
True
```

注意：在给变量赋值时，如`word = 'narwhal'`，始终使用一个等号（`=`），而在比较两个值时，如`word == 'narwhal'`，使用两个等号（`==`，在我的脑海中，我将其读作“equal-equal”）。第一个是一个改变`word`值的语句，第二个是一个返回`True`或`False`的表达式（见图 2.2）。

![](img/2-2.png)

图 2.2 表达式返回一个值。语句不返回值。

我们需要将我们的`char`与所有的元音进行比较。在这样的比较中，我们可以使用`and`和`or`，并且它们将根据标准的布尔代数进行组合：

```
>>> char == 'a' or char == 'e' or char == 'i' or char == 'o' or char == 'u'
True
```

如果`word`是“Octopus”或“OCTOPUS”会怎样？

```
>>> word = 'OCTOPUS'
>>> char = word[0]
>>> char == 'a' or char == 'e' or char == 'i' or char == 'o' or char == 'u'
False
```

我们是否必须进行 10 次比较才能检查大写版本？如果我们把`word[0]`转换为小写会怎样？记住`word[0]`返回一个`str`，因此我们可以将其他`str`方法链接到它上面：

```
>>> word = 'OCTOPUS'
>>> char = word[0].lower()
>>> char == 'a' or char == 'e' or char == 'i' or char == 'o' or char == 'u'
True
```

确定一个字符`char`是否为元音的一个更简单的方法是使用 Python 的`x in y`构造，这将告诉我们值`x`是否在集合`y`中。我们可以询问字母`'a'`是否在较长的字符串`'aeiou'`中：

```
>>> 'a' in 'aeiou'
True
```

| ![](img/2-unnumb-9.png) |
| --- |

但字母`'b'`不是：

```
>>> 'b' in 'aeiou'
False
```

让我们用这个来测试小写`word`的第一个字符（即`'o'`）：

```
>>> word = 'OCTOPUS'
>>> word[0].lower() in 'aeiou'
True
```

### 2.1.11 条件分支

一旦你弄清楚第一个字母是否为元音，你将需要选择一个冠词。我们将使用一个非常简单的规则：如果单词以元音开头，选择“an”；否则，选择“a。”这忽略了像单词开头的“h”是沉默的情况。例如，我们说“a hat”但“an honor。”我们也不会考虑初始元音有辅音发音的情况，例如在“union”中，“u”听起来像“y”。

我们可以创建一个新的变量`article`，并将其设置为空字符串，然后使用`if`/`else`语句来确定应该放入其中的内容：

```
article = ''                        ①
if word[0].lower() in 'aeiou':      ②
    article = 'an'                  ③
else:                               ④
    article = 'a'                   ④
```

① 将文章初始化为空字符串。

② 检查单词的第一个小写字符是否为元音。

③ 如果第一个字符是元音，将文章设置为“an”。

④ 如果第一个字符不是元音，将文章设置为“a”。

使用`if`表达式（表达式返回值；语句不返回值）可以更简洁地写出这一点。`if`表达式写法稍微有些反常。首先来的是测试（或“谓词”）为`True`时的值，然后是谓词，最后是谓词为`False`时的值（见图 2.3）。

![](img/2-3.png)

图 2.3 `if`表达式将在谓词为`True`时返回第一个值，否则返回第二个值。

这种方法也更安全，因为 `if` 表达式需要 `else`。我们不可能忘记处理两种情况：

```
>>> char = 'o'
>>> article = 'an' if char in 'aeiou' else 'a'
```

让我们验证一下我们是否得到了正确的 `article`：

```
>>> article
'an'
```

### 2.1.12 字符串格式化

现在我们有两个变量，`article` 和 `word`，需要将它们合并到我们的“Ahoy！”短语中。你之前看到，我们可以使用加号（`+`）来连接字符串。从其他字符串创建新字符串的另一种方法是使用 `str.format()` 方法。

要这样做，你需要创建一个带有花括号 `{}` 的字符串模板，这些花括号表示值的占位符。将要替换的值是 `str.format()` 方法的参数，并且它们将按照 `{}` 出现的顺序进行替换（图 2.4）。

![](img/2-4.png)

图 2.4 使用 `str.format()` 方法来扩展字符串中变量的值。

这就是代码的样子：

```
>>> 'Ahoy, Captain, {} {} off the larboard bow!'.format(article, word)
'Ahoy, Captain, an octopus off the larboard bow!'
```

另一种组合字符串的方法是使用特殊的“f-string”，你可以在花括号 `{}` 中直接放置变量。选择哪种方法取决于个人喜好；我倾向于选择这种风格，因为我不必考虑哪个变量与哪一组括号相对应：

```
>>> f'Ahoy, Captain, {article} {word} off the larboard bow!'
'Ahoy, Captain, an octopus off the larboard bow!'
```

| 注意：在某些编程语言中，你必须声明变量的名称以及它将持有的 *类型* 数据。如果一个变量被声明为数字，它永远不能持有不同类型的值，比如字符串。这被称为 *静态类型*，因为变量的类型永远不能改变。Python 是一种 *动态类型* 语言，这意味着你不需要声明变量或变量将持有的数据类型。你可以在任何时候更改值和数据类型。这可能是个好消息，也可能是坏消息。正如哈姆雷特所说：“世间本无善恶，思想使之如此。” | ![](img/2-unnumb-10.png) |
| --- | --- |

### 2.1.13 写作时间

下面是编写解决方案的一些提示：

+   使用 `new.py` 开始你的程序，并在 `get_args()` 中填充一个名为 `word` 的单个位置参数。

+   你可以通过像列表一样索引它来获取单词的第一个字符，`word[0]`。

+   如果你不想检查大小写字母，你可以使用 `str.lower()` 或 `str.upper()` 方法强制输入为一种情况，以检查第一个字符是否为元音或辅音。

+   元音（如果你还记得的话，有五个）比辅音少，所以检查第一个字符是否是那些中的一个可能更容易。

+   你可以使用 `x in y` 语法来检查元素 `x` 是否在集合 `y` 中，这里的集合是一个 `list`。

+   使用 `str.format()` 或 f-strings 将正确的冠词插入到给定的单词中，形成较长的短语。

+   每次更改程序后，运行 `make` `test`（或 `pytest` `-xv` `test.py`）以确保程序编译正确，并且处于正确的轨道。

在翻页并研究我的解决方案之前，现在就开始编写程序吧。别再那么暴躁了，shabaroon！

## 2.2 解决方案

下面是满足测试套件的一种编写程序的方法：

```
#!/usr/bin/env python3
"""Crow's Nest"""

import argparse

# --------------------------------------------------
def get_args():                                                      ①
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(                                ②
        description="Crow's Nest -- choose the correct article",     ③
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)      ④

    parser.add_argument('word', metavar='word', help='A word')       ⑤

    return parser.parse_args()                                       ⑥

# --------------------------------------------------
def main():                                                          ⑦
    """Make a jazz noise here"""

    args = get_args()                                                ⑧
    word = args.word                                                 ⑨
    article = 'an' if word[0].lower() in 'aeiou' else 'a'            ⑩

    print(f'Ahoy, Captain, {article} {word} off the larboard bow!')  ⑪

# --------------------------------------------------
if __name__ == '__main__':                                           ⑫
    main()                                                           ⑬
```

① 定义 get_args()函数来处理命令行参数。我喜欢把它放在第一位，这样我可以在阅读代码时立即看到它。

② 解析器将解析参数。

③ 描述显示在用法中，以描述程序的功能。

④ 在用法中显示每个参数的默认值。

⑤ 定义一个名为 word 的位置参数。

⑥ 解析参数的结果将返回给 main()。

⑦ 在程序开始的地方定义 main()函数。

⑧ args 包含来自 get_args()函数的返回值。

⑨ 将 args.word 值从参数中放入单词变量。

⑩ 使用 if 表达式检查单词的小写首字符是否在元音集合中。

⑪ 使用 f-string 打印输出字符串，在字符串中插入文章和单词变量。

⑫ 检查我们是否在“main”命名空间中，这意味着程序正在运行。

⑬ 如果我们在“main”命名空间中，调用 main()函数以使程序开始。

## 2.3 讨论

我想强调，前面列出的只是一个解决方案，而不是唯一的解决方案。在 Python 中，有许多表达相同想法的方法。只要你的代码通过了测试套件，它就是正确的。

话虽如此，我用 new.py 创建了我的程序，这自动给我提供了两个函数：

+   `get_args()`，我在其中定义了程序的参数

+   `main()`，程序从这里开始

让我们讨论这两个函数。

### 2.3.1 使用 get_args()定义参数

我更喜欢将`get_args()`函数放在第一位，这样我就可以立即看到程序期望的输入。你不必将其定义为单独的函数--如果你愿意，你可以把所有这些代码放在`main()`中。然而，我们的程序最终会变得更长，我认为将其作为一个单独的想法来保持是很好的。我展示的每个程序都将有一个`get_args()`函数，该函数将定义和验证输入。

我们的程序规范（“规范”）说明程序应接受一个位置参数。我将`'positional'`参数名称更改为`'word'`，因为我期望一个单词：

```
parser.add_argument('word', metavar='word', help='Word')
```

我建议你永远不要使用名为`'positional'`的位置参数，因为它是一个完全不可描述的术语。根据*它们是什么*来命名你的变量会使你的代码更易于阅读。

程序不需要 new.py 创建的其他选项，所以你可以删除其余的`parser.add_argument()`调用。

`get_args()`函数将返回解析我放入变量`args`中的命令行参数的结果：

```
return parser.parse_args()
```

如果 `argparse` 无法解析参数——例如，如果没有参数——它将永远不会从 `get_args()` 返回，而是会打印出用户的“用法”信息并带错误代码退出，让操作系统知道程序没有成功退出。（在命令行中，退出值为 `0` 表示没有错误。任何非 `0` 的值都被视为错误。）

### 2.3.2 main() 的主要作用

许多编程语言会自动从 `main()` 函数开始，所以我总是定义一个 `main()` 函数并在那里开始我的程序。这不是强制要求，但在 Python 中这是一个极其常见的习语。我展示的每个程序都将从一个 `main()` 函数开始，该函数将首先调用 `get_args()` 来获取程序的输入：

```
def main():
     args = get_args()
```

我现在可以通过调用 `args.word` 来访问 `word`。注意没有括号。这不是 `args.word()`，因为它不是一个函数调用。将 `args.word` 视为一个插槽，其中存储着单词的值：

```
word = args.word
```

我喜欢使用 REPL 来实现我的想法，所以我将假装 `word` 已经被设置为“octopus”：

```
>>> word = 'octopus'
```

### 2.3.3 对单词的第一个字符进行分类

为了确定我选择的文章应该是 `a` 还是 `an`，我需要查看 `word` 的第一个字符。在介绍中，我们使用了这个方法：

```
>>> word[0]
'o'
```

我可以检查第一个字符是否在元音字符串中，无论是大写还是小写：

```
>>> word[0] in 'aeiouAEIOU'
True
```

然而，如果使用 `word.lower()` 函数，我可以使它更短。然后我只需检查小写元音：

```
>>> word[0].lower() in  'aeiou'
True
```

记住，`x in y` 的形式是询问元素 `x` 是否在集合 `y` 中。你可以用它来检查较长字符串（如元音字母列表）中的字母：

```
>>> 'a' in 'aeiou'
True
```

| 你可以使用元音字母列表中的成员作为条件来选择“an”；否则，我们选择“a。”正如介绍中提到的，`if` 表达式是进行二进制选择（只有两种可能性）最短且最安全的方式：

```
>>> article = 'an' if word[0].lower() in  'aeiou' else 'a'
>>> article
'an'
```

| ![图片](img/2-unnumb-11.png) |
| --- |

`if` 表达式的安全性来源于 Python 即使你忘记了 `else` 也不会运行这个程序。试一试，看看你会得到什么错误。

让我们改变 `word` 的值为“galleon”并检查它是否仍然有效：

```
>>> word = 'galleon'
>>> article = 'an' if word[0].lower() in  'aeiou' else 'a'
>>> article
'a'
```

### 2.3.4 打印结果

最后，我们需要打印出包含文章和单词的短语。正如介绍中提到的，你可以使用 `str.format()` 函数将变量合并到字符串中：

```
>>> article = 'a'
>>> word = 'ketch'
>>> print('Ahoy, Captain, {} {} off the larboard bow!'.format(article, word))
Ahoy, Captain, a ketch off the larboard bow!
```

Python 的 f-strings 会将 `{}` 占位符内的任何代码进行插值，因此变量会被转换为其内容：

```
>>> print(f'Ahoy, Captain, {article} {word} off the larboard bow!')
Ahoy, Captain, a ketch off the larboard bow!
```

无论你选择如何打印文章和单词都行，只要它通过了测试。虽然选择哪种方式是个人品味的问题，但我发现 f-strings 读取起来更容易，因为我的眼睛不需要在 `{}` 占位符和将要放入其中的变量之间来回跳跃。

### 2.3.5 运行测试套件

“计算机就像一个顽皮的精灵。它会给你你要求的东西，但并不总是你想要的东西。”

--Joe Sondow

计算机有点像坏精灵。它们会做你告诉它们的事情，但不一定是你想做的事情。在《X 档案》的一集中，角色 Mulder 愿望地球和平，一个精灵移除了所有人，只留下他。

测试是我们用来验证我们的程序是否真正按照我们 *实际上* 想要的方式运行的工具。测试永远不能证明我们的程序真正没有错误，只能证明我们在编写程序时想象或发现的错误不再存在。尽管如此，我们仍然编写和运行测试，因为它们确实非常有效，比不这样做要好得多。

这就是 *测试驱动开发* 的理念：

+   在编写软件之前编写测试。

+   运行测试以验证我们尚未编写的软件在执行某些任务时失败。

+   编写软件以满足需求。

+   运行测试以检查它现在 *确实* 工作。

+   持续运行所有测试以确保当我们添加一些新代码时，不会破坏现有的代码。

我们现在还不会讨论如何 *编写* 测试。这将在稍后进行。目前，我已经为你编写了所有测试。我希望到这本书的结尾，你将看到测试的价值，并且始终从编写 *测试优先，代码其次* 开始！

## 2.4 进一步探讨

|

+   让你的程序匹配输入单词的大小写（例如，“an octopus” 和 “An Octopus”）。将 test.py 中的现有 `test_` 函数复制到测试中，以验证你的程序在通过所有其他测试的同时是否正确工作。先编写测试，然后再让程序通过测试。这就是 *测试驱动开发*！

+   接受一个新的参数，将“larboard”（船的左侧）改为“starboard”（船的右侧 1）。你可以创建一个名为 `--side` 的选项，默认为“larboard”，或者你可以创建一个 `--starboard` 标志，如果存在，则将侧面改为“starboard”。

+   提供的测试只给你以实际字母字符开头的单词。扩展你的代码以处理以数字或标点符号开头的单词。你的程序应该拒绝这些吗？添加更多测试以确保你的程序做你打算做的事情。

| ![](img/2-unnumb-12.png) |
| --- |

## 摘要

+   所有 Python 的文档都可以在 [`docs.python.org/3/`](https://docs.python.org/3/) 和通过 REPL 中的 `help` 命令找到。

+   Python 中的变量根据你为其分配的值动态类型化，并且在你为其分配值时创建。

+   字符串有 `str.upper()` 和 `str.isupper()` 等方法，你可以调用它们来修改字符串或获取信息。

+   你可以通过使用方括号和索引如 `[0]` 用于第一个字母或 `[-1]` 用于最后一个字母来获取字符串的一部分。

+   你可以使用 `+` 运算符连接字符串。

+   `str.format()` 方法允许你创建一个带有 `{}` 占位符的模板，这些占位符将被参数填充。

+   F-字符串如 `f'{article}' {word}` 允许变量和代码直接放入括号内。

+   `x` `in` `y`这个表达式会报告值`x`是否存在于集合`y`中。

+   `if`/`else`这样的语句不返回值，而像`x` `if` `y` `else` `z`这样的表达式则返回值。

+   测试驱动开发是一种确保程序满足某些最小正确性标准的方法。程序中的每个功能都应该有测试，编写和运行测试套件应该是编写程序的一个组成部分。

* * *

“右舷”与星星无关，而是与“舵板”或舵有关，对于右手舵手来说，舵通常位于船的右侧。
