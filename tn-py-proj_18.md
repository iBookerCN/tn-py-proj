# 17 Mad Libs：使用正则表达式

| 当我还是个小男孩时，我们经常玩好几个小时的游戏《疯狂填空》。请注意，这是在电脑、电视、收音机或甚至纸张出现之前。不，别误会，我们确实有纸张。无论如何，重点是当时我们只有《疯狂填空》可以玩，我们非常喜欢它！现在你也必须玩！ | ![](img/17-unnumb-1.png)  |
| --- | --- |

在本章中，我们将编写一个名为 mad.py 的程序，该程序将读取作为位置参数给出的文件，并找到所有尖括号中的占位符，如 `<verb>` 或 `<adjective>`。对于每个占位符，我们将提示用户请求的词性，例如“给我一个动词”和“给我一个形容词”。（请注意，你需要使用正确的冠词，就像在第二章中一样。）然后，用户提供的每个值将替换文本中的占位符，所以如果用户说`drive`作为动词，那么文本中的 `<verb>` 将被替换为 `drive`。当所有占位符都被用户输入替换后，我们将打印出新的文本。

在 17_mad_libs/inputs 目录中有一个包含一些示例文件的目录，你可以使用这些文件，但我也鼓励你创建自己的。例如，这里是一个“狐狸”文本的版本：

```
$ cd 17_mad_libs
$ cat inputs/fox.txt
The quick <adjective> <noun> jumps <preposition> the lazy <noun>.
```

当程序以该文件作为输入运行时，它将询问每个占位符，然后打印出愚蠢的内容：

```
$ ./mad.py inputs/fox.txt
Give me an adjective: surly
Give me a noun: car
Give me a preposition: under
Give me a noun: bicycle
The quick surly car jumps under the lazy bicycle.
```

默认情况下，这是一个交互式程序，将使用 `input()` 提示来询问用户的答案，但为了测试目的，我们将有一个 `-i` 或 `--inputs` 选项，以便测试套件可以传递所有答案并绕过交互式 `input()` 调用：

```
$ ./mad.py inputs/fox.txt -i surly car under bicycle
The quick surly car jumps under the lazy bicycle.
```

在这个练习中，你将

+   学习使用 `sys.exit()` 来停止你的程序并指示错误状态

+   学习使用正则表达式进行贪婪匹配

+   使用 `re.findall()` 找到所有正则表达式的匹配项

+   使用 `re.sub()` 将找到的模式替换为新文本

+   探索不使用正则表达式编写解决方案的方法

## 17.1 编写 mad.py

首先，在 17_mad_libs 目录中创建程序 mad.py，使用 new.py 或将模板/template.py 复制到 17_mad_libs/mad.py。你还应该定义位置参数 `file` 为可读文本文件，使用 `type=argparse.FileType('rt')`。`-i` 或 `--inputs` 选项应使用 `nargs='*'` 来定义零个或多个 `str` 值的列表。

之后，当没有提供参数或提供 `-h` 或 `--help` 标志时，你的程序应该能够生成用法说明：

```
$ ./mad.py -h
usage: mad.py [-h] [-i [input [input ...]]] FILE

Mad Libs

positional arguments:
  FILE                  Input file

optional arguments:
  -h, --help            show this help message and exit
  -i [input [input ...]], --inputs [input [input ...]]
                        Inputs (for testing) (default: None)
```

如果给定的 `file` 参数不存在，程序应该报错：

```
$ ./mad.py blargh
usage: mad.py [-h] [-i [str [str ...]]] FILE
mad.py: error: argument FILE: can't open 'blargh': \
[Errno 2] No such file or directory: 'blargh'
```

如果文件的文本中没有 `<>` 占位符，程序应该打印一条消息并退出，返回错误值（非 `0`）。请注意，这个错误不需要打印用法说明，因此你不需要像以前练习中那样使用 `parser.error()`：

```
$ cat no_blanks.txt
This text has no placeholders.
$ ./mad.py no_blanks.txt
"no_blanks.txt" has no placeholders.
```

图 17.1 显示了一个字符串图，帮助你可视化程序。

![](img/17-1.png)

图 17.1 Mad Libs 程序必须有一个输入文件。它也可能有一个用于替换的字符串列表，或者它会交互式地询问用户输入值。

### 17.1.1 使用正则表达式查找尖角部分

我们之前已经讨论过将整个文件读入内存可能存在的风险。由于我们将在程序中解析文本以查找所有 `<...>` 段落，我们确实需要一次性读取整个文件。我们可以通过链式调用适当的函数来实现这一点：

```
>>> text = open('inputs/fox.txt').read().rstrip()
>>> text
'The quick <adjective> <noun> jumps <preposition> the lazy <noun>.'
```

我们正在寻找角括号内的文本模式，所以让我们使用正则表达式。我们可以找到这样的字面量 `<` 字符（见图 17.2）：

```
>>> import re
>>> re.search('<', text)
<re.Match object; span=(10, 11), match='<'>
```

![图片](img/17-2.png)

图 17.2 匹配一个字面量的小于号

现在我们来找到那个括号的配对。正则表达式中的 `.` 表示“任何东西”，我们可以在它后面添加一个 `+` 来表示“一个或多个”。我将捕获这个匹配，以便更容易看到：

```
>>> match = re.search('(<.+>)', text)
>>> match.group(1)
'<adjective> <noun> jumps <preposition> the lazy <noun>'
```

如图 17.3 所示，它匹配到了字符串的末尾，而不是在第一个可用的 `>` 处停止。当你使用 `*` 或 `+` 来表示零、一或多个时，正则表达式引擎通常会在“或更多”部分上“贪婪”。模式匹配超出了我们想要的范围，但从技术上讲，它确实匹配了我们描述的内容。记住，`.` 表示 *任何东西*，而右角括号（或大于号）也是“任何东西”。它尽可能多地匹配字符，直到找到最后一个右角括号停止，这就是为什么这个模式被称为“贪婪”。

![图片](img/17-3.png)

图 17.3 匹配一个或多个的加号是一个贪婪匹配，匹配尽可能多的字符。

我们可以通过将 `+` 改为 `+?` 来使正则表达式“非贪婪”，这样它就会匹配可能的最短字符串（见图 17.4）：

```
>>> re.search('<.+?>', text)
<re.Match object; span=(10, 21), match='<adjective>'>
```

![图片](img/17-4.png)

图 17.4 加号后面的问号使得正则表达式在可能的最短匹配处停止。

而不是使用 `.` 来表示“任何东西”，更准确的说法是我们想要匹配一个或多个不是任意一个角括号的“任何东西”。字符类 `[<>]` 会匹配任一括号。我们可以通过将一个撇号（`^`）作为类的第一个字符来取反（或补全）这个类，所以我们有 `[^<>]`（见图 17.5）。这将匹配任何不是左括号或右括号的字符：

```
>>> re.search('<[^<>]+>', text)
<re.Match object; span=(10, 21), match='<adjective>'>
```

![图片](img/17-5.png)

图 17.5 用于匹配除角括号之外任何内容的取反字符类

为什么在取反的类中同时使用两个括号？难道右括号就足够了吗？嗯，我是为了防止*不平衡*的括号。只有右括号的话，它会匹配这段文本（见图 17.6）：

```
>>> re.search('<[^>]+>', 'foo <<bar> baz')
<re.Match object; span=(4, 10), match='<<bar>'>
```

![图片](img/17-6.png)

图 17.6 这个正则表达式留下了匹配不平衡括号的可能性。

但是，在取反的类中同时使用两个括号，它找到了正确的、平衡的配对（见图 17.7）：

```
>>> re.search('<[^<>]+>', 'foo <<bar> baz')
<re.Match object; span=(5, 10), match='<bar>'>
```

![图片](img/17-7.png)

图 17.7 这个正则表达式找到了正确平衡的括号和包含的文本。

我们将添加两组括号`()`。第一组将捕获整个占位符模式（见图 17.8）：

```
>>> match = re.search('(<([^<>]+)>)', text)
>>> match.groups()
('<adjective>', 'adjective')
```

![图片](img/17-8.png)

图 17.8 外层括号捕获了方括号和文本。

另一组是为了捕获`<>`内的字符串（见图 17.9）：

![图片](img/17-9.png)

图 17.9 内层括号只捕获文本。

有一个非常方便的函数叫做`re.findall()`，它将返回所有匹配的文本组作为一个包含`tuple`值的`list`：

```
>>> from pprint import pprint
>>> matches = re.findall('(<([^<>]+)>)', text)
>>> pprint(matches)
[('<adjective>', 'adjective'),
 ('<noun>', 'noun'),
 ('<preposition>', 'preposition'),
 ('<noun>', 'noun')]
```

注意，捕获组是按照它们打开括号的顺序返回的，所以整个占位符是每个`tuple`的第一个成员，包含的文本是第二个。我们可以遍历这个`list`，将每个`tuple`解包到变量中（见图 17.10）：

```
>>> for placeholder, name in matches:
...     print(f'Give me {name}')
...
Give me adjective
Give me noun
Give me preposition
Give me noun
```

![图片](img/17-10.png)

图 17.10 由于列表包含 2 元组，我们可以在`for`循环中将它们解包成两个变量。

你应该插入正确的冠词（“a”或“an”，就像你在第二章中做的那样）作为`input()`的提示。

### 17.1.2 停止和打印错误

如果我们在文本中找不到占位符，我们需要打印一条错误信息。将错误信息打印到`STDERR`（标准错误）是很常见的，而`print()`函数允许我们指定一个`file`参数。我们将使用`sys.stderr`，就像我们在第九章中做的那样。为了做到这一点，我们需要导入该模块：

```
import sys
```

你可能还记得，`sys.stderr`就像一个已经打开的文件句柄，所以没有必要调用`open()`：

```
print('This is an error!', file=sys.stderr)
```

如果确实没有占位符，我们应该以错误值退出程序，以向操作系统指示程序未能正常运行。程序的正常退出值是`0`，表示“零错误”，因此我们需要退出时使用一个不是`0`的`int`值。我总是使用`1`：

```
sys.exit(1)
```

其中一个测试检查你的程序是否可以检测到缺失的占位符，以及你的程序是否正确退出。

你也可以使用字符串值调用`sys.exit()`，在这种情况下，字符串将被打印到`sys.stderr`，并且程序将以值`1`退出：

```
sys.exit('This will kill your program and print an error message!')
```

### 17.1.3 获取值

对于文本中的每一个词性部分，我们需要一个值，这个值要么来自`--inputs`参数，要么直接来自用户。如果我们没有`--inputs`，我们可以使用`input()`函数从用户那里获取答案。

`input()`函数接受一个`str`值作为提示：

```
>>> value = input('Give me an adjective: ')
Give me an adjective: blue
```

它返回用户在按下回车键之前输入的`str`值：

```
>>> value
'blue'
```

然而，如果我们有输入值，我们可以使用这些值而不必使用`input()`函数。我之所以让你处理`--inputs`选项，是为了测试目的。你可以安全地假设你将始终有与占位符相同数量的输入（见图 17.11）。

![图片](img/17-11.png)

图 17.11 如果从命令行提供输入，它们将与文本中的占位符匹配。

例如，你可能将以下内容作为 fox.txt 示例程序的`--inputs`选项：

```
>>> inputs = ['surly', 'car', 'under', 'bicycle']
```

你需要从`inputs`中移除并返回第一个字符串，“surly”，你需要使用`list.pop()`方法，但默认情况下它会移除*最后一个*元素：

```
>>> inputs.pop()
'bicycle'
```

`list.pop()`方法可以接受一个可选参数，以指示你想要移除的元素的索引。你能想出如何让它工作吗？如果你卡住了，请务必阅读`help(list.pop)`。

### 17.1.4 替换文本

当你有每个占位符的值时，你需要将它们替换到文本中。我建议你查看`re.sub()`（替换）函数，它将替换与给定正则表达式匹配的任何文本为其他值。我确实建议你阅读`help(re.sub)`：

```
sub(pattern, repl, string, count=0, flags=0)
    Return the string obtained by replacing the leftmost
    non-overlapping occurrences of the pattern in string by the
    replacement repl.
```

我不想泄露结局，但你将需要使用类似于前面的模式来将每个`<placeholder>`替换为每个`value`。

注意，使用`re.sub()`函数解决问题不是强制性的。实际上，我向你挑战，尝试编写一个完全不使用`re`模块的解决方案。现在去编写程序，并使用测试来指导你！

## 17.2 解决方案

你是否对正则表达式越来越熟悉了？我知道它们很复杂，但真正理解它们将比你想象的更有帮助。

```
#!/usr/bin/env python3
"""Mad Libs"""

import argparse
import re
import sys

# --------------------------------------------------
def get_args():
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Mad Libs',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file',                                                ①
                        metavar='FILE',
                        type=argparse.FileType('rt'),
                        help='Input file')

    parser.add_argument('-i',                                                  ②
                        '--inputs',
                        help='Inputs (for testing)',
                        metavar='input',
                        type=str,
                        nargs='*')

    return parser.parse_args()

# --------------------------------------------------
def main():
    """Make a jazz noise here"""

    args = get_args()
    inputs = args.inputs
    text = args.file.read().rstrip()                                           ③
    blanks = re.findall('(<([^<>]+)>)', text)                                  ④

    if not blanks:                                                             ⑤
        sys.exit(f'"{args.file.name}" has no placeholders.')                   ⑥

    tmpl = 'Give me {} {}: '                                                   ⑦
    for placeholder, pos in blanks:                                            ⑧
        article = 'an' if pos.lower()[0] in 'aeiou' else 'a'                   ⑨
        answer = inputs.pop(0) if inputs else input(tmpl.format(article, pos)) ⑩
        text = re.sub(placeholder, answer, text, count=1)                      ⑪

    print(text)                                                                ⑫

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① 文件参数应该是一个可读的文本文件。

② --inputs 选项可以有零个或多个字符串。

③ 打开并读取输入文件，去除尾随换行符。

④ 使用正则表达式找到所有匹配左尖括号、后跟一个或多个不是左尖括号或右尖括号的任何字符、然后是右尖括号的匹配项。使用两个捕获组来捕获整个表达式和括号内的文本。

⑤ 检查是否存在占位符。

⑥ 向 STDERR 打印消息，指出指定的文件不包含占位符，并以非零状态退出程序，向操作系统指示错误。

⑦ 创建一个字符串模板，用于提示用户输入。

⑧ 遍历空格，将每个元组解包到变量中。

⑨ 根据名词短语的第一个字母选择正确的冠词：“an”用于以元音字母开头的那些，否则用“a”。

⑩ 如果有输入，移除第一个用于答案；否则，使用 input()提示用户输入一个值。

⑪ 将当前占位符文本替换为用户的答案。使用 count=1 确保只替换第一个值。覆盖现有的文本值，以便在循环结束时所有占位符都将被替换。

⑫ 将结果文本打印到 STDOUT。

## 17.3 讨论

我们首先定义好我们的参数。输入 `file` 应该使用 `type=argparse.FileType('rt')` 声明，这样 `argparse` 将验证该参数是否为可读文本文件。`--inputs` 是可选的，因此我们可以使用 `nargs='*'` 来表示零个或多个字符串。如果没有提供输入，默认值将是 `None`，所以请确保你不要假设它是一个 `list` 并尝试在 `None` 上执行列表操作。

### 17.3.1 使用正则表达式进行替换

在使用 `re.sub()` 时，有一个微小的错误在等待着你。假设我们已将第一个 `<adjective>` 替换为“blue”，所以我们有这个：

```
>>> text = 'The quick blue <noun> jumps <preposition> the lazy <noun>.'
```

现在我们想将 `<noun>` 替换为“dog”，所以我们尝试这样做：

```
>>> text = re.sub('<noun>', 'dog', text)
```

让我们检查一下 `text` 的值：

```
>>> text
'The quick blue dog jumps <preposition> the lazy dog.'
```

由于字符串 `<noun>` 有两个实例，它们都被替换成了“dog”，如图 17.12 所示。

![](img/17-12.png)

图 17.12 `re.sub()` 函数将替换所有匹配项。

我们必须使用 `count=1` 来确保只更改第一个出现（见图 17.13）：

```
>>> text = 'The quick blue <noun> jumps <preposition> the lazy <noun>.'
>>> text = re.sub('<noun>', 'dog', text, count=1)
>>> text
'The quick blue dog jumps <preposition> the lazy <noun>.'
```

![](img/17-13.png)

图 17.13 使用 `count` 选项限制 `re.sub()` 的替换次数。

现在我们可以继续替换其他占位符。

### 17.3.2 不使用正则表达式查找占位符

我相信本章前面关于正则表达式解决方案的解释是充分的。我发现那个解决方案相当优雅，但当然可以不使用正则表达式来解决这个问题。下面是我可能手动解决它的方法。

首先，我需要一个方法来搜索文本中的 `<...>`。我开始编写一个测试，帮助我想象我可能给我的函数提供什么，以及对于好值和坏值我可能期望得到什么结果。

当模式缺失时，我决定返回 `None`，当模式存在时，返回 `(start, stop)` 索引的元组：

```
def test_find_brackets():
    """Test for finding angle brackets"""
    assert find_brackets('') is None                  ①
    assert find_brackets('<>') is None                ②
    assert find_brackets('<x>') == (0, 2)             ③
    assert find_brackets('foo <bar> baz') == (4, 8)   ④
```

① 没有文本，因此它应该返回 None。

② 有角度括号，但它们内部没有任何文本，因此应该返回 None。

③ 模式应该位于字符串的开头。

④ 模式应该位于字符串的更深处。

现在我需要编写满足那个测试的代码。这是我写的：

```
def find_brackets(text):
    """Find angle brackets"""
    start = text.index('<') if '<' in text else -1                           ①
    stop = text.index('>') if start >= 0 and '>' in text[start + 2:] else -1 ②
    return (start, stop) if start >= 0 and stop >= 0 else None               ③
```

① 如果在文本中找到了左括号，则找到其索引。

② 如果在左括号后两个位置找到了右括号，则找到其索引。

③ 如果找到了两个括号，则返回它们的起始和结束位置；否则，返回 None。

这个函数工作得足够好，可以通过给定的测试，但它并不完全正确，因为它将返回一个包含不平衡括号的区域：

```
>>> text = 'foo <<bar> baz'
>>> find_brackets(text)
[4, 9]
>>> text[4:10]
'<<bar>'
```

这可能看起来不太可能，但我选择角度括号让你想到像 `<head>` 和 `<img>` 这样的 HTML 标签。HTML 以其不正确而闻名，可能是因为它是手工生成的，有人弄错了标签，或者是因为生成 HTML 的工具有错误。关键是大多数网络浏览器在解析 HTML 时必须相当宽松，看到像 `<<head>` 这样的不正确标签而不是正确的 `<head>` 并不令人意外。

另一方面，正则表达式版本专门通过使用类 `[^<>]` 来定义不能包含任何尖括号的文本，以防止匹配不平衡的括号。我可以编写一个 `find_brackets()` 的版本，它只找到平衡的括号，但老实说，这并不值得。这个函数指出，正则表达式引擎的一个优点是它可以找到一个部分匹配（第一个左括号），看到它无法完成匹配，然后重新开始（在下一个左括号处）。自己编写这将是乏味的，而且坦白说，并不那么有趣。

尽管如此，这个函数适用于所有给定的测试输入。注意，它一次只返回一组括号。在我找到每一组括号之后，我将更改文本，这可能会改变任何后续括号的开头和结尾位置，因此最好一次处理一组。

这里是如何将其集成到 `main()` 函数中的：

```
def main():
    args = get_args()
    inputs = args.inputs
    text = args.file.read().rstrip()
    had_placeholders = False                                                   ①
    tmpl = 'Give me {} {}: '                                                   ②

    while True:                                                                ③
        brackets = find_brackets(text)                                         ④
        if not brackets:                                                       ⑤
            break                                                              ⑥

        start, stop = brackets                                                 ⑦
        placeholder = text[start:stop + 1]                                     ⑧
        pos = placeholder[1:-1]                                                ⑨
        article = 'an' if pos.lower()[0] in 'aeiou' else 'a'                   ⑩
        answer = inputs.pop(0) if inputs else input(tmpl.format(article, pos)) ⑪
        text = text[0:start] + answer + text[stop + 1:]                        ⑫
        had_placeholders = True                                                ⑬

    if had_placeholders:                                                       ⑭
        print(text)                                                            ⑮
    else:
        sys.exit(f'"{args.file.name}" has no placeholders.')                   ⑯
```

① 创建一个变量来跟踪我们是否找到了占位符。假设最坏的情况。

② 创建一个用于 input() 提示的模板。

③ 开始一个无限循环。while 循环将一直继续，只要它有一个“真值”，True 总是会是。

④ 使用当前文本的值调用 find_brackets() 函数。

⑤ 如果返回值为 None，这将是一个“假值”。

⑥ 如果没有找到括号，则跳出 while 循环。

⑦ 现在我们知道我们已经找到了一些括号，解包它们的开始和结束值。

⑧ 使用带有开始和结束值的字符串切片以及将停止值加 1（包括该索引）来找到整个 `<placeholder>` 值。

⑨ “词性”是里面的部分，所以这将从 “<adjective>” 中提取“形容词”。

⑩ 为词性选择正确的冠词。

⑪ 从输入或从 input() 调用中获取答案。

⑫ 使用字符串切片覆盖文本，直到开始，然后是答案，最后是停止后的剩余文本。

⑬ 注意我们已经看到了一个占位符。

⑭ 当找不到更多占位符时，循环退出。现在我们已经完成了，检查我们是否看到了占位符。

⑮ 如果我们看到了占位符，则打印带有替换的新文本值。

⑯ 如果我们从未看到占位符，则向 STDERR 打印错误消息并退出，非零值表示错误。

## 17.4 进一步学习

+   扩展你的代码以找到从互联网下载的网页中所有 `<...>` 和 `</...>` 包围的 HTML 标签。

+   编写一个程序，该程序将查找括号 `()`、方括号 `[]` 和花括号 `{}` 的不平衡的开放/关闭对。创建具有平衡和不平衡文本的输入文件，并编写测试以验证程序能够识别两者。

## 摘要

+   正则表达式几乎像是函数，我们 *描述* 我们想要找到的模式。正则表达式引擎将执行尝试找到模式的工作，处理不匹配并重新开始以在文本中找到模式。

+   带有 `*` 或 `+` 的正则表达式模式是“贪婪”的，这意味着它们尽可能多地匹配字符。在它们后面添加一个 `?` 使它们变为“非贪婪”的，这样它们就尽可能少地匹配字符。

+   `re.findall()` 函数将返回一个包含所有匹配字符串或给定模式的捕获组的 `list`。

+   `re.sub()` 函数将用新文本替换某些文本中的模式。

+   您可以使用 `sys.exit()` 函数在任何时候停止您的程序。如果没有提供任何参数，默认退出值将是 `0`，表示没有错误。如果您想表示发生了错误，可以使用任何非零值，例如 `1`。或者使用字符串值，它将被打印到 `STDERR`，并且将自动使用非零退出值。
