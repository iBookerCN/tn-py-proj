# 14 Rhymer：使用正则表达式创建押韵单词

| 在电影《公主新娘》中，角色伊尼奥和菲兹克喜欢玩一个押韵游戏，尤其是在他们残酷的老板维兹尼对他们大喊大叫时：伊尼奥：那个维兹尼，他可以挑剔。菲兹克：我想他喜欢对我们大喊大叫。伊尼奥：可能他并无恶意。菲兹克：他真的很缺乏魅力。当我为第七章编写 alternate.txt 时，我会想出一个像“氰化物”这样的词，然后想知道我能和它押韵什么。我在心里从字母表中的第一个辅音音素开始，用“b”代替“byanide”，跳过“c”，因为那已经是第一个字符，然后用“d”代替“dyanide”，以此类推。这种方法很有效，但也很繁琐，所以我决定写一个程序来帮我做这件事，就像人们通常会做的那样。 | ![图片](img/14-unnumb-1.png) |
| --- | --- |

这基本上又是一个查找并替换类型的程序，就像在第四章中交换字符串中的所有数字或在第八章中交换字符串中的所有元音一样。我们使用非常手动、**命令式**的方法编写了这些程序，比如遍历字符串中的所有字符，将它们与某个想要的价值进行比较，并可能返回一个新值。

在第八章的最终解决方案中，我们简要提到了“正则表达式”（也称为“regexes”——发音时“g”的音轻柔，就像在“George”中一样），它为我们提供了一种**声明式**的方式来描述文本的模式。这里的材料可能有点超出了范围，但我真的很想帮助你深入了解正则表达式，看看它们能做什么。

| 在本章中，我们将取一个给定的单词，并创建“押韵的单词”。例如，单词“bake”与“cake”、“make”和“thrake”等单词押韵，最后一个实际上并不是字典中的单词，而只是我用“thr”替换“bake”中的“b”创建的新字符串。我们将使用的算法将单词拆分为任何初始辅音和单词的其余部分，所以“bake”被拆分为“b”和“ake”。我们将用字母表中所有其他辅音以及这些辅音簇替换“b”： | ![图片](img/14-unnumb-2.png) |
| --- | --- |

```
bl br ch cl cr dr fl fr gl gr pl pr sc sh sk sl sm sn sp st
sw th tr tw thw wh wr sch scr shr sph spl spr squ str thr
```

这些是我们程序为“cake”生成的前三个单词：

```
$ ./rhymer.py cake | head -3
bake
blake
brake
```

这最后三个：

```
$ ./rhymer.py cake | tail -3
xake
yake
zake
```

确保你的输出按字母顺序排序，这对于测试很重要。

我们将用其他辅音音素列表替换任何开头的辅音，以创建总共 56 个单词：

```
$ ./rhymer.py cake | wc -l
      56
```

注意，我们将**替换**所有开头的辅音，而不仅仅是第一个。例如，对于单词“chair”，我们需要替换“ch”：

```
$ ./rhymer.py chair | tail -3
xair
yair
zair
```

如果像“apple”这样的单词不以辅音开头，我们将把所有辅音音素附加到开头，以创建像“bapple”和“shrapple”这样的单词。

```
$ ./rhymer.py apple | head -3
bapple
blapple
brapple
```

因为没有辅音可以**替换**，以元音开头的单词将产生 57 个押韵单词：

```
$ ./rhymer.py apple | wc -l
      57
```

为了使这更容易，输出应始终为全部小写，即使输入有大写字母：

```
$ ./rhymer.py GUITAR | tail -3
xuitar
yuitar
zuitar
```

如果一个单词只包含辅音，我们将打印一条消息，说明该单词不能押韵：

|

```
$ ./rhymer.py RDNZL
Cannot rhyme "RDNZL"
```

使用正则表达式可以显著简化查找首字母音的任务。在这个程序中，你将

+   学习编写和使用正则表达式

+   使用列表推导式中的守卫

+   探索列表推导式与守卫与`filter()`函数的相似之处

+   在布尔上下文中评估 Python 类型时，考虑“真值”的概念

| ![图片](img/14-unnumb-3.png) |
| --- |

## 14.1 编写 rhymer.py

该程序接受一个单一的位置参数，即要押韵的字符串。图 14.1 展示了一个时髦的、爵士的、混乱的、刺耳的字符串图。

![图片](img/14-1.png)

图 14.1 我们 rhymer 程序的输入应该是单词，输出将是押韵单词的列表或错误。

如果没有提供参数或`-h`或`--help`标志，它应该打印一个用法说明：

```
$ ./rhymer.py -h
usage: rhymer.py [-h] word

Make rhyming "words"

positional arguments:
  word        A word to rhyme

optional arguments:
  -h, --help  show this help message and exit
```

### 14.1.1 分解单词

在我看来，该程序的主要问题是将给定的单词分解为首字母音和其余部分——类似于单词的“词干”。

首先，我们可以定义一个占位符函数，我称之为`stemmer()`，目前它什么也不做：

```
def stemmer():
    """Return leading consonants (if any), and 'stem' of word"""
    pass                                                           ①
```

① `pass`语句将什么都不做。由于函数不返回值，Python 默认返回 None。

然后，我们可以定义一个`test_stemmer()`函数来帮助我们思考可能提供给函数的值以及我们期望它返回什么。我们想要一个包含像“cake”和“apple”这样的良好值，这些值可以押韵，以及像空字符串或数字这样的值，这些值不能押韵：

```
def test_stemmer():
    """ Test stemmer """
    assert stemmer('') == ('', '')             ①
 ②  assert stemmer('cake') == ('c', 'ake')    
    assert stemmer('chair') == ('ch', 'air')   ③
 ④  assert stemmer('APPLE') == ('', 'apple')   
    assert stemmer('RDNZL') == ('rdnzl', '')   ⑤
 ⑥  assert stemmer('123') == ('123', '')    
```

测试涵盖了以下良好和不良输入：

① 空字符串

② 以单个首字母开头的单词

③ 以首字母音簇开头的单词

④ 没有首字母音的单词；也是一个大写单词，因此这检查是否返回了小写

⑤ 没有元音的单词

⑥ 完全不是单词的东西

我决定我的`stemmer()`函数将始终返回一个包含`(start, rest)`的 2 元组。（你可以编写一个执行不同操作的函数，但请确保更改测试以匹配。）我们可以使用该元组的第二部分——`rest`——来创建押韵的单词。例如，单词“cake”产生一个包含`('c', 'ake')`的元组，而“chair”被分割成`('ch', 'air')`。参数“`APPLE`”没有`start`，只有单词的`rest`部分，它是小写的。

当我编写测试时，我通常尝试为我的函数和程序提供良好和不良的数据。三个测试值不能押韵：空字符串(`''`)、没有元音的字符串(`'RDNZL'`)和没有字母的字符串(`'123'`)。`stemmer()`函数仍然会返回一个包含在元组的第一个位置的小写字符串和在元组的第二个位置为单词的其余部分的空字符串的元组。处理一个没有可以用来押韵的部分的单词取决于调用代码。

### 14.1.2 使用正则表达式

当然，*可能*不使用正则表达式编写这个程序，但我希望你能看到使用正则表达式与手动编写自己的搜索和替换代码有多么不同。

首先，我们需要引入`re`模块：

```
>>> import re
```

我鼓励你阅读`help(re)`来了解你可以用正则表达式做什么。这是一个深奥的主题，有无数本书和整个学术分支都致力于这个主题（杰弗里·弗里德尔的《精通正则表达式》（O’Reilly，2006）是我推荐的一本书）。有许多有用的网站可以进一步解释正则表达式，有些可以帮助你编写它们（例如[`regexr.com/`](https://regexr.com/)）。我们将只触及正则表达式所能做的表面。

在这个程序中，我们的目标是编写一个正则表达式，以找到字符串开头的辅音。我们可以将辅音定义为不是元音的英语字母（“a”，“e”，“i”，“o”和“u”）。我们的`stemmer()`函数将只返回小写字母，所以我们只需要定义 21 个辅音。你可以把它们写出来，但我更愿意写一点代码！

我们可以从`string.ascii_lowercase`开始：

```
>>> import string
>>> string.ascii_lowercase
'abcdefghijklmnopqrstuvwxyz'
```

接下来，我们可以使用一个带有“守卫子句”的列表推导式来过滤掉元音。因为我们想要一个`str`的辅音而不是一个`list`，我们可以使用`str.join()`来创建一个新的`str`值：

```
>>> import string as s
>>> s.ascii_lowercase
'abcdefghijklmnopqrstuvwxyz'
>>> consonants = ''.join([c for c in s.ascii_lowercase if c not in 'aeiou'])
>>> consonants
'bcdfghjklmnpqrstvwxyz'
```

使用`for`循环和`if`语句的更长的写法如下（见图 14.2）：

```
consonants = ''
for c in string.ascii_lowercase:
    if c not in 'aeiou':
        consonants += c
```

![图 14-2](img/14-2.png)

图 14.2 `for`循环（顶部）可以写成列表推导式（底部）。这个列表推导式包含一个守卫子句，以确保只选择辅音，这就像顶部的`if`语句。

在第八章中，我们创建了一个“字符类”来匹配元音，通过在方括号中列出它们，如`'[aeiou]'`。我们也可以用我们的`consonants`这样做：

```
>>> pattern = '[' + consonants + ']'
>>> pattern
'[bcdfghjklmnpqrstvwxyz]'
```

`re`模块有两个类似于搜索的函数，称为`re.match()`和`re.search()`，我总是把它们搞混。它们都在某个`text`中寻找一个`pattern`（第一个参数），但`re.match()`函数从`text`的`beginning`开始，而`re.search()`函数将在`text`的任何地方进行匹配。

事实上，`re.match()`非常合适，因为我们正在寻找字符串开头的辅音（见图 14.3）。

```
>>> text = 'chair'
>>> re.match(pattern, text)                 ①
<re.Match object; span=(0, 1), match='c'>   ②
```

① 尝试在给定文本中匹配给定的模式。如果成功，我们得到一个 re.Match 对象；否则，返回 None 值。

② 匹配成功，所以我们看到了 re.Match 对象的“字符串化”版本。

![图 14-3](img/14-3.png)

图 14.3 辅音字符类将与“chair”开头的“c”匹配。

`match='c'`显示正则表达式找到了字符串`'c'`在开头。`re.match()`和`re.search()`函数在成功时都会返回一个`re.Match`对象。你可以阅读`help(re.Match)`来了解更多关于你可以用它们做什么的酷东西：

```
>>> match = re.match(pattern, text)
>>> type(match)
<class 're.Match'>
```

我们如何让正则表达式匹配字母`'ch'`？我们可以在字符类后跟一个`'+'`符号来表示我们想要*一个或多个*（这听起来有点像`nargs='+'`来表示一个或多个参数？）我将在这里使用 f-string 来创建模式：

```
>>> re.match(f'[{consonants}]+', 'chair')
<re.Match object; span=(0, 2), match='ch'>
```

![图片](img/14-4.png)

图 14.4 在类名中添加加号将匹配一个或多个字符。

对于像“apple”这样的没有前导辅音的字符串，它给我们带来了什么，如图 14.5 所示？

```
>>> re.match(f'[{consonants}]+', 'apple')
```

![图片](img/14-5.png)

图 14.5 这个正则表达式未能匹配以辅音开头的单词。

看起来我们没有从那里得到任何东西。那个返回值的`type()`是什么？

```
>>> type(re.match(f'[{consonants}]+', 'apple'))
<class 'NoneType'>
```

`re.match()`和`re.search()`函数都返回`None`来指示未能匹配任何文本。我们知道只有一些单词会有前导辅音音素，所以这并不奇怪。我们很快就会看到如何将其变为可选匹配。

### 14.1.3 使用捕获组

找到（或未找到）前导辅音固然很好，但这里的目的是将`text`分成两部分：辅音（如果有）和单词的其余部分。

我们可以将正则表达式的一部分用括号括起来以创建“捕获组”。如果正则表达式匹配成功，我们可以使用`re.Match.groups()`方法恢复这些部分（见图 14.6）：

```
>>> match = re.match(f'([{consonants}]+)', 'chair')
>>> match.groups()
('ch',)
```

![图片](img/14-6.png)

图 14.6 在模式周围添加括号会使匹配的文本作为捕获组可用。

要捕获`consonants`之后的所有内容，我们可以使用点（`.`）来匹配任何内容，并添加一个加号（`+`）表示一个或多个。我们可以将这个放入括号中以便捕获它（见图 14.7）：

```
>>> match = re.match(f'([{consonants}]+)(.+)', 'chair')
>>> match.groups()
('ch', 'air')
```

![图片](img/14-7.png)

图 14.7 我们定义了两个捕获组来访问前导辅音音素和随后的任何内容。

当我们尝试在“apple”上使用这个模式时，它未能匹配到辅音，因此*整个匹配失败*并返回`None`（见图 14.8）：

```
>>> match = re.match(f'([{consonants}]+)(.+)', 'apple')
>>> match.groups()
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'NoneType' object has no attribute 'groups'
```

![图片](img/14-8.png)

图 14.8 当文本以元音开头时，模式仍然失败。

记住，`re.match()`在未能找到模式时返回`None`。我们可以在`consonants`模式的末尾添加一个问号（`?`）使其变为可选（见图 14.9）：

```
>>> match = re.match(f'([{consonants}]+)?(.+)', 'apple')
>>> match.groups()
(None, 'apple')
```

![图片](img/14-9.png)

图 14.9 在模式后跟一个问号使其变为可选。

`match.groups()`函数返回一个包含每个由括号创建的分组匹配的`tuple`。您也可以使用`match.group()`（单数）与一个组号来获取特定的组。请注意，这些从 1 开始编号：

```
>>> match.group(1)     ①
>>> match.group(2)     ②
'apple'
```

① 在“apple”上没有匹配到第一组，因此这是一个 None。

② 第二组捕获了整个单词。

如果我们在“chair”上匹配，两组都有值：

```
>>> match = re.match(f'([{consonants}]+)?(.+)', 'chair')
>>> match.group(1)
'ch'
>>> match.group(2)
'air'
```

到目前为止，我们只处理了小写文本，因为我们的程序将始终输出小写值。不过，让我们探索一下当我们尝试匹配大写文本时会发生什么：

```
>>> match = re.match(f'([{consonants}]+)?(.+)', 'CHAIR')
>>> match.groups()
(None, 'CHAIR')
```

毫不奇怪，这失败了。我们的模式只定义了小写字母。我们可以添加所有大写辅音，但使用 `re.match()` 的第三个可选参数来指定不区分大小写的搜索要容易一些：

```
>>> match = re.match(f'([{consonants}]+)?(.+)', 'CHAIR', re.IGNORECASE)
>>> match.groups()
('CH', 'AIR')
```

或者，你可以强制将你正在搜索的文本转换为小写：

```
>>> match = re.match(f'([{consonants}]+)?(.+)', 'CHAIR'.lower())
>>> match.groups()
('ch', 'air')
```

当你在只有辅音的文本上搜索时，你会得到什么？

```
>>> match = re.match(f'([{consonants}]+)?(.+)', 'rdnzl')
>>> match.groups()
('rdnz', 'l')
```

你是否期望第一个组包含所有辅音，而第二个组没有任何内容？它决定将“l”拆分到最后一组，如图 14.10 所示，这似乎有点奇怪，但我们必须极其字面地思考正则表达式引擎是如何工作的。我们描述了一个可选的包含一个或多个辅音的组，该组必须由一个或多个其他任何内容跟随。这里的“l”算作一个或多个其他任何内容，所以正则表达式正好匹配我们所请求的内容。

![图 14.10](img/14-10.png)

图 14.10 正则表达式正好做了我们要求的事情，但可能不是我们想要的。

如果我们将 `(.+)` 改为 `(.*)` 以使其变为“零或更多”，它将按预期工作：

```
>>> match = re.match(f'([{consonants}]+)?(.*)', 'rdnzl')
>>> match.groups()
('rdnzl', '')
```

我们的正则表达式还不完整，因为它不处理匹配类似 `123` 的情况。也就是说，它匹配得太好了，因为点号 (`.`) 会匹配数字，而我们不希望这样：

```
>>> re.match(f'([{consonants}]+)?(.*)?', '123')
<re.Match object; span=(0, 3), match='123'>
```

我们需要表明在辅音之后应该至少有一个元音，这可能由任何其他内容跟随。我们可以使用另一个字符类来描述任何元音。由于我们需要捕获这个，我们将它放在括号中，所以 `([aeiou])`。这可能由零个或多个任何内容跟随，这也需要被捕获，所以 `(.*)`，如图 14.11 所示。

![图 14.11](img/14-11.png)

图 14.11 正则表达式现在要求存在元音。

让我们回到这里，尝试在预期会工作的值上操作：

```
>>> re.match(f'([{consonants}]+)?([aeiou])(.*)', 'cake').groups()
('c', 'a', 'ke')
>>> re.match(f'([{consonants}]+)?([aeiou])(.*)', 'chair').groups()
('ch', 'a', 'ir')
>>> re.match(f'([{consonants}]+)?([aeiou])(.*)', 'apple').groups()
(None, 'a', 'pple')
```

如您所见，当字符串不包含元音或字母时，这无法匹配：

```
>>> type(re.match(f'([{consonants}]+)?([aeiou])(.*)', 'rdnzl'))
<class 'NoneType'>
>>> type(re.match(f'([{consonants}]+)?([aeiou])(.*)', '123'))
<class 'NoneType'>
```

### 14.1.4 真实性

我们知道我们的程序将接收到一些无法押韵的输入，那么 `stemmer()` 函数对这些应该怎么办？有些人喜欢在这种情况下使用异常。我们遇到过请求列表索引或不存在字典键的异常。如果异常没有被捕获和处理，它们会导致我们的程序崩溃！

我尽量避免编写会创建异常的代码。我决定我的 `stemmer()` 函数总是返回一个 `(start, rest)` 的 2-元组，并且我会始终使用空字符串来表示缺失值，而不是 `None`。以下是我可以编写代码返回这些元组的一种方式：

```
if match:                          ①
    p1 = match.group(1) or ''      ②
    p2 = match.group(2) or ''
    p3 = match.group(3) or ''
    return (p1, p2 + p3)           ③
else:
    return (word, '')              ④
```

① 如果正则表达式失败，匹配将是 `None`，这是“假值”。如果它成功，那么它将是“真值”。

② 我们可以将三个捕获组放入三个变量中。我们想要确保不返回任何 `None` 值，所以我们可以使用“或”来评估左侧作为“真值”，如果它不是，则取右侧的空字符串。

③ 返回一个元组，包含单词的第一个部分（可能是辅音）和“剩余”部分（元音加上其他任何内容）。

④ 如果匹配结果是 None，返回一个包含单词和空字符串的元组，以表示没有“剩余”的单词可以押韵。

让我们花点时间思考一下`or`运算符，我们正在使用它来决定是选择左边的内容还是右边的内容。`or`将返回第一个“真值”，即那种在布尔上下文中——某种程度上，多少有点——评估为`True`的值：

```
>>> True or False         ①
True
>>> False or True         ②
True
>>> 1 or 0                ③
1
>>> 0 or 1                ④
1
>>> 0.0 or 1.0            ⑤
1.0
>>> '0' or ''             ⑥
'0'
>>> 0 or False            ⑦
False
>>> [] or ['foo']         ⑧
['foo']
>>> {} or dict(foo=1)     ⑨
{'foo': 1}
```

① 最容易看到的是直接的真值和假值。

② 不论顺序如何，都会取真值。

③ 在布尔上下文中，整数值 0 是“假值”，任何其他值都是“真值”。

④ 数字值的行为与实际的布尔值完全一样。

⑤ 浮点值也像整数值一样表现，其中 0.0 是“假值”，其他任何内容都是“真值”。

⑥ 对于字符串值，空字符串是“假值”，其他任何内容都是“真值”。这看起来可能有点奇怪，因为它返回的是'0'，但这并不是数字 0，而是我们用来表示 0 值的字符串。哇，这真是有哲学意味。

⑦ 如果没有值是“真值”，则返回最后一个值。

⑧ 空列表是“假值”，所以任何非空列表都是“真值”。

⑨ 空字典是“假值”，任何非空字典都是“真值”。

你应该能够使用这些想法来编写一个`stemmer()`函数，该函数将传递`test_stemmer()`函数。记住，如果这两个函数都在你的`rhymer.py`程序中，你可以这样运行`test_`函数：

```
$ pytest -xv rhymer.py
```

### 14.1.5 创建输出

让我们回顾一下程序应该做什么：

1.  接收一个位置字符串参数。

1.  尝试将其分成两部分：任何前面的辅音字母和单词的其余部分。

1.  如果拆分成功，将单词的“剩余”部分（如果前面没有辅音字母，实际上可能是整个单词）与所有其他辅音音素结合起来。确保不要包括原始的辅音音素，并对押韵字符串进行排序。

1.  如果无法拆分单词，打印消息`Cannot` `rhyme` `"<word>"`。

现在是时候编写程序了。祝你在攻打城堡时玩得开心！

## 14.2 解决方案

“现在没有押韵了，我是认真的！”

“有人想要花生吗？”

让我们看看解决这个问题的方法之一。你的解决方案与这个方法有多大的不同？

```
#!/usr/bin/env python3
"""Make rhyming words"""

import argparse
import re                                                                    ①
import string

# --------------------------------------------------
def get_args():
    """get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Make rhyming "words"',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('word', metavar='word', help='A word to rhyme')

    return parser.parse_args()

# --------------------------------------------------
def main():
    """Make a jazz noise here"""

    args = get_args()                                                        ②
    prefixes = list('bcdfghjklmnpqrstvwxyz') + (                             ③
        'bl br ch cl cr dr fl fr gl gr pl pr sc '
        'sh sk sl sm sn sp st sw th tr tw thw wh wr '
        'sch scr shr sph spl spr squ str thr').split()

    start, rest = stemmer(args.word)                                         ④
    if rest:                                                                 ⑤

        print('\n'.join(sorted([p + rest for p in prefixes if p != start]))) ⑥
    else:
        print(f'Cannot rhyme "{args.word}"')                                 ⑦

# --------------------------------------------------
def stemmer(word):
    """Return leading consonants (if any), and 'stem' of word"""

    word = word.lower()                                                      ⑧
    vowels = 'aeiou'                                                         ⑨
    consonants = ''.join(                                                    ⑩
        [c for c in string.ascii_lowercase if c not in vowels])
    pattern = (                                                              ⑪
        '([' + consonants + ']+)?' # capture one or more, optional
        '([' + vowels     + '])'   # capture at least one vowel
        '(.*)'                     # capture zero or more of anything
    )

    match = re.match(pattern, word)                                          ⑫
    if match:                                                                ⑬
        p1 = match.group(1) or ''                                            ⑭
        p2 = match.group(2) or ''
        p3 = match.group(3) or ''
        return (p1, p2 + p3)                                                 ⑮
    else:
        return (word, '')                                                    ⑯

# --------------------------------------------------
def test_stemmer():                                                          ⑰
    """test the stemmer"""

    assert stemmer('') == ('', '')
    assert stemmer('cake') == ('c', 'ake')
    assert stemmer('chair') == ('ch', 'air')
    assert stemmer('APPLE') == ('', 'apple')
    assert stemmer('RDNZL') == ('rdnzl', '')
    assert stemmer('123') == ('', '')

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① `re`模块是用于正则表达式的。

② 获取命令行参数。

③ 定义所有将要添加以创建押韵词的前缀。

④ 将单词参数分成两个可能的组成部分。因为`stemmer()`函数总是返回一个 2 元组，所以我们可以将值解包到两个变量中。

⑤ 检查是否有可以用来创建押韵字符串的单词部分。

⑥ 如果有，使用列表推导式遍历所有前缀并将它们添加到单词的词干中。使用守卫来确保任何给定前缀都不与单词的开头相同。对所有值进行排序并按新行连接打印它们。

⑦ 如果没有可以用来创建押韵的“剩余”单词部分，让用户知道。

⑧ 将单词转换为小写。

⑨ 由于我们将多次使用元音，所以将它们分配给一个变量。

⑩ 辅音是指不是元音的字母。我们只会匹配小写字母。

⑪ 模式使用连续的字符串字面量定义，Python 将将其连接成一个字符串。通过将片段拆分到单独的行上，我们可以对正则表达式的每一部分进行注释。

⑫ 使用 `re.match()` 函数从单词的开始进行匹配。

⑬ 如果模式匹配失败，`re.match()` 函数将返回 None，因此请检查匹配是否为“真值”（非 None）。

⑭ 将每个组放入变量中，始终确保我们使用空字符串而不是 None。

⑮ 返回一个新的元组，包含单词的“第一”部分（可能的引导辅音）和单词的“其余”部分（元音加上其他任何内容）。

⑯ 如果匹配失败，返回单词和空字符串作为“剩余”部分，以表示没有可以押韵的部分。

⑰ 对 `stemmer()` 函数进行测试。我通常喜欢将单元测试直接放在被测试函数之后。

## 14.3 讨论部分

你可以以多种方式编写这个，但，像往常一样，我想将问题分解成我可以编写和测试的单位。对我来说，这归结为将单词拆分为可能的引导辅音音素和单词的其余部分。如果我能做到这一点，我就可以创建押韵字符串；如果我不能，那么我需要提醒用户。

### 14.3.1 对单词进行词干提取

对于这个程序，单词的“词干”是指任何初始辅音之后的部分，我使用列表推导式并带有保护条件来定义它，以仅获取不是元音的字母：

```
>>> vowels = 'aeiou'
>>> consonants = ''.join([c for c in string.ascii_lowercase if c not in vowels])
```

在整个章节中，我展示了列表推导式是一个生成列表的简洁方式，并且比使用 `for` 循环向现有列表中追加更可取。在这里，我们添加了一个 `if` 语句，仅当字符不是元音时才包括它们。这被称为 *保护语句*，只有评估为“真值”的元素才会包含在结果列表中。

我们已经多次查看 `map()` 并讨论了它是一个 *高阶函数* (HOF)，因为它接受 *另一个函数* 作为第一个参数，并将它应用于某个 *可迭代对象*（可以迭代的，如 `list`）的所有元素。在这里，我想介绍另一个名为 `filter()` 的高阶函数，它也接受一个函数和一个可迭代对象（见图 14.12）。与带有保护条件的列表推导式一样，只有那些从函数返回“真值”的元素才允许包含在结果列表中。

![图 14-12](img/14-12.png)

图 14.12 `map()` 和 `filter()` 函数都接受一个函数和一个可迭代对象，并且都会生成一个新的列表。

这里是使用 `filter()` 编写列表推导式想法的另一种方式：

```
>>> consonants = ''.join(filter(lambda c: c not in vowels, string.ascii_lowercase))
```

正如与 `map()` 一样，我使用 `lambda` 关键字创建一个 *匿名函数*。`c` 是将持有参数的变量，在这种情况下，它将是 `string.ascii_lowercase` 中的每个字符。函数的整个主体是评估 `c` `not` `in` `vowels`。对于每个元音，它都会返回 `False`：

```
>>> 'a' not in vowels
False
```

每个辅音都会返回 `True`：

```
>>> 'b' not in vowels
True
```

因此，只有辅音会被允许通过 `filter()`。回想一下我们的“蓝色”汽车；让我们编写一个 `filter()` 函数，它只接受以字符串“blue”开头的汽车：

```
>>> cars = ['blue Honda', 'red Chevy', 'blue Ford']
>>> list(filter(lambda car: car.startswith('blue '), cars))
['blue Honda', 'blue Ford']
```

当 `car` 变量的值为“red Chevy”时，`lambda` 返回 `False`，该值被拒绝：

```
>>> car = 'red Chevy'
>>> car.startswith('blue ')
False
```

注意，如果原始可迭代对象中的没有任何元素被接受，`filter()` 将产生一个空 `list` (`[]`)。例如，我可以 `filter()` 大于 10 的数字。注意 `filter()` 是另一个 *惰性* 函数，我必须使用 REPL 中的 `list` 函数来强制转换：

```
>>> list(filter(lambda n: n > 10, range(0, 5)))
[]
```

列表推导式也会返回一个空列表：

```
>>> [n for n in range(0, 5) if n > 10]
[]
```

图 14.13 展示了使用命令式 `for`-循环方法创建一个名为 `consonants` 的新 `list`、使用带守卫的惯用列表推导式以及使用 `filter()` 的纯函数方法之间的关系。所有这些方法都是完全可以接受的，尽管最 Pythonic 的技术可能是列表推导式。对于 C 或 Java 程序员来说，`for` 循环会非常熟悉，而对于 Haskell 或 Lisp 类语言的人来说，`filter()` 方法会立即被识别出来。`filter()` 可能比列表推导式慢，特别是如果可迭代对象很大。选择对你风格和应用更有意义的方法。

![](img/14-13.png)

图 14.13 创建辅音列表的三种方法：使用带 `if` 语句的 `for` 循环、带守卫的列表推导式和 `filter()`

### 14.3.2 格式化和注释正则表达式

在引言中，我们讨论了我最终使用的正则表达式的各个部分。我想花一点时间来提及我在代码中格式化正则表达式的方式。我使用了 Python 解释器的一个有趣技巧，该技巧可以隐式地连接相邻的字符串字面量。看看这四个字符串如何变成一个：

```
>>> this_is_just_to_say = ('I have eaten '
... 'the plums '
... 'that were in '
... 'the icebox')
>>> this_is_just_to_say
'I have eaten the plums that were in the icebox'
```

注意，每个字符串后面都没有逗号，因为那将创建一个包含四个单独字符串的 `tuple`：

```
>>> this_is_just_to_say = ('I have eaten ',
... 'the plums ',
... 'that were in ',
... 'the icebox')
>>> this_is_just_to_say
('I have eaten ', 'the plums ', 'that were in ', 'the icebox')
```

将正则表达式写在单独的行上的优点是可以添加注释来帮助读者理解每一部分：

```
pattern = (
    '([' + consonants + ']+)?' # capture one or more, optional
    '([' + vowels     + '])'   # capture at least one vowel
    '(.*)'                     # capture zero or more of anything
)
```

个体字符串将由 Python 连接成一个单独的字符串：

```
>>> pattern
'([bcdfghjklmnpqrstvwxyz]+)?([aeiou])(.*)'
```

我本可以将整个正则表达式写在一行中，但问问自己，你更愿意阅读和维护哪种版本，前面的版本还是下面的版本：1

```
pattern = f'([{consonants}]+)?([{vowels}])(.*)'
```

### 14.3.3 在程序外部使用 stemmer() 函数

关于 Python 代码的一个非常有趣的事情是，你的 rhymer.py 程序也是一种——有点， sort of——可共享的*模块*代码。也就是说，你没有明确地编写它来作为可重用（并且经过测试！）函数的容器，但它确实是。你甚至可以从 REPL 内部运行这些函数。

为了使这个功能正常工作，请确保你在与 rhymer.py 代码相同的目录下运行`python3`：

```
>>> from rhymer import stemmer
```

现在你可以手动运行和测试你的`stemmer()`函数：

```
>>> stemmer('apple')
('', 'apple')
>>> stemmer('banana')
('b', 'anana')
>>> import string
>>> stemmer(string.punctuation)
('!"#$%&\'()*+,-./:;<=>?@[\\]^_`{|}~', '')
```

`if __name__ == '__main__':`的深层含义

注意，如果你要将 rhymer.py 的最后两行从这里更改，

```
if __name__ == '__main__':
    main()
```

到这里，

```
main()
```

当你尝试导入模块时，将会运行`main()`函数：

```
>>> from rhymer import stemmer
usage: [-h] str
: error: the following arguments are required: str
```

这是因为`import` `rhymer`会导致 Python 执行 rhymer.py 文件直到末尾。如果模块的最后一行调用`main()`，那么`main()`将会运行！

当 rhymer.py 作为程序运行时，`__name__`变量被设置为`'__main__'`。这是`main()`被执行的唯一时间。当模块被另一个模块导入时，`__name__`等于`rhymer`。

如果你没有明确`import`一个函数，你可以通过在前面添加模块名称来使用完全限定的函数名称：

```
>>> import rhymer
>>> rhymer.stemmer('cake')
('c', 'ake')
>>> rhymer.stemmer('chair')
('ch', 'air')
```

| 写很多小的函数而不是长而分散的程序有很多优点。其中之一是小的函数更容易编写、理解和测试。另一个优点是你可以将整洁、经过测试的函数放入模块中，并在你编写的不同程序之间共享它们。 | ![](img/14-unnumb-4.png) |
| --- | --- |

随着你编写越来越多的程序，你会发现自己在反复解决一些相同的问题。创建具有可重用代码的模块比从程序到程序复制代码要好得多。如果你在共享函数中找到一个错误，你可以修复一次，所有共享该函数的程序都会得到修复。另一种选择是在每个程序中找到重复的代码并更改它（希望这不会因为代码与其他代码纠缠而引入更多问题）。

### 14.3.4  创建押韵字符串

我决定我的`stemmer()`函数将始终返回一个包含`(start, rest)`的 2 元组，对于任何给定的单词。因此，我可以将这两个值解包到两个变量中：

```
>>> start, rest = stemmer('cat')
>>> start
'c'
>>> rest
'at'
```

如果有`rest`的值，我可以将所有的`prefixes`添加到前面：

```
>>> prefixes = list('bcdfghjklmnpqrstvwxyz') + (
...     'bl br ch cl cr dr fl fr gl gr pl pr sc '
...     'sh sk sl sm sn sp st sw th tr tw wh wr'
...     'sch scr shr sph spl spr squ str thr').split()
```

我决定使用另一个带有守卫器的列表推导式来跳过任何与单词`start`相同的`prefix`。结果将是一个新的`list`，我将它传递给`sorted()`函数以获取正确排序的字符串：

```
>>> sorted([p + rest for p in prefixes if p != start])
['bat', 'blat', 'brat', 'chat', 'clat', 'crat', 'dat', 'drat', 'fat',
 'flat', 'frat', 'gat', 'glat', 'grat', 'hat', 'jat', 'kat', 'lat',
 'mat', 'nat', 'pat', 'plat', 'prat', 'qat', 'rat', 'sat', 'scat',
 'schat', 'scrat', 'shat', 'shrat', 'skat', 'slat', 'smat', 'snat',
 'spat', 'sphat', 'splat', 'sprat', 'squat', 'stat', 'strat', 'swat',
 'tat', 'that', 'thrat', 'thwat', 'trat', 'twat', 'vat', 'wat',
 'what', 'wrat', 'xat', 'yat', 'zat']
```

然后`print()`那个列表，按新行连接。如果没有给定单词的`rest`，我`print()`一条消息，说明该单词不能押韵：

```
if rest:
    print('\n'.join(sorted([p + rest for p in prefixes if p != start])))
else:
    print(f'Cannot rhyme "{args.word}"')
```

### 14.3.5  不使用正则表达式编写 stemmer()函数

当然可以编写一个不使用正则表达式的解决方案。我们可以从找到给定字符串中元音字母的第一个位置开始。如果存在，我们可以使用列表切片来返回字符串到该位置的部分以及从该位置开始的字符串部分：

```
def stemmer(word):
    """Return leading consonants (if any), and 'stem' of word"""
    word = word.lower()                                                     ①
    vowel_pos = list(map(word.index, filter(lambda v: v in word, 'aeiou'))) ②

    if vowel_pos:                                                           ③
        first_vowel = min(vowel_pos)                                        ④
        return (word[:first_vowel], word[first_vowel:])                     ⑤
    else:                                                                   ⑥
        return (word, '')                                                   ⑦
```

① 将给定的单词转换为小写以避免处理大写字母。

② 过滤元音字母 'aeiou' 以找到单词中的那些，然后将存在的元音字母映射到`word.index`以找到它们的位置。这是我们需要使用`list()`函数来强制 Python 评估懒映射（lazy map()）函数的罕见情况之一，因为下一个 if 语句需要一个具体的值。

③ 检查单词中是否存在元音字母。

④ 通过取位置的最小值（min）来找到第一个元音字母的索引。

⑤ 返回一个包含单词到第一个元音字母的切片和从第一个元音字母开始的另一个切片的元组。

⑥ 否则，单词中没有找到元音字母。

⑦ 返回一个包含单词和空字符串的 2 元组，以表示没有剩余的单词可用于押韵。

| 此函数还将通过`test_stemmer()`函数。通过为这个函数的想法编写一个测试，并使用所有我预期的不同值来练习它，我可以自由地*重构*我的代码。在我的心中，`stemmer()`函数是一个黑盒。函数内部发生的事情与调用它的代码无关。只要函数通过测试，它就是“正确”的（对于“正确”的某些值）。小型函数及其*测试*将使你自由地改进你的程序。首先让某物工作，并使其美观。然后尝试使其更好，使用测试来确保它按预期工作。 | ![14-unnumb-5.png](img/14-unnumb-5.png) |
| --- | --- |

## 14.4 深入学习

+   添加一个`--output`选项，将单词写入指定的文件。默认情况下，应写入`STDOUT`。

+   读取输入文件并为文件中的所有单词创建押韵词。你可以从第六章的程序中借用，以读取文件并将其分解成单词，然后迭代每个单词，并为每个单词创建一个包含押韵词的输出文件。

+   编写一个新的程序，找出英语单词字典中所有独特的辅音音素。（我已经包括了 inputs/words.txt.zip，这是我机器上字典的压缩版本。解压文件以使用 inputs/words.txt。）以字母顺序打印输出，并使用这些来扩展程序中的辅音。

+   修改你的程序，使其只输出系统中字典（例如，inputs/words.txt）中存在的单词。

+   编写一个程序来创建 Pig Latin，将单词开头的辅音音素移动到末尾，并添加“-ay”，使“cat”变成“at-cay”。如果一个单词以元音字母开头，则在末尾添加“-yay”，使“apple”变成“apple-yay”。

+   编写一个程序来创建斯波纳姆（spoonerisms），即交换相邻单词的初始辅音音素，所以你会得到“blushing crow”而不是“crushing blow”。

## 摘要

+   正则表达式允许你声明你希望找到的模式。正则表达式 *引擎* 将确定模式是否被找到。这是一种 *声明式* 编程方法，与手动通过编写代码来寻找模式的 *命令式* 方法相反。

+   你可以将模式的部分用括号括起来以“捕获”它们，然后从 `re.match()` 或 `re.search()` 的结果中获取这些组。

+   你可以在列表推导式中添加一个守卫来避免从可迭代对象中取一些元素。

+   `filter()` 函数是另一种带有守卫的列表推导式写法。像 `map()` 一样，它是一个惰性、高阶函数，它接受一个将被应用于可迭代对象每个元素的函数。只有那些被函数认为是“真值”的元素才会被返回。

+   Python 可以在布尔上下文中评估许多类型--包括字符串、数字、列表和字典--以获得“真值”的感觉。也就是说，在 `if` 表达式中，你不仅限于 `True` 和 `False`。空字符串 `''`、整数 `0`、浮点数 `0.0`、空列表 `[]` 和空字典 `{}` 都被认为是“假值”，所以那些类型中的任何非假值，如非空 `str`、`list` 或 `dict`，或任何非零的数值，都将被认为是“真值”。

+   你可以在代码中将长字符串字面量拆分为较短的相邻字符串，让 Python 将它们连接成一个长字符串。建议将长正则表达式拆分为较短的字符串，并在每行添加注释以记录每个模式的功能。

+   编写小的函数和测试，并在模块中共享它们。每个 `.py` 文件都可以是一个模块，你可以从中 `import` 函数。共享小的、经过测试的函数比编写长程序并在需要时复制/粘贴代码要好。

* * *

1 “查看你两周前写的代码就像第一次看到它一样。”--丹·赫尔维茨
