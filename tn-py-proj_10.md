# 9. 生成随机侮辱语的“拨号诅咒”

“他或她是一个滑溜的、青蛙嘴的、吃淤泥的鼻涕虫，有着乌龟的头脑。”

--Dial-A-Curse

| 随机事件是有趣的游戏和谜题的核心。人类很快就会对总是相同的事情感到厌倦。我认为人们可能选择养宠物和孩子的原因之一是向他们的生活中注入一些随机性。让我们学习如何通过让程序在每次运行时表现不同来使我们的程序更有趣。 | ![图片](img/9-unnumb-1.png) |
| --- | --- |

这个练习将向你展示如何从选项列表中随机选择一个或多个元素。为了探索随机性，我们将创建一个名为 abuse.py 的程序，该程序将通过随机选择形容词和名词来侮辱用户，创建诽谤性的绰号。

然而，为了测试随机性，我们需要控制它。结果证明，计算机上的“随机”事件很少是真正的随机，而只是*伪随机*，这意味着我们可以通过使用“种子”来控制它们。每次使用相同的种子时，你都会得到相同的“随机”选择！

莎士比亚有一些最好的侮辱语，所以我们将从他的作品中汲取词汇。以下是您应该使用的形容词列表：

破产、基础、嚎叫、腐败、卑鄙、可憎、虚假、污秽、污秽、愚蠢、肮脏、粗心大意、无法区分的、感染的、贪得无厌的、令人烦恼的、放荡的、好色的、令人厌恶的、油腻的、老的、易怒的、恶心的、丑陋的、无礼的、卑鄙的、腐烂的、破坏性的、污秽的、恶心的、诽谤的、湿脑的、薄脸的、癞蛤蟆斑点的

这些是名词：

犹大、撒旦、猿猴、屁股、理发师、乞丐、石头、吹牛者、屁股、痈疽、懦夫、傻瓜、乌鸦、女巫、杰克、笨蛋、骗子、说谎者、疯子、嘴巴、奶头、寄生虫、捕鼠人、叛徒、流氓、泼妇、奴隶、猪、叛徒、恶棍、虫子

例如，它可能会产生以下结果：

```
$ ./abuse.py
You slanderous, rotten block!
You lubbery, scurilous ratcatcher!
You rotten, foul liar!
```

在这个练习中，你将学习如何

+   使用 `parser.error()` 从 `argparse` 抛出错误

+   使用随机种子来控制随机性

+   从 Python 列表中获取随机选择和样本

+   使用 `for` 循环迭代算法指定次数

+   格式化输出字符串

## 9.2 编写 abuse.py

你应该进入 09_abuse 目录来创建你的新程序。让我们先看看它应该生成的用法说明：

```
$ ./abuse.py -h
usage: abuse.py [-h] [-a adjectives] [-n insults] [-s seed]

Heap abuse

optional arguments:
  -h, --help            show this help message and exit
  -a adjectives, --adjectives adjectives
                        Number of adjectives (default: 2)
  -n insults, --number insults
                        Number of insults (default: 3)
  -s seed, --seed seed  Random seed (default: None)
```

所有参数都是具有默认值的选项，因此我们的程序可以在没有任何参数的情况下运行。

例如，`-n` 或 `--number` 选项将默认为 `3`，并将控制侮辱语的数量：

```
$ ./abuse.py --number 2
You filthsome, cullionly fiend!
You false, thin-faced minion!
```

`-a` 或 `--adjectives` 选项应该默认为 `2`，并将确定每个侮辱语中使用的形容词数量：

```
$ ./abuse.py --adjectives 3
You caterwauling, heedless, gross coxcomb!
You sodden-witted, rascaly, lascivious varlet!
You dishonest, lecherous, foolish varlet!
```

最后，`-s` 或 `--seed` 选项将通过设置一个初始值来控制程序中的随机选择。默认值应该是特殊的 `None` 值，它类似于一个未定义的值。

因为程序将使用随机种子，所以以下输出应该在任何时间、任何机器上的任何用户那里都是完全可重现的：

```
$ ./abuse.py --seed 1
You filthsome, cullionly fiend!
You false, thin-faced minion!
You sodden-witted, rascaly cur!
```

| 当不带参数运行时，程序应该使用默认值生成侮辱：

```
$ ./abuse.py
You foul, false varlet!
You filthy, insatiate fool!
You lascivious, corrupt recreant!
```

| ![图片](img/9-unnumb-2.png) |
| --- |

我建议你首先将 `template/template.py` 文件复制到 `abuse/abuse.py`，或者使用 `new.py` 在你的仓库的 `09_abuse` 目录中创建 `abuse.py` 程序。

图 9.1 是一个字符串图，展示了程序的参数。

![图片](img/9-1.png)

图 9.1 `abuse.py` 程序将接受创建侮辱的数量、每个侮辱的形容词数量以及随机种子值等选项。

### 9.1.1 验证参数

侮辱数量、形容词数量和随机种子的选项都应该都是 `int` 类型的值。如果你使用 `type=int`（记住，`int` 周围没有引号），`argparse` 将为你处理验证和将参数转换为 `int` 类型的值。也就是说，只需定义 `type=int`，如果输入了一个字符串，就会为你生成以下错误：

```
$ ./abuse.py -n foo
usage: abuse.py [-h] [-a adjectives] [-n insults] [-s seed]
abuse.py: error: argument -n/--number: invalid int value: 'foo'
```

不仅值必须是数字，而且它必须是一个 *整数*，这意味着它必须是一个整数，所以 `argparse` 如果你给它一个看起来像 `float` 的东西会抱怨。注意，当你实际上想要浮点值时，你可以使用 `type=float`：

```
$ ./abuse.py -a 2.1
usage: abuse.py [-h] [-a adjectives] [-n insults] [-s seed]
abuse.py: error: argument -a/--adjectives: invalid int value: '2.1'
```

此外，如果 `--number` 或 `--adjectives` 中的任何一个小于 `1`，你的程序应该使用错误代码和信息退出：

```
$ ./abuse.py -a -4
usage: abuse.py [-h] [-a adjectives] [-n insults] [-s seed]
abuse.py: error: --adjectives "-4" must be > 0
$ ./abuse.py -n -4
usage: abuse.py [-h] [-a adjectives] [-n insults] [-s seed]
abuse.py: error: --number "-4" must be > 0
```

当你开始编写自己的程序和测试时，我建议你借鉴我写的测试。2 让我们看看 `test.py` 中的一个测试，看看程序是如何被测试的：3

```
def test_bad_adjective_num():                                  ①
    """bad_adjectives"""

    n = random.choice(range(-10, 0))                           ②
    rv, out = getstatusoutput(f'{prg} -a {n}')                 ③
    assert rv != 0                                             ④
    assert re.search(f'--adjectives "{n}" must be > 0', out)   ⑤
```

① 函数的名称必须以 “test_” 开头，这样 Pytest 才能找到并运行它。

使用 `random.choice()` 函数从 `-10` 到 `0` 的数字范围内随机选择一个值。我们将在程序中使用这个相同的函数，所以请注意它的调用方式。

③ 使用 `subprocess3` 模块的 `getstatusoutput()` 函数运行程序，并使用一个错误的 `-a` 值。这个函数返回退出值（我将它放入 `rv` 以表示“返回值”）和标准输出（`out`）。

④ 断言返回值（`rv`）不是 `0`，其中 `0` 表示成功（或“零错误”）。

⑤ 断言输出中包含声明 `--adjectives` 参数必须大于 `0` 的语句。

没有一种简单的方法可以告诉 `argparse` 形容词和侮辱的数字必须大于零，所以我们将不得不自己检查这些值。我们将使用附录中 A.4.7 节的验证想法。在那里，我介绍了 `parser.error()` 函数，你可以在 `get_args()` 函数内部调用它来完成以下操作：

1.  打印简短的用法说明

1.  向用户打印错误信息

1.  停止程序的执行

1.  使用非零退出值来指示错误

即，`get_args()` 通常以这种方式结束：

```
return args.parse_args()
```

相反，我们将 `args` 放入一个变量中，并检查 `args.adjectives` 的值是否小于 1。如果是，我们将使用错误信息调用 `parser.error()` 来向用户报告错误：

```
args = parser.parse_args()

if args.adjectives < 1:
    parser.error(f'--adjectives "{args.adjectives}" must be > 0')
```

我们也会对 `args.number` 做同样的事情。如果它们都很好，你可以将参数 `return` 给调用函数：

```
return args
```

### 9.1.2 导入和初始化随机模块

一旦你定义并验证了所有程序的参数，你就可以开始对用户进行侮辱了。首先，我们需要在我们的程序中添加 `import random`，这样我们就可以使用该模块中的函数来选择形容词和名词。在程序顶部逐个列出所有 `import` 语句是最佳实践。

在 `main()` 函数中，我们首先需要做的是调用 `get_args()` 来获取我们的参数。下一步是将 `args.seed` 的值传递给 `random.seed()` 函数：

```
def main()
    args = get_args()
    random.seed(args.seed)       ①
```

① 我们调用 `random.seed()` 函数来设置随机模块状态的初始值。`random.seed()` 没有返回值——唯一的改变是随机模块内部的。

你可以在 REPL 中阅读关于 `random.seed()` 函数的信息：

```
>>> import random
>>> help(random.seed)
```

在那里，你会了解到该函数将“从可哈希对象初始化 `random` 模块的内部状态”。也就是说，我们从某种可哈希的 Python 类型设置一个初始值。`int` 和 `str` 类型都是可哈希的，但测试是按照你将 `seed` 参数定义为 `int` 的预期来编写的。（记住，字符 `'1'` 与整数值 `1` 是不同的！）

`args.seed` 的默认值应该是 `None`。如果用户没有指定任何种子，那么设置 `random.seed(None)` 与不设置它是一样的。

如果你查看 `test.py` 程序，你会注意到所有期望特定输出的测试都会传递一个 `-s` 或 `--seed` 参数。以下是输出测试的第一个测试：

```
def test_01():
    out = getoutput(f'{prg} -s 1 -n 1')                        ①
    assert out.strip() == 'You filthsome, cullionly fiend!'    ②
```

① 使用 subprocess 模块的 getoutput() 函数运行程序，使用种子值 1 并请求 1 个侮辱。此函数仅返回程序的输出。

② 验证整个输出是否是预期的侮辱。

这意味着 `test.py` 将运行你的程序并将输出捕获到 `out` 变量中：

```
$ ./abuse.py -s 1 -n 1
You filthsome, cullionly fiend!
```

然后，它将验证程序是否确实产生了预期数量的侮辱，并且使用了预期的单词选择。

### 9.1.3 定义形容词和名词

在本章的早期，我给了你一个你应该在程序中使用的长形容词和名词列表。你可以通过逐个引用每个单词来创建一个 `list`：

```
>>> adjectives = ['bankrupt', 'base', 'caterwauling']
```

或者，你可以通过使用 `str.split()` 方法来创建一个新的 `list`，从 `str` 中通过空格分割，从而节省大量的输入：

```
>>> adjectives = 'bankrupt base caterwauling'.split()
>>> adjectives
['bankrupt', 'base', 'caterwauling']
```

如果你尝试将所有的形容词组合成一个巨大的字符串，它将会非常长，并在你的代码编辑器中换行，看起来会很丑。我建议你使用三引号（单引号或双引号），这将允许你包含换行符：

```
>>> """
... bankrupt base
... caterwauling
... """.split()
['bankrupt', 'base', 'caterwauling']
```

一旦你有了`adjectives`和`nouns`的变量，你应该检查你是否有正确数量的每个：

```
>>> assert len(adjectives) == 36
>>> assert len(nouns) == 39
```

注意，为了通过测试，你的形容词和名词必须按照提供的顺序排列。

### 9.1.4 随机抽样和选择

| 除了`random.seed()`函数，我们还将使用`random.choice()`和`random.sample()`函数。在 9.1.1 节中的`test_bad_adjective_num`函数中，你看到了使用`random.choice()`的一个例子。我们可以用类似的方式从`no`uns 的`list`中选择一个名词。注意，这个函数返回一个单独的项目，所以，给定一个`str`值的`list`，它将返回一个单独的`str`： | ![图片](img/9-unnumb-3.png) |
| --- | --- |

```
>>> random.choice(nouns)
'braggart'
>>> random.choice(nouns)
'milksop'
```

对于`adjectives`，你应该使用`random.sample()`。如果你阅读了`help(random.sample)`的输出，你会看到这个函数接受一些项目的`list`和一个`k`参数，用于指定返回多少个项目：

```
sample(population, k) method of random.Random instance
    Chooses k unique random elements from a population sequence or set.
```

注意，这个函数返回一个新的`list`：

```
>>> random.sample(adjectives, 2)
['detestable', 'peevish']
>>> random.sample(adjectives, 3)
['slanderous', 'detestable', 'base']
```

此外，还有一个`random.choices()`函数，它的工作方式类似，但它可能会选择相同的项两次，因为它“有放回”地抽样。我们不会使用它。

### 9.1.5 格式化输出

程序的输出是一个`--number`数量的侮辱词，你可以使用`for`循环和`range()`函数来生成。这里`range()`从零开始并不重要。重要的是它生成了三个值：

```
>>> for n in range(3):
...   print(n)
...
0
1
2
```

你可以循环`--number`次，选择你的形容词样本和名词，然后格式化输出。每个侮辱词应该以字符串“`You`”开头，然后是形容词（用逗号和空格连接），然后是名词，最后以感叹号结束（图 9.2）。你可以使用 f-string 或`str.format()`函数将输出`print()`到`STDOUT`。

![图片](img/9-2.png)

图 9.2 每个侮辱词将把选定的形容词（用逗号连接）与选定的名词和一些静态文本片段组合起来。

这里有一些提示：

+   在`get_args()`函数内部执行对`--adjectives`和`--number`的正值检查，并使用`parser.error()`在打印消息和使用说明时抛出错误。

+   如果你将`args.seed`的默认值设置为`None`并使用`type=int`，你可以直接将值传递给`random.seed()`。当值为`None`时，它将像没有设置值一样。

+   使用`range()`函数和`for`循环创建一个循环，该循环将执行`--number`次以生成每个侮辱词。

+   查看`random.sample()`和`random.choice()`函数以获取选择一些形容词和一个名词的帮助。

+   你可以使用三个单引号(`'''`)或双引号(`"""`)来创建一个多行字符串，然后使用`str.split()`来获取字符串的列表。这比逐个引用一个长列表中的短字符串（如形容词和名词列表）要简单。

+   要构造一个要打印的侮辱词，你可以使用`+`运算符来连接字符串，使用`str.join()`方法，或者使用格式化字符串。

在阅读解决方案之前，尽力尝试一下，你这满嘴脏话的鹦鹉粪堆！

## 9.2 解决方案

这是第一个使用 `parser.error()` 来增强参数验证的解决方案。我还结合了三个引号字符串，并引入了 `random` 模块，这很有趣，除非你是个空虚的、咖啡味的、恶臭的混蛋。

```
#!/usr/bin/env python3
"""Heap abuse"""

import argparse
import random                                                             ①

# --------------------------------------------------
def get_args():
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Heap abuse',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('-a',                                             ②
                        '--adjectives',
                        help='Number of adjectives',
                        metavar='adjectives',
                        type=int,
                        default=2)

    parser.add_argument('-n',                                             ③
                        '--number',
                        help='Number of adjectives',
                        metavar='adjectives',
                        type=int,
                        default=3)

    parser.add_argument('-s',                                             ④
                        '--seed',
                        help='Random seed',
                        metavar='seed',
                        type=int,
                        default=None)

    args = parser.parse_args()                                            ⑤

    if args.adjectives < 1:                                               ⑥
        parser.error('--adjectives "{}" must be > 0'.format(args.adjectives))

    if args.number < 1:                                                   ⑦
        parser.error('--number "{}" must be > 0'.format(args.number))

    return args                                                           ⑧

# --------------------------------------------------
def main():
    """Make a jazz noise here"""

    args = get_args()                                                     ⑨
    random.seed(args.seed)                                                ⑩

    adjectives = """                                                      ⑪
    bankrupt base caterwauling corrupt cullionly detestable dishonest false
    filthsome filthy foolish foul gross heedless indistinguishable infected
    insatiate irksome lascivious lecherous loathsome lubbery old peevish
    rascaly rotten ruinous scurilous scurvy slanderous sodden-witted
    thin-faced toad-spotted unmannered vile wall-eyed
    """.strip().split()

    nouns = """                                                           ⑫
    Judas Satan ape ass barbermonger beggar block boy braggart butt
    carbuncle coward coxcomb cur dandy degenerate fiend fishmonger fool
    gull harpy jack jolthead knave liar lunatic maw milksop minion
    ratcatcher recreant rogue scold slave swine traitor varlet villain worm
    """.strip().split()

    for _ in range(args.number):                                          ⑬
        adjs = ', '.join(random.sample(adjectives, k=args.adjectives))    ⑭
        print(f'You {adjs} {random.choice(nouns)}!')                      ⑮

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

带入 `random` 模块，以便我们可以调用函数。

② 定义形容词数量的参数，设置类型为 `int` 和默认值。

同样定义侮辱数量的参数，将其作为具有默认值的整数。

④ 随机种子默认值应该是 `None`。

⑤ 获取解析命令行参数的结果。`argparse` 模块将处理诸如非整数值之类的错误。

⑥ 检查 `args.adjectives` 是否大于 0。如果有问题，使用错误信息调用 `parser.error()`。

⑦ 同样检查 `args.number`。

⑧ 在这一点上，所有用户的参数都已验证，因此将参数返回给调用者。

这里程序实际上开始了，因为它在 `main()` 函数内部是第一个动作。我总是从获取参数开始。

⑩ 使用用户传递的任何值设置 `random.seed()`。任何整数值都是有效的，我知道 `argparse` 已经处理了参数的验证和转换为整数。

⑪ 通过分割包含在三个引号中的非常长的字符串来创建一个形容词列表。

⑫ 对名词列表做同样的处理。

使用一个 for 循环遍历 `args.number` 的范围。由于我实际上不需要 `range()` 的值，我可以使用 `_` 来忽略它。

使用 `random.sample()` 函数选择正确数量的形容词，并将它们连接在逗号空格字符串上。

⑮ 使用 f-string 格式化输出以打印。

## 9.3 讨论

我相信你在通过所有测试之前没有偷看解决方案，否则你就是个肮脏的、恶心的猪。

### 9.3.1 定义参数

我解决方案的一半以上是定义程序参数给 `argparse`。这种努力是值得的，因为设置了 `type=int`，`argparse` 将确保每个参数都是有效的整数值。注意，`int` 周围没有引号——它不是字符串 `'int'`，而是对 Python 中类的引用：

```
parser.add_argument('-a',                           ①
                    '--adjectives',                 ②
                    help='Number of adjectives',    ③
                    metavar='adjectives',           ④
                    type=int,                       ⑤
                    default=2)                      ⑥
```

① 短标志

② 长标志

③ 帮助信息

参数的描述

⑤ 实际用于转换输入的 Python 类型；注意，这是整数类的裸词 `int`

每个侮辱的形容词数量的默认值

我为程序的所有选项设置了合理的默认值，这样就不需要用户输入。`--seed` 选项应该默认为 `None`，这样默认行为就是生成伪随机侮辱。这个值仅在测试目的上很重要。

### 9.3.2 使用 `parser.error()`

我真的很喜欢`argparse`模块，因为它为我节省了大量的工作。特别是，当我发现某个参数有问题时，我经常使用`parser.error()`。这个函数将做四件事：

1.  将程序的简短用法打印给用户

1.  打印关于问题的特定信息

1.  停止程序执行

1.  向操作系统返回错误代码

我在这里使用`parser.error()`是因为，虽然我可以要求`argparse`验证给定的值是否为`int`，但我不能轻易地说它必须是一个*正数*。然而，我可以自己检查这个值，并在有问题时停止程序。我所有的这些操作都在`get_args()`内部完成，这样，当我在`main()`函数中得到`args`时，我知道它们已经被验证了。

我强烈建议你把这个技巧记在心里。它可以证明非常有用，可以节省你大量验证用户输入和生成有用错误信息的时间。（而且，你程序的未来用户很可能就是你，所以你真的会感激你的努力。）

### 9.3.3 程序退出值和 STDERR

我想强调程序的退出值。在正常情况下，程序应该以值`0`退出。在计算机科学中，我们通常认为`0`是一个`False`值，但在这里它是非常积极的。在这种情况下，我们应该将其视为“零错误”。

如果你使用`sys.exit()`在你的代码中提前退出程序，默认的退出值是`0`。如果你想向操作系统或某些调用程序指示你的程序以错误状态退出，你应该返回*任何非* `0`的值。你也可以用字符串调用该函数，它将被打印为错误信息，Python 将以值`1`退出。如果你在 REPL 中运行此代码，你将返回到命令行：

```
>>> import sys
>>> sys.exit('You gross, thin-faced worm!')
You gross, thin-faced worm!
```

此外，通常所有错误信息都会打印到`STDERR`（标准错误），而不是`STDOUT`（标准输出）。许多命令行（如 Bash）可以使用`1`表示`STDOUT`，`2`表示`STDERR`来隔离这两个输出通道。当使用 Bash shell 时，请注意我如何使用`2>`将`STDERR`重定向到名为 err 的文件，这样就不会在`STDOUT`上显示任何内容：

```
$ ./abuse.py -a -1 2>err
```

我可以验证预期的错误信息都包含在 err 文件中：

```
$ cat err
usage: abuse.py [-h] [-a adjectives] [-n insults] [-s seed]
abuse.py: error: --adjectives "-1" must be > 0
```

如果你需要自己处理所有这些，你需要写点像这样的东西：

```
if args.adjectives < 1:
    parser.print_usage()                                                     ①
    print(f'--adjectives "{args.adjectives}" must be > 0', file=sys.stderr)  ②
    sys.exit(1)                                                              ③
```

① 打印简短用法。你也可以使用 parser.print_help()来打印-h 的更详细输出。

② 将错误信息打印到 sys.stderr 文件句柄。这与我们在第五章中使用的 sys.stdout 文件句柄类似。

③ 以非 0 的值退出程序以指示错误。

编写管道

随着你编写越来越多的程序，你最终可能会开始将它们串联起来。我们通常将这些称为 *pipelines*，因为一个程序的输出被“管道”传输成为下一个程序的输入。如果在管道的任何部分出现错误，你通常会希望整个操作停止，以便可以修复问题。任何程序的零返回值都是一个警告标志，表示停止操作。

![图片](img/9-unnumb-4.png)

### 9.3.4 使用 random.seed() 控制随机性

`random` 模块中的伪随机事件遵循一个给定的起始点。也就是说，每次从给定状态开始时，事件将以相同的方式发生。我们可以使用 `random.seed()` 函数来设置这个起始点。

种子值必须是 *可哈希的*。根据 Python 文档（[`docs.python.org/3.1/glossary.html`](https://docs.python.org/3.1/glossary.html)），“Python 的所有不可变内置对象都是可哈希的，而所有可变容器（如列表或字典）都不是。”在这个程序中，我们必须使用整数值，因为测试是用整数种子编写的。当你编写自己的程序时，你可以选择使用字符串或其他可哈希类型。

我们种子的默认值是特殊的 `None` 值，这有点像未定义的状态。调用 `random.seed(None)` 实质上等同于没有设置种子，因此这使得编写如下代码变得安全：

```
random.seed(args.seed)
```

### 9.3.5 使用 range() 迭代并使用废弃变量

为了生成一些 `--number` 个侮辱性言论，我们可以使用 `range()` 函数。因为我们不需要 `range()` 返回的数字，所以我们使用下划线 (`_`) 作为变量名来表示这是一个废弃值：

```
>>> num_insults = 2
>>> for _ in range(num_insults):
...     print('An insult!')
...
An insult!
An insult!
```

在 Python 中，下划线是一个有效的变量名。你可以将其赋值并使用：

```
>>> _ = 'You indistinguishable, filthsome carbuncle!'
>>> _
'You indistinguishable, filthsome carbuncle!'
```

将下划线用作变量名是一种约定，表示我们不打算使用该值。也就是说，如果我们说过 `for` num in `range(...)`，一些工具如 Pylint 会看到 `num` 变量没有被使用，并将此报告为可能的错误（确实如此）。`_` 表示你正在丢弃这个值，这对于你未来的自己、其他用户或外部工具来说是一个有用的信息。

注意，你可以在同一个语句中使用多个 `_` 变量。例如，我可以解包一个 3 元组以获取中间值：

```
>>> x = 'Jesus', 'Mary', 'Joseph'
>>> _, name, _ = x
>>> name
'Mary'
```

### 9.3.6 构建侮辱性言论

为了创建我的形容词列表，我使用了 `str.split()` 方法在一个用三引号包裹的长多行字符串上。我认为这可能是将所有这些字符串放入程序中最简单的方法。三引号允许我们输入换行符，这是单引号所不允许的：

```
>>> adjectives = """
... bankrupt base caterwauling corrupt cullionly detestable dishonest
... false filthsome filthy foolish foul gross heedless indistinguishable
... infected insatiate irksome lascivious lecherous loathsome lubbery old
... peevish rascaly rotten ruinous scurilous scurvy slanderous
... sodden-witted thin-faced toad-spotted unmannered vile wall-eyed
... """.strip().split()
>>> nouns = """
... Judas Satan ape ass barbermonger beggar block boy braggart butt
... carbuncle coward coxcomb cur dandy degenerate fiend fishmonger fool
... gull harpy jack jolthead knave liar lunatic maw milksop minion
... ratcatcher recreant rogue scold slave swine traitor varlet villain worm
... """.strip().split()
>>> len(adjectives)
36
>>> len(nouns)
39
```

因为我们需要一个或多个形容词，所以 `random.sample()` 函数是一个很好的选择。它将返回一个从给定列表中随机选择的 `list`：

```
>>> import random
>>> random.sample(adjectives, k=3)
['filthsome', 'cullionly', 'insatiate']
```

| `random.choice()` 函数适用于从列表中选择一个项目，例如我们侮辱中的名词：

```
>>> random.choice(nouns)
'boy'
```

| ![](img/9-unnumb-5.png) |
| --- |

接下来，我们需要使用 `', '`(一个逗号和一个空格) 连接绰号，就像我们在第三章为野餐物品所做的那样。`str.join()` 函数非常适合这个任务：

```
>>> adjs = random.sample(adjectives, k=3)
>>> adjs
['thin-faced', 'scurvy', 'sodden-witted']
>>> ', '.join(adjs)
'thin-faced, scurvy, sodden-witted'
```

为了创建侮辱，我们可以使用 f-string 在模板内部组合形容词和名词：

```
>>> adjs = ', '.join(random.sample(adjectives, k=3))
>>> print(f'You {adjs} {random.choice(nouns)}!')
You heedless, thin-faced, gross recreant!
```

现在我有了一种方便的方法来制造敌人并影响人们。

## 9.4 进一步探索

+   从作为参数传递的文件中读取你的形容词和名词。

+   添加测试以验证文件是否正确处理，并且新的侮辱仍然具有攻击性。

## 摘要

+   使用 `parser.error()` 函数打印简短的用法说明，报告问题，并以错误值退出程序。

+   三重引号字符串可以包含换行符，与常规的单引号或双引号字符串不同。

+   `str.split()` 方法是从长字符串创建字符串值列表的有用方式。

+   `random.seed()` 函数可以在每次程序运行时生成可重复的伪随机选择。

+   `random.choice()` 和 `random.sample()` 函数分别用于从选择列表中随机选择一个或多个项目。

* * *

1 “随机数的生成太重要了，不能留给偶然。”--罗伯特·R·科维尤

2 “好作曲家借鉴，伟大的作曲家窃取。” -- 伊戈尔·斯特拉文斯基

3 `subprocess` 模块允许你在程序内部运行命令。`subprocess.getoutput()` 函数将捕获命令的输出，而 `subprocess.getstatusoutput()` 将捕获退出值和命令的输出。
