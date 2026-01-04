# 8 苹果和香蕉：查找和替换

| 你有没有拼写错过一个单词？我没有，但我听说很多人经常这样做。我们可以使用计算机来查找并替换所有拼写错误的单词。或者你可能想在你的诗歌中用你新爱人的名字替换你前任的名字？查找和替换是你的朋友。 | ![图片](img/8-unnumb-1.png)  |
| --- | --- |

为了让我们开始，让我们考虑儿童歌曲“苹果和香蕉”，其中我们吟唱我们最喜欢的水果来食用：

```
I like to eat, eat, eat apples and bananas
```

后续的诗句将水果中的主要元音音素替换为各种其他的元音音素，例如长元音“a”音（如在“hay”中）：

```
I like to ate, ate, ate ay-ples and ba-nay-nays
```

或者流行的长元音“e”音（如在“knee”中）：

```
I like to eat, eat, eat ee-ples and bee-nee-nees
```

以此类推。在这个练习中，我们将编写一个名为 apples.py 的 Python 程序，该程序接受一些文本，作为单个位置参数，并将文本中的所有元音替换为给定的 `-v` 或 `--vowel` 选项（默认为 `a`）。

程序应该编写在 `08_apples_and_bananas` 目录中，并应处理命令行上的文本：

```
$ ./apples.py foo
faa
```

并接受 `-v` 或 `--vowel` 选项：

```
$ ./apples.py foo -v i
fii
```

您的程序应该 *保留输入元音的大小写*：

```
$ ./apples.py -v i "APPLES AND BANANAS"
IPPLIS IND BININIS
```

与第五章中的 Howler 程序一样，文本参数可能是一个文件名，在这种情况下，您的程序应该读取文件的内容：

```
$ ./apples.py ../inputs/fox.txt
Tha qaack brawn fax jamps avar tha lazy dag.
$ ./apples.py --vowel e ../inputs/fox.txt
The qeeck brewn fex jemps ever the lezy deg.
```

图 8.1 显示了程序输入和输出的示意图。

![图片](img/8-1.png)

图 8.1：我们的程序将接受一些文本和一个可能的元音。给定文本中的所有元音都将被更改为相同的元音，从而产生幽默。

这里是当没有参数时应该打印的用法说明：

```
$ ./apples.py
usage: apples.py [-h] [-v vowel] text
apples.py: error: the following arguments are required: text
```

并且程序应该始终打印 `-h` 和 `--help` 标志的用法：

```
$ ./apples.py  -h
usage: apples.py [-h] [-v vowel] text

Apples and bananas

positional arguments:
  text                  Input text or file

optional arguments:
  -h, --help            show this help message and exit
  -v vowel, --vowel vowel
                        The vowel to substitute (default: a)
```

| 如果 `--vowel` 参数不是一个单独的小写元音，程序应该报错：

```
$ ./apples.py -v x foo
usage: apples.py [-h] [-v str] str
apples.py: error: argument -v/--vowel: \
invalid choice: 'x' (choose from 'a', 'e', 'i', 'o', 'u')
```

| ![图片](img/8-unnumb-2.png)  |
| --- |

您的程序需要执行以下操作：

+   接受一个位置参数，该参数可能是某些纯文本或可能是一个文件名

+   如果参数是一个文件，则使用文件内容作为输入文本

+   接受一个可选的 `-v` 或 `--vowel` 参数，该参数默认为字母“a”

+   验证 `--vowel` 选项是否在元音集合“a”、“e”、“i”、“o”和“u”中

+   将输入文本中的所有元音替换为指定的（或默认的）`--vowel` 参数

+   将新文本打印到 `STDOUT`

## 8.1 修改字符串

到目前为止，在我们的 Python 字符串、数字、列表和字典的讨论中，我们看到了我们如何轻松地更改或 *修改* 变量。然而，有一个问题，那就是 *字符串是不可变的*。假设我们有一个 `text` 变量，它包含我们的输入文本：

```
>>> text = 'The quick brown fox jumps over the lazy dog.'
```

如果我们想将第一个“e”（索引为 2）变成“i”，我们无法这样做：

```
>>> text[2] = 'i'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'str' object does not support item assignment
```

要更改 `text`，我们需要将其设置为完全新的值。在第四章中，你看到可以使用 `for` 循环遍历字符串中的字符。例如，我可以这样费力地将 `text` 转换为大写：

```
new = ''                    ①
for char in text:           ②
    new += char.upper()     ③
```

① 初始化一个变量等于空字符串。

② 遍历文本中的每个字符。

③ 将字符的大写版本追加到变量中。

我们可以检查`new`的值来验证它是否全部为大写：

```
>>> new
'THE QUICK BROWN FOX JUMPS OVER THE LAZY DOG.'
```

使用这个想法，你可以遍历`text`中的字符并构建一个新的字符串。每当字符是元音时，你可以用给定的`vowel`替换它；否则，你可以使用字符本身。我们在第二章中识别了元音，所以你可以回顾一下你是如何做到这一点的。

### 8.1.1 使用`str.replace()`方法

在第四章中，我们讨论了使用`str.replace()`方法将字符串中的所有数字替换为不同的数字。这可能是一个解决问题的好方法？让我们使用 REPL 中的`help(str.replace)`查看该方法的文档：

```
>>> help(str.replace)
replace(self, old, new, count=-1, /)
    Return a copy with all occurrences of substring old replaced by new.

      count
        Maximum number of occurrences to replace.
        -1 (the default value) means replace all occurrences.

    If the optional argument count is given, only the first count occurrences are replaced.
```

让我们试一试。我们可以将“T”替换为“X”：

```
>>> text.replace('T', 'X')
'Xhe quick brown fox jumps over the lazy dog.'
```

这看起来很有希望！你能看到一种用这个想法替换所有元音的方法吗？记住，这个方法永远不会修改给定的字符串，而是返回一个新的字符串，你需要将其赋值给一个变量。

### 8.1.2 使用`str.translate()`

我们也在第四章中讨论了`str.translate()`方法。在那里，我们创建了一个字典，描述了如何将一个字符，例如“1”，转换成另一个字符串，例如“9”。任何在字典中没有提到的字符都被保留原样。

这个方法的文档有点晦涩：

```
>>> help(str.translate)
translate(self, table, /)
    Replace each character in the string using the given translation table.

      table
        Translation table, which must be a mapping of Unicode ordinals to
        Unicode ordinals, strings, or None.

    The table must implement lookup/indexing via __getitem__, for instance a
    dictionary or list.  If this operation raises LookupError, the character is
    left untouched.  Characters mapped to None are deleted.
```

在我的解决方案中，我创建了以下字典：

```
jumper = {'1': '9', '2': '8', '3': '7', '4': '6', '5': '0',
          '6': '4', '7': '3', '8': '2', '9': '1', '0': '5'}
```

这就是传递给`str.maketrans()`函数的参数，它创建了一个转换表，然后与`str.translate()`一起使用，将字典中作为键的所有字符转换为它们的对应值：

```
>>> '876-5309'.translate(str.maketrans(jumper))
'234-0751'
```

如果你想将所有大小写字母的元音都转换为其他值，字典中应该有哪些键和值？

### 8.1.3 其他修改字符串的方法

如果你了解正则表达式，这是一个强大的解决方案。如果你还没有听说过它们，不要担心——我将在讨论中介绍它们。

目的是让你*玩*这个，并找到解决方案。我发现有八种方法可以将所有元音转换为新的字符，所以有几种方法可以解决这个问题。在你查看我的解决方案之前，你能找到多少种*不同*的方法？

这里有一些提示：

+   考虑在`argparse`文档中使用`choices`选项来约束`--vowel`选项。务必阅读附录中的 A.4.3 部分以获取示例。

+   确保更改元音字母的大小写版本，同时保留输入字符的大小写。

现在是深入挖掘并看看在你查看我的解决方案之前你能做什么的时候了。

## 8.2 解决方案

这是我想分享的第一个解决方案。在此之后，我们将探索更多。

```
#!/usr/bin/env python3
"""Apples and Bananas"""

import argparse
import os

# --------------------------------------------------
def get_args():
    """get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Apples and bananas',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('text', metavar='text', help='Input text or file')  ①

    parser.add_argument('-v',
                        '--vowel',
                        help='The vowel(s) allowed',
                        metavar='vowel',
                        type=str,
                        default='a',
                        choices=list('aeiou'))                              ②

    args = parser.parse_args()

    if os.path.isfile(args.text):                                           ③
        args.text = open(args.text).read().rstrip()                         ④

    return args

# --------------------------------------------------
def main():
    """Make a jazz noise here"""

    args = get_args()
    text = args.text
    vowel = args.vowel
    new_text = []                                                           ⑤

    for char in text:                                                       ⑥
        if char in 'aeiou':                                                 ⑦
            new_text.append(vowel)                                          ⑧
        elif char in 'AEIOU':                                               ⑨
            new_text.append(vowel.upper())                                  ⑩
        else:
            new_text.append(char)                                           ⑪

    print(''.join(new_text))                                                ⑫

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① 输入可能是文本或文件名，所以我将其定义为字符串。

② 使用“choices”限制用户只能选择列表中的一个元音字母。

③ 检查文本参数是否是文件。

④ 如果是，使用`str.rstrip()`读取文件以删除任何尾随空格。

⑤ 创建一个新的列表来保存转换文本的字符。

⑥ 遍历文本中的每个字符。

⑦ 检查当前字符是否在小写元音字母的列表中。

⑧ 如果是，使用元音值而不是字符。

⑨ 检查当前字符是否在大写元音字母的列表中。

⑩ 如果是，使用元音字母的大写形式而不是字符。

⑪ 否则，使用字符本身。

⑫ 打印一个新的字符串，通过空字符串连接新的文本列表。

## 8.3 讨论

我想出了八种编写解决方案的方法。它们都以相同的 `get_args()` 函数开始，所以让我们先看看这个函数。

### 8.3.1 定义参数

这类问题有很多有效且有趣的解决方案。当然，首先要解决的问题当然是获取和验证用户的输入。像往常一样，我会使用 `argparse`。

我通常首先定义所有必需的参数。`text` 参数是一个位置字符串，*可能*是一个文件名：

```
parser.add_argument('text', metavar='str', help='Input text or file')
```

`--vowel` 选项也是一个字符串，我决定使用 `choices` 选项让 `argparse` 验证用户的输入是否在 `list('aeiou')` 中：

```
parser.add_argument('-v',
                    '--vowel',
                    help='The vowel to substitute'',
                    metavar='str',
                    type=str,
                    default='a',
                    choices=list('aeiou'))
```

即，`choices` 需要一个选项的 `list`。我可以传入 `['a', 'e', 'i', 'o', 'u']`，但这需要我输入很多。使用 `list('aeiou')` 并让 Python 将字符串 “aeiou” 转换为字符的 `list` 要简单得多。两种方法都会产生相同的结果，因为 `list(str)` 会创建一个包含给定字符串中各个字符的 `list`。记住，使用单引号或双引号无关紧要。任何用这两种类型之一括起来的值都是 `str`，即使它只是一个字符：

```
>>> ['a', 'e', 'i', 'o', 'u']
['a', 'e', 'i', 'o', 'u']
>>> list('aeiou')
['a', 'e', 'i', 'o', 'u']
```

我们甚至可以为此编写一个测试。没有错误意味着它是可以的：

```
>>> assert ['a', 'e', 'i', 'o', 'u'] == list('aeiou')
```

下一个任务是检测 `text` 是否是应该读取文本的文件名，或者它本身是文本。这是我在第五章中使用过的相同代码，而且我又选择在 `get_args()` 函数内部处理 `text` 参数，这样，当我得到 `main()` 中的 `text` 时，它已经被处理过了。图 8.2 说明了我们如何将 `open()` 函数链接到文件句柄的 `read()` 方法，再链接到字符串的 `rstrip()` 方法。

```
if os.path.isfile(args.text):
    args.text = open(args.text).read().rstrip()
```

![图 8-2](img/8-2.png)

图 8.2 我们可以将方法链式连接起来以创建操作管道。`open()` 返回一个我们可以读取的文件句柄。`read()` 操作返回一个字符串，我们将它去除空白字符。

到目前为止，程序的用户参数已经全部经过审查。我们得到了来自命令行或文件的 `text`，并且我们已经验证了 `--vowel` 的值是允许的字符之一。对我来说，这段代码是一个单一的“单元”，我在其中处理了参数。现在可以通过返回参数来继续处理：

```
return args
```

### 8.3.2 八种替换元音的方法

您找到了多少种替换元音的方法？当然，您只需要一种方法来通过测试，但我希望您探索了语言的边缘，看看有多少不同的技术。我知道 Python 之禅说

应该只有一个——最好是只有一个——明显的方法来做这件事。

[www.python.org/dev/peps/pep-0020/](http://www.python.org/dev/peps/pep-0020/)

但我实际上来自 Perl 思维模式，其中“有多种方法可以做到”（TIMTOWTDI 或“Tim Toady”）。

#### 方法 1：遍历每个字符

第一种方法与我们在第四章中做的方法类似，我们在字符串上使用`for`循环来访问每个字符。以下是一些您可以复制并粘贴到`ipython` REPL 中的代码：

```
>>> text = 'Apples and Bananas!'             ①
>>> vowel = 'o'                              ②
>>> new_text = []                            ③
>>> for char in text:                        ④
...     if char in 'aeiou':                  ⑤
...         new_text.append(vowel)           ⑤
...     elif char in 'AEIOU':                ⑥
...         new_text.append(vowel.upper())   ⑥
...     else:
...         new_text.append(char)            ⑦
...
>>> text = ''.join(new_text)                 ⑧
>>> text
'Opplos ond Bononos!'
```

① 将文本设置为字符串“苹果和香蕉！”

② 将元音变量设置为字符串“o”。也就是说，我们将用这个字符替换所有的元音。

③ 将 new_text 变量设置为空列表。

④ 使用 for 循环遍历文本，将每个字符放入 char 变量中。

⑤ 如果字符在小写元音集合中，将元音“o”添加到新文本中。

⑥ 如果字符在 uppercase 元音集合中，将 vowel.upper()版本的“O”替换到新文本中。

⑦ 否则，将当前字符添加到新文本中。

⑧ 将 new_text 列表通过空字符串（''）连接成一个新字符串。

注意，一开始将`new_text`设为空字符串，然后连接新字符是完全可行的。采用这种方法，您就不需要在最后使用`str.join()`了。无论您喜欢哪种方式：

```
new_text += vowel
```

接下来我将向您展示几个替代解决方案。它们在功能上是等效的，因为它们都通过了测试——这里的目的是探索 Python 语言并理解它。对于替代解决方案，我将只展示`main()`函数。

#### 方法 2：使用 str.replace()方法

这里是一个使用`str.replace()`方法解决问题的方法：

```
def main():
    args = get_args()
    text = args.text
    vowel = args.vowel

    for v in 'aeiou':                                                     ①
        text = text.replace(v, vowel).replace(v.upper(), vowel.upper())   ②

    print(text)
```

① 遍历元音列表。我们不必在这里说 list('aeiou')——Python 会自动将字符串'aeiou'视为列表，因为我们正在使用它作为 for 循环中的列表上下文。

② 使用 str.replace()方法两次来替换文本中元音的两种大小写版本。

在本章前面，我提到了`str.replace()`方法，它将返回一个新的字符串，其中所有实例的一个字符串都被另一个字符串替换：

```
>>> s = 'foo'
>>> s.replace('o', 'a')
'faa'
>>> s.replace('oo', 'x')
'fx'
```

注意，原始字符串保持不变：

```
>>> s
'foo'
```

您不必链式调用两个`str.replace()`方法。它可以写成两个单独的语句，如图 8.3 所示。

![](img/8-3.png)

图 8.3 如果您更喜欢，可以将`str.replace()`的链式调用写成两个单独的语句。

#### 方法 3：使用 str.translate()方法

我们可以使用 `str.translate()` 方法解决这个问题吗？我在第四章展示了如何使用一个名为 `jumper` 的字典将字符“1”转换为字符“9”。在这个问题中，我们需要将所有的小写和大写元音（总共 10 个）转换为某个给定的 `vowel`。例如，要将所有元音转换为字母“o”，我们可以创建一个转换表 `t`，如下所示：

```
t = {'a': 'o',
     'e': 'o',
     'i': 'o',
     'o': 'o',
     'u': 'o',
     'A': 'O',
     'E': 'O',
     'I': 'O',
     'O': 'O',
     'U': 'O'}
```

我们可以使用 `t` 与 `str.translate()` 方法一起使用：

```
>>> 'Apples and Bananas'.translate(str.maketrans(t))
'Opplos ond Bononos'
```

如果您阅读 `str.maketrans()` 的文档，您会发现指定转换表的另一种方法是提供两个长度相等的字符串：

```
maketrans(x, y=None, z=None, /)
    Return a translation table usable for str.translate().

    If there is only one argument, it must be a dictionary mapping Unicode
    ordinals (integers) or characters to Unicode ordinals, strings or None.
    Character keys will be then converted to ordinals.
    If there are two arguments, they must be strings of equal length, and
    in the resulting dictionary, each character in x will be mapped to the
    character at the same position in y. If there is a third argument, it
    must be a string, whose characters will be mapped to None in the result.
```

第一个字符串应包含要替换的字母，即小写和大写元音 `'aeiouAEIOU'`。第二个字符串由用于替换的字母组成。我们希望用 `'ooooo'` 替换 `'aeiou'`，用 `'OOOOO'` 替换 `'AEIOU'`。我们可以使用 `*` 操作符（你通常将其与数值乘法关联）重复 `vowel` 五次。这（某种程度上）是“乘以”一个字符串，所以，好吧，我想：

```
>>> vowel * 5
'ooooo'
```

接下来我们处理大写版本：

```
>>> vowel * 5 + vowel.upper() * 5
'oooooOOOOO'
```

现在我们可以用一行代码创建转换表，如下所示：

```
>>> trans = str.maketrans('aeiouAEIOU', vowel * 5 + vowel.upper() * 5)
```

让我们检查 `trans` 表。我们将使用 `pprint.pprint()`（美化打印）函数，这样我们就可以轻松地阅读它：

```
>>> from pprint import pprint as pp
>>> pp(trans)
{65: 79,
 69: 79,
 73: 79,
 79: 79,
 85: 79,
 97: 111,
 101: 111,
 105: 111,
 111: 111,
 117: 111}
```

包围的括号 `{}` 告诉我们 `trans` 是一个 `dict`。每个字符都由其 *序数值* 表示，这是字符在 ASCII 表中的位置（[www.asciitable.com](http://www.asciitable.com)）。

您可以通过使用 `chr()` 和 `ord()` 函数在字符和它们的序数值之间来回转换。我们将在第十八章中探索并使用这些函数。以下是元音的 `ord()` 值：

```
>>> for char in 'aeiou':
...     print(char, ord(char))
...
a 97
e 101
i 105
o 111
u 117
```

您可以通过从 `ord()` 值开始来创建相同的输出，以获取 `chr()` 值：

```
>>> for num in [97, 101, 105, 111, 117]:
...     print(chr(num), num)
...
a 97
e 101
i 105
o 111
u 117
>>>
```

如果您想检查所有可打印字符的所有序数值，您可以运行此命令：

```
>>> import string
>>> for char in string.printable:
...     print(char, ord(char))
```

我没有包括输出，因为有 100 个可打印字符：

```
>>> print(len(string.printable))
100
```

因此，`trans` 表是从一个字符到另一个字符的映射，就像在第四章的“跳过五个”练习中一样。小写元音（“aeiou”）都映射到序数值 `111`，即“o”。大写元音（“AEIOU”）映射到 `79`，即“O”。您可以使用 `dict.items()` 方法遍历 `trans` 的键/值对以验证这一点：

```
>>> for x, y in trans.items():
...     print(f'{chr(x)} => {chr(y)}')
...
a => o
e => o
i => o
o => o
u => o
A => O
E => O
I => O
O => O
U => O
```

原始的 `text` 不会被 `str.translate()` 方法更改，因此我们可以用新版本覆盖 `text`。以下是我如何在解决方案中写下这个想法：

```
def main():
    args = get_args()
    vowel = args.vowel
    trans = str.maketrans('aeiouAEIOU', vowel * 5 + vowel.upper() * 5)   ①
    text = args.text.translate(trans)                                    ②
    print(text)
```

① 从每个元音（大小写）创建一个转换表，将其映射到相应的字符。小写元音将匹配小写元音参数，大写元音将匹配大写元音参数。

② 在文本变量上调用 `str.translate()` 方法，并将转换表作为参数传递。

关于`ord()`和`chr()`以及字典等的解释很多，但看看这个解决方案是多么简单和优雅。这比方法 1 短得多。更少的代码行（LOC）意味着更少的错误机会！

#### 方法 4：使用列表推导式

在方法 1 的基础上，我们可以使用列表推导式来显著缩短`for`循环。在第七章中，我们研究了字典推导式，作为使用`for`循环创建新字典的单行方法。这里我们可以做同样的事情，创建一个新的`list`：

```
def main():
    args = get_args()
    vowel = args.vowel
    text = [                                                              ①
        vowel if c in 'aeiou' else vowel.upper() if c in 'AEIOU' else c   ②
        for c in args.text
    ]
    print(''.join(text))                                                  ③
```

① 使用列表推导式处理`args.text`中的所有字符，创建一个名为`text`的新列表。

② 使用复合`if`表达式来处理三种情况：小写元音，大写元音和默认情况。

③ 通过在空字符串上连接`text`列表来打印翻译后的字符串。

让我们再谈谈列表推导式。例如，我们可以通过使用`range()`函数从起始数字到结束数字（不包括）获取数字，来生成 1 到 4 的数字的平方值的列表。在 REPL 中，我们必须使用`list()`函数来强制生成值，但通常你的代码不需要这样做：

```
>>> list(range(1, 5))
[1, 2, 3, 4]
```

注意`range()`是 Python 中另一个*惰性*函数的例子，这意味着它实际上不会产生值，直到你的程序需要它们--一个惰性函数是一个承诺去做某事。如果你的程序以这种方式分支，以至于你永远不会需要产生值，那么工作就不会完成，这意味着你的代码更高效。

我们可以写一个`for`循环来`print()`平方数：

```
>>> for num in range(1, 5):
...     print(num ** 2)
...
1
4
9
16
```

而不是打印值，想象一下我们想要创建一个包含这些值的新`list`。一种方法是在`for`循环中创建一个空的`list`，然后使用`list.append()`在循环中添加每个值：

```
>>> squares = []
>>> for num in range(1, 5):
...     squares.append(num ** 2)
```

现在，我们可以验证我们得到了我们的平方数：

```
>>> assert len(squares) == 4
>>> assert squares == [1, 4, 9, 16]
```

我们可以使用列表推导式在更少的代码行中实现相同的结果，如图 8.4 所示。

```
>>> [num ** 2 for num in range(1, 5)]
[1, 4, 9, 16]
```

![图 8-4](img/8-4.png)

图 8.4 列表推导式通过一个`for`循环遍历源值来创建一个新的列表。

我们可以将这个列表赋值给变量`squares`并验证我们是否仍然得到了预期的结果。问问自己，你更愿意维护哪种版本的代码：带有`for`循环的较长的版本，还是带有列表推导式的较短的版本？

```
>>> squares = [num ** 2 for num in range(1, 5)]
>>> assert len(squares) == 4
>>> assert squares == [1, 4, 9, 16]
```

对于这个程序的版本，我们将把方法 1 中的`if`/`elif`/`else`逻辑压缩成一个复合`if`表达式。首先，让我们看看我们如何缩短`for`循环版本：

```
>>> text = 'Apples and Bananas!'
>>> new = []
>>> for c in text:
...     new.append(vowel if c in 'aeiou' else vowel.upper() if c in 'AEIOU' else c)
...
>>> ''.join(new)
'Opplos ond Bononos!'
```

图 8.5 显示了表达式的各个部分如何与原始的`if`/`elif`/`else`匹配：

![图 8-5](img/8-5.png)

图 8.5 三种条件分支可以用两个`if`表达式来编写。

现在，让我们将其转换为列表推导式：

```
>>> text = 'Apples and Bananas!'
>>> new_text = [
...     vowel if c in 'aeiou' else vowel.upper() if c in 'AEIOU' else c   ①
...     for c in text ]                                                   ②
...
>>> ''.join(new_text)
'Opplos ond Bononos!'
```

① 使用复合`if`表达式选择字符。

② 对文本中的每个字符执行此操作。

代码比之前的`for`循环更密集，但它在以下方面有优势：

+   列表推导式更短，并生成我们的列表，而不是使用`list.append()`的副作用。

+   如果我们忘记其中一个条件分支，复合`if`表达式将无法编译。

#### 方法 5：使用带有函数的列表推导式

列表推导式中的复合`if`表达式足够复杂，可能应该是一个函数。我们可以使用`def`语句定义一个新的函数，并调用它`new_char()`。它接受一个我们将称之为`c`的字符。之后，我们可以使用与之前相同的复合`if`表达式：

```
def main():
    args = get_args()
    vowel = args.vowel

    def new_char(c):                                                            ①
        return vowel if c in 'aeiou' else vowel.upper() if c in 'AEIOU' else c  ②

    text = ''.join([new_char(c) for c in args.text])                            ③

    print(text)
```

① 定义一个函数来选择新字符。请注意，它使用元音变量，因为函数是在同一作用域内声明的。这被称为闭包，因为`new_char()`封闭在变量上。

② 使用复合`if`表达式选择正确的字符。

③ 使用列表推导式处理文本中的所有字符。

你可以通过在你的 REPL 中放入以下内容来玩`new_char()`函数：

```
vowel = 'o'
def new_char(c):
    return vowel if c in 'aeiou' else vowel.upper() if c in 'AEIOU' else c
```

如果参数是元音字母，它应该始终返回字母“o”：

```
>>> new_char('a')
'o'
```

如果参数是大写元音，它应该返回“O”：

```
>>> new_char('A')
'O'
```

否则，它应该返回给定的字符：

```
>>> new_char('b')
'b'
```

我们可以使用`new_char()`函数通过列表推导式处理`text`中的所有字符：

```
>>> text = 'Apples and Bananas!'
>>> text = ''.join([new_char(c) for c in text])
>>> text
'Opplos ond Bononos!'
```

注意，`new_char()`函数是在`main()`函数内部声明的。是的，你可以这样做！然后函数就只在`main()`函数内部“可见”。我这样做是因为我们想在函数内部引用`vowel`变量，而不需要将其作为参数传递。

例如，让我们定义一个`foo()`函数，它内部有一个`bar()`函数。我们可以调用`foo()`，然后它会调用`bar()`。但从`foo()`外部，`bar()`函数不存在（它“不可见”或“不在作用域内”）。

```
>>> def foo():
...     def bar():
...         print('This is bar')
...     bar()
...
>>> foo()
This is bar
>>> bar()
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'bar' is not defined
```

我在`main()`内部声明了`new_char()`函数，因为我想要在函数内部引用`vowel`变量，如图 8.6 所示。因为`new_char()`“封闭”在`vowel`周围，它是一种特殊类型的函数，称为*闭包*。

![](img/8-6.png)

图 8.6 `new_char()`函数只能在`main()`函数内部看到。它创建了一个闭包，因为它引用了`vowel`变量。`main()`外部代码无法看到或调用`new_char()`。

如果我们不将其作为闭包编写，我们将不得不将`vowel`作为参数传递：

```
def main():
    args = get_args()
    print(''.join([new_char(c, args.vowel) for c in args.text]))   ①

def new_char(char, vowel):                                         ②
    return vowel if char in 'aeiou' else \
        vowel.upper() if char in 'AEIOU' else char
```

① 我们需要将`args.vowel`作为参数传递给`new_char()`函数。

② 元音只可见于`main()`函数内部。由于`new_char()`不再在同一作用域内声明，我们需要将元音作为参数接受。

尽管闭包方法很有趣，但这个版本可能更容易理解。它也更容易为它编写单元测试，这是我们很快就会开始做的事情。

#### 方法 6：使用`map()`函数

对于这种方法，我将介绍`map()`函数，因为它与列表推导式非常相似。`map()`函数接受两个参数：

+   一个函数

+   一个像列表、惰性函数或生成器这样的可迭代对象

![图 8-unnumb-3.png](img/8-unnumb-3.png)

我喜欢把`map()`想象成一个喷漆间--你把喷漆间装满，比如说，蓝色油漆。未上漆的汽车进去，涂上蓝色油漆，然后蓝色的汽车出来。

我们可以通过在前面添加字符串“blue”来创建一个“paint”汽车的功能：

```
>>> list(map(lambda car: 'blue ' + car, ['BMW', 'Alfa Romeo', 'Chrysler']))
['blue BMW', 'blue Alfa Romeo', 'blue Chrysler']
```

| 你在这里看到的第一个参数以关键字`lambda`开头，它用于创建一个*匿名*函数。使用常规的`def`关键字时，函数名跟在后面。使用`lambda`时，没有名字，只有参数列表和函数体。 | ![图 8-unnumb-4.png](img/8-unnumb-4.png) |
| --- | --- |

例如，一个`add1()`函数将`1`加到值上是一个常规的命名函数：

```
def add1(n):
    return n + 1
```

它按预期工作：

```
>>> assert add1(10) == 11
>>> assert add1(add1(10)) == 12
```

将前面的定义与使用`lambda`创建的、分配给变量`add1`的定义进行比较：

```
>>> add1 = lambda n: n + 1
```

这种`add1`的定义在功能上与第一个版本等效。我们像调用`add1()`函数一样调用它：

```
>>> assert add1(10) == 11
>>> assert add1(add1(10)) == 12
```

`lambda`的体是一个简短的表达式（通常是单行）。因为没有`return`语句，所以表达式的最终评估是自动返回的。在图 8.7 中，你可以看到`lambda`将返回`n + 1`的结果。

![图 8.7](img/8-7.png)

图 8.7 `def`和`lambda`都用于创建函数。

在`add1`定义的两个版本中，无论是使用`def`还是`lambda`，函数的参数都是`n`。在常规的命名函数中，`def add(n)`，参数定义在函数名后的括号内。而在`lambda n`版本中，没有函数名，也没有围绕参数`n`的括号。

你可以使用这两种类型的函数的方式没有区别。它们都是函数：

```
>>> type(lambda x: x)
<class 'function'>
```

如果你习惯于在列表推导中使用`add1()`，就像这样，

```
>>> [add1(n) for n in [1, 2, 3]]
[2, 3, 4]
```

使用`map()`函数只需很短的一步。

`map()`函数是一个惰性函数，就像我们之前看过的`range()`函数。它不会在真正需要时创建值，而列表推导则会立即生成结果列表。我个人不太担心代码的性能，而更关心可读性。当我为自己编写代码时，我更喜欢使用`map()`，但你应该编写对你和你的队友最有意义的代码。

要在 REPL 中强制`map()`的结果，我们需要使用`list()`函数：

```
>>> list(map(add1, [1, 2, 3]))
[2, 3, 4]
```

| 我们可以在一行中用`add1()`代码编写列表推导：

```
>>> [n + 1 for n in [1, 2, 3]]
[2, 3, 4]
```

这看起来非常类似于`lambda`代码（如图 8.8 所示）：

```
>>> list(map(lambda n: n + 1, [1, 2, 3]))
[2, 3, 4]
```

这里是如何使用`map()`的示例：| ![图 8.8](img/8-8.png)图 8.8 `map()`函数将创建一个新的列表，通过将可迭代对象的每个元素通过给定的函数进行处理。

```
def main():
    args = get_args()
    vowel = args.vowel
    text = map(                                               ①
        lambda c: vowel if c in 'aeiou' else vowel.upper()    ②
        if c in 'AEIOU' else c, args.text)                    ③

    print(''.join(text))                                      ④
```

① `map()`函数的第一个参数需要一个函数，第二个参数需要一个可迭代对象。

② 使用`lambda`创建一个接受字符`c`的匿名函数。

③ `args.text` 是 `map()` 的第二个参数。技术上，`args.text` 是一个字符串，但由于 `map()` 预期这个参数是一个列表，字符串将被强制转换为列表。

④ `map()` 将新的列表返回到 `text` 变量。我们使用空字符串将其连接起来以打印它。

高阶函数

`map()` 函数被称为 *高阶函数* (HOF)，因为它接受 *另一个函数* 作为参数，这非常酷。稍后我们将使用另一个名为 `filter()` 的高阶函数。

#### 方法 7：使用带命名函数的 `map()`

我们不需要使用带有 `lambda` 表达式的 `map()`。任何函数都可以工作，所以让我们回到使用我们的 `new_char()` 函数：

```
def main():
    args = get_args()
    vowel = args.vowel

    def new_char(c):                              ①
        return vowel if c in 'aeiou' else vowel.upper() if c in 'AEIOU' else c

    print(''.join(map(new_char, args.text)))      ②
```

① 定义一个将返回正确字符的函数。请注意，我正在使用闭包版本以便引用“元音”参数。

② 使用 `map()` 将 `new_char()` 函数应用于 `args.text` 中的所有字符。结果是字符列表，我们可以使用 `str.join()` 将它们转换成一个新的字符串以供打印。

注意 `map()` 使用 `new_char` *不带括号* 作为第一个参数。如果你添加了括号，你将 *调用* 函数，并会看到这个错误：

```
>>> text = ''.join(map(new_char(), text))
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: new_char() missing 1 required positional argument: 'c'
```

如图 8.9 所示，`map()` 从 `text` 中取每个字符，并将其作为参数传递给 `new_char()` 函数，该函数决定是否返回一个 `元音` 或原始字符。映射这些字符的结果是一个新的字符列表，我们使用空字符串 `str.join()` 来创建 `text` 的新版本。

![](img/8-9.png)

图 8.9 `map()` 将给定的函数应用于可迭代对象的每个元素。字符串将被处理为字符列表。

#### 方法 8：使用正则表达式

*正则表达式* 是描述文本模式的一种方式。正则表达式（也称为“regexes”）是一个独立的领域特定语言（DSL）。它们实际上与 Python 完全无关。它们有自己的语法和规则，并且被用于许多地方，从命令行工具到数据库。正则表达式非常强大，值得花时间学习。

要使用正则表达式，你必须在你的代码中 `import` `re` 来导入正则表达式模块：

```
>>> import re
```

在这个例子中，我们试图找到元音字符，我们可以将其定义为字母“a”、“e”、“i”、“o”和“u”。为了使用正则表达式描述这个想法，我们将这些字符放在方括号内：

```
>>> pattern = '[aeiou]'
```

我们可以使用“替换”函数 `re.sub()` 来查找所有元音并将其替换为给定的 `元音`。元音 `'[aeiou]'` 两侧的方括号创建了一个 *字符类*，意味着匹配方括号内列出的任何字符。

第二个参数是要替换的字符串，这里它是用户提供的 `vowel`。第三个参数是我们想要更改的字符串，即用户的 `text`：

```
>>> vowel = 'o'
>>> re.sub(pattern, vowel, 'Apples and bananas!')
'Applos ond bononos!'
```

这样就遗漏了大写字母“A”，所以我们必须同时处理大小写。下面是我们可以这样写的示例：

```
def main():
    args = get_args()
    text = args.text
    vowel = args.vowel
    text = re.sub('[aeiou]', vowel, text)           ①
    text = re.sub('[AEIOU]', vowel.upper(), text)   ②
    print(text)
```

① 将任何小写元音替换为给定的元音（由于 get_args()中的限制，它是小写的）。

② 将任何大写元音替换为大写元音。

如果你愿意，我们可以将两个`re.sub()`调用压缩成一个，就像我们之前展示的`str.replace()`方法一样：

```
>>> text = 'Apples and Bananas!'
>>> text = re.sub('[AEIOU]', vowel.upper(), re.sub('[aeiou]', vowel, text))
>>> text
'Opplos ond Bononos!'
```

与其他所有解决方案相比，最大的不同之处在于我们使用正则表达式来描述我们正在寻找的内容。我们不必编写识别元音的代码。这更像是*声明式*编程。我们声明我们想要什么，然后计算机完成繁重的工作！

## 8.4 使用测试进行重构

解决这个问题的方法有很多。最重要的步骤是确保你的程序能够正常工作。测试让你知道何时达到这一点。从那里，你可以探索其他解决问题的方法，并继续使用测试来确保你的程序仍然是正确的。

测试为你提供了极大的创造性自由。始终思考你可以为你的程序编写的测试，这样当你在以后更改它们时，它们总是会保持工作。

我展示了多种解决这个看似简单问题的方法。其中一些使用高阶函数和正则表达式的技术相当高级。这可能会感觉像是用大锤敲打钉子，但我想开始介绍一些编程思想，这些思想我将在后面的章节中反复提及。

如果你只真正理解了前几个解决方案，那也行！只要跟着我。你看到这些想法在不同环境中应用得越多，它们就越会开始变得有意义。

## 8.5 进一步探索

编写一个版本的程序，将多个相邻的元音压缩成一个替换值。例如，“quick”应该变成“qack”，而不是“qaack”。

## 摘要

+   你可以使用`argparse`将一个参数的值限制为你定义的`choices`列表。

+   字符串不能直接修改，但`str.replace()`和`str.translate()`方法可以从现有字符串创建一个*新修改过的字符串*。

+   字符串上的`for`循环将迭代字符串的字符。

+   列表推导是一种简写方式，可以在`[]`内编写`for`循环以创建一个新的`list`。

+   函数可以定义在其他函数内部。它们的可见性因此限制在封装函数内。

+   函数可以引用同一作用域内声明的变量，从而创建闭包。

+   `map()`函数类似于列表推导。它将通过将某个函数应用于给定列表的每个成员来创建一个新的、修改后的列表。原始列表将不会被改变。

+   正则表达式通过`re`模块提供了一种描述文本模式的语法。`re.sub()`方法将找到的模式替换为新文本。原文将保持不变。
