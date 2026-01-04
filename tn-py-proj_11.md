# 10 电话：随机突变字符串

“我们这里的问题是沟通失败。”

--船长

| 现在我们已经玩过了随机性，让我们将这个想法应用到随机突变字符串上。这很有趣，因为字符串在 Python 中实际上是 *不可变的*。我们将不得不想出一个解决方案。为了探索这些想法，我们将编写一个电话游戏的版本，其中一条秘密信息通过一排或一圈人悄悄传递。每次传递信息时，它通常都会以某种不可预测的方式改变。最后收到信息的人会大声说出信息，以便与原始信息进行比较。通常结果是无意义的，可能是滑稽的。 | ![](img/10-unnumb-1.png)  |
| --- | --- |

我们将编写一个名为 telephone.py 的程序来模拟这个游戏。它将打印 “你说：” 和原始文本，然后是修改后的消息版本，后面跟着 “我听到：”。正如第五章所述，输入文本可能来自命令行：

```
$ ./telephone.py 'The quick brown fox jumps over the lazy dog.'
You said: "The quick brown fox jumps over the lazy dog."
I heard : "TheMquick brown fox jumps ovMr t:e lamy dog."
```

或者它可能来自一个文件：

```
$ ./telephone.py ../inputs/fox.txt
You said: "The quick brown fox jumps over the lazy dog."
I heard : "The quick]b'own fox jumps ovek the lay dog."
```

程序应接受 `-m` 或 `--mutations` 选项，该选项应是一个介于 0 和 1 之间的浮点数，默认值为 `0.1`（10%）。这将是要更改的字母数量的百分比。例如，`.5` 表示 50% 的字母应该被更改：

```
$ ./telephone.py ../inputs/fox.txt -m .5
You said: "The quick brown fox jumps over the lazy dog."
I heard : "F#eYquJsY ZrHnna"o. Muz/$ Nver t/Relazy dA!."
```

由于我们使用了 `random` 模块，我们将接受 `-s` 或 `--seed` 选项的 `int` 值，这样我们就可以重现我们的伪随机选择：

```
$ ./telephone.py ../inputs/fox.txt -s 1
You said: "The quick brown fox jumps over the lazy dog."
I heard : "The 'uicq brown *ox jumps over the l-zy dog."
```

图 10.1 显示了程序的字符串图。

![

图 10.1 电话程序将接受文本和可能的突变百分比，以及一个随机种子。输出将是输入文本的随机突变版本。

在这个练习中，你将学习到

+   圆整数

+   使用 `string` 模块

+   修改字符串和列表以引入随机突变

## 10.1 编写 telephone.py

我建议你使用 new.py 程序在 10_telephone 目录下创建一个名为 telephone.py 的新程序。你可以从存储库的顶层这样做：

```
$ ./bin/new.py 10_telephone/telephone.py
```

你也可以将 template/template.py 复制到 10_telephone/telephone.py。修改 `get_args()` 函数，直到你的 `-h` 输出与以下内容匹配。我建议你为突变参数使用 `type=float`：

```
$ ./telephone.py -h
usage: telephone.py [-h] [-s seed] [-m mutations] text

Telephone

positional arguments:
  text                  Input text or file

optional arguments:
  -h, --help            show this help message and exit
  -s seed, --seed seed  Random seed (default: None)
  -m mutations, --mutations mutations
                        Percent mutations (default: 0.1)
```

现在运行测试套件。你应该至少通过前两个测试（当使用 `-h` 或 `--help` 运行 telephone.py 程序时，程序存在并打印用法说明）。

下两个测试检查你的 `--seed` 和 `--mutations` 选项都拒绝非数值输入。如果你分别使用 `int` 和 `float` 类型定义这些参数，这应该会自动发生。也就是说，你的程序应该表现得像这样：

```
$ ./telephone.py -s blargh foo
usage: telephone.py [-h] [-s seed] [-m mutations] text
telephone.py: error: argument -s/--seed: invalid int value: 'blargh'
$ ./telephone.py -m blargh foo
usage: telephone.py [-h] [-s seed] [-m mutations] text
telephone.py: error: argument -m/--mutations: invalid float value: 'blargh'
```

下一个测试检查程序是否拒绝 `--mutations` 参数在 0-1 范围之外（其中两个边界都是包含的）。这不是一个可以轻易描述给 `argparse` 的检查，所以我建议您查看第九章中 `abuse.py` 中我们如何处理参数验证。在那个程序的 `get_args()` 函数中，我们手动检查参数的值，并使用 `parser.error()` 函数抛出错误。注意，`--mutations` 的值为 `0` 是可接受的，在这种情况下，我们将打印出未经修改的输入文本。您的程序应该这样做：

```
$ ./telephone.py -m -1 foobar
usage: telephone.py [-h] [-s seed] [-m mutations] text
telephone.py: error: --mutations "-1.0" must be between 0 and 1
```

这是一个接受从命令行或文件中输入文本的程序，我建议您查看第五章中的解决方案。在 `get_args()` 函数内部，您可以使用 `os.path.isfile()` 来检测文本参数是否为文件。如果是文件，则读取文件内容作为 `text` 值。

一旦您处理完所有程序参数，开始您的 `main()` 函数，设置 `random.seed()` 并回显给定的文本：

```
def main():
    args = get_args()
    random.seed(args.seed)
    print(f'You said: "{args.text}"')
    print(f'I heard : "{args.text}"')
```

您的程序应该处理命令行文本：

```
$ ./telephone.py 'The quick brown fox jumps over the lazy dog.'
You said: "The quick brown fox jumps over the lazy dog."
I heard : "The quick brown fox jumps over the lazy dog."
```

它应该处理输入文件：

```
$ ./telephone.py ../inputs/fox.txt
You said: "The quick brown fox jumps over the lazy dog."
I heard : "The quick brown fox jumps over the lazy dog."
```

到这一点，您的代码应该通过 `test_for_echo()` 测试。接下来的测试开始要求您对输入进行突变，让我们讨论如何进行突变。

### 10.1.1 计算突变数量

需要更改的字母数量可以通过将输入文本的长度乘以 `args.mutations` 值来计算。如果我们想更改 “The quick brown fox...” 字符串中的 20% 的字符，我们会发现它不是一个整数：

```
>>> text = 'The quick brown fox jumps over the lazy dog.'
>>> mutations = .20
>>> len(text) * mutations
8.8
```

我们可以使用 `round()` 函数来给出最近的整数值。阅读 `help(round)` 来了解如何将浮点数四舍五入到特定的小数位数：

```
>>> round(len(text) * mutations)
9
```

注意，您也可以通过使用 `int` 函数将 `float` 转换为 `int`，但这会截断数字的小数部分而不是四舍五入：

```
>>> int(len(text) * mutations)
8
```

您将需要这个值用于后续操作，所以让我们将其保存到一个变量中：

```
>>> num_mutations = round(len(text) * mutations)
>>> assert num_mutations == 9
```

### 10.1.2 突变空间

| 当我们更改一个字符时，我们会将其更改为什么？为此，我们将使用 `string` 模块。我鼓励您通过导入模块并阅读 `help(string)` 来查看文档：

```
>>> import string
>>> help(string)
```

| ![图片](img/10-unnumb-2.png)  |
| --- |

例如，我们可以获取所有小写 ASCII 字母如下。注意，这不是一个方法调用，因为末尾没有括号 `()`：

```
>>> string.ascii_lowercase
'abcdefghijklmnopqrstuvwxyz'
```

这将返回一个 `str`：

```
>>> type(string.ascii_lowercase)
<class 'str'>
```

对于我们的程序，我们可以使用 `string.ascii_letters` 和 `string.punctuation` 来获取所有字母和标点符号的字符串。要将这两个字符串连接起来，我们可以使用 `+` 操作符。我们将从这个字符串中随机选择一个字符来替换另一个字符：

```
>>> alpha = string.ascii_letters + string.punctuation
>>> alpha
'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ!"#$%&\'()*+,-./:;<=>?@[\\]^_`{|}~'
```

注意，即使我们使用相同的随机种子，如果我们的字母顺序不同，你和我得到的结果也会不同。为了确保我们的结果一致，我们需要对 `alpha` 字符进行排序，以确保它们处于一致顺序。

### 10.1.3 选择要突变的字符

至少有两种方法可以选择要更改的字符：一种是一种**确定性方法**，其结果总是保证相同；另一种是**非确定性方法**，我们利用机会来接近目标。让我们首先考察后者。

#### 非确定性选择

选择要更改的字符的一种方法可以模仿第八章中的方法 1。我们可以遍历文本中的每个字符，并选择一个随机数来决定是否保留原始字符或将其更改为随机选择的值。如果我们的随机数小于或等于突变设置，我们应该更改字符：

```
new_text = ''                        ①
for char in args.text:               ②
    new_text += random.choice(alpha) if random.random() <= args.mutations else char                       ③
print(new_text)                      ④
```

① 将新文本初始化为一个空字符串。

② 遍历文本中的每个字符。

③ 使用`random.random()`生成一个介于 0 和 1 之间的均匀分布的浮点数。如果这个值小于或等于`args.mutation`值，我们就从`alpha`中随机选择；否则，我们使用原始字符。

④ 打印出结果的新文本。

在第九章的 abuse.py 中，我们使用了`random.choice()`函数从选择列表中随机选择**一个**值。我们可以在这里使用它来从`alpha`中选择一个字符，如果`random.random()`的值在`args.mutation`值的范围内（我们知道它也是一个`float`）。

这种方法的缺点是，到`for`循环结束时，我们并不能保证恰好进行了正确的数量更改。也就是说，当突变率为 20%时，我们计算出应该更改 44 个字符中的 9 个。我们预计使用此代码将更改大约 20%的字符，因为从 0 到 1 的均匀分布的随机值大约有 20%的时间会小于或等于 0.2。有时我们可能只更改 8 个字符，有时我们可能更改 10 个。由于这种不确定性，这种方法被认为是**非确定性**的。

然而，这是一个非常有用的技术，你应该注意。想象一下，你有一个包含数百万或可能数十亿行文本的输入文件，你想要随机抽取大约 10%的行。前面提到的方法将会相对快速且准确。更大的样本量将帮助你更接近所需的突变数量。

#### 随机采样字符

对于百万行文件的一种确定性方法是首先读取整个输入来计算行数，选择要取的行，然后再次遍历文件以获取这些行。这种方法将比上面描述的方法花费更长的时间。根据输入文件的大小、程序的编写方式和计算机的内存量，程序甚至可能崩溃你的计算机！

| 我们输入的相当小，所以我们将会使用这个算法，因为它具有精确和可测试的优点。然而，我们不会专注于文本行，而是会考虑字符索引。你见过`str .replace()`方法（在第八章中），它允许我们将一个字符串的所有实例更改为另一个字符串：

```
>>> 'foo'.replace('o', 'a')
'faa'
```

| ![](img/10-unnumb-3.png)  |
| --- |

我们不能使用`str.replace()`，因为它会改变某些字符的所有出现，而我们只想改变单个字符。相反，我们可以使用`random .sample()`函数来选择文本中字符的一些索引。`random.sample()`的第一个参数需要是类似`list`的东西。我们可以给它一个`range()`，其数值范围是`text`的长度。

假设我们的`text`有 44 个字符长：

```
>>> text
'The quick brown fox jumps over the lazy dog.'
>>> len(text)
44
```

我们可以使用`range()`函数来创建一个包含最多 44 个数字的`list`：

```
>>> range(len(text))
range(0, 44)
```

注意，`range()`是一个惰性函数。它实际上不会产生 44 个值，直到我们强制它这样做，我们可以在 REPL 中使用`list()`函数来做到这一点：

```
>>> list(range(len(text)))
```

我们之前计算出，改变`text`的 20%的`num_mutations`值是 9。这里是一组可能被更改的索引选择：

```
>>> indexes = random.sample(range(len(text)), num_mutations)
>>> indexes
[13, 6, 31, 1, 24, 27, 0, 28, 17]
```

我建议你使用一个`for`循环来遍历这些索引值：

```
>>> for i in indexes:
...     print(f'{i:2} {text[i]}')
...
13 w
 6 i
31 t
 1 h
24 s
27 v
 0 T
28 e
17 o
```

你应该将每个索引位置的字符替换为从`alpha`中随机选择的字符：

```
>>> for i in indexes:
...     print(f'{i:2} {text[i]} changes to {random.choice(alpha)}')
...
13 w changes to b
 6 i changes to W
31 t changes to B
 1 h changes to #
24 s changes to d
27 v changes to :
 0 T changes to C
28 e changes to %
17 o changes to ,
```

我将引入一个额外的转折——我们不希望替换值与被替换的字符相同。你能想出如何得到一个不包含该位置字符的`alpha`子集吗？

### 10.1.4 修改字符串

Python 的`str`变量是*不可变的*，这意味着我们无法直接修改它们。例如，如果我们想将位置`13`的字符`'w'`更改为`'b'`，直接修改`text[13]`将会很方便，但这样会抛出异常：

```
>>> text[13] = 'b'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'str' object does not support item assignment
```

要修改`str`值`text`的唯一方法是用一个新的`str`覆盖它。我们需要创建一个新的`str`，如下所示，如图 10.2 所示：

+   `text`给定索引之前的部分

+   从`alpha`中随机选择的值

+   `text`给定索引之后的部分

![](img/10-2.png)

图 10.2 通过选择字符串的一部分，一个新字符以及索引之后的部分来创建一个新的字符串。

对于 1 和 3，你可以使用字符串*切片*。例如，如果索引`i`是 13，那么它之前的切片是

```
>>> text[:13]
'The quick bro'
```

它之后的部分是

```
>>> text[14:]
'n fox jumps over the lazy dog.'
```

使用前面列出的三个部分，你的`for`循环应该是

```
for i in index:
    text = 1 + 2 + 3
```

你能理解这个吗？

### 10.1.5 写作时间

好了，课程结束了。你现在要去写这个了。使用测试。一次解决一个。你可以做到的。

## 10.2 解决方案

你的解决方案与我的解决方案有多大的不同？让我们看看一种编写满足测试的程序的方法：

```
#!/usr/bin/env python3
"""Telephone"""

import argparse
import os
import random
import string                                                              ①

# --------------------------------------------------
def get_args():
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Telephone',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('text', metavar='text', help='Input text or file') ②

    parser.add_argument('-s',                                              ③
                        '--seed',
                        help='Random seed',
                        metavar='seed',
                        type=int,
                        default=None)

    parser.add_argument('-m',                                                ④
                        '--mutations',
                        help='Percent mutations',
                        metavar='mutations',
                        type=float,
                        default=0.1)

    args = parser.parse_args()                                               ⑤

    if not 0 <= args.mutations <= 1:                                         ⑥
        parser.error(f'--mutations "{args.mutations}" must be between 0 and 1')

    if os.path.isfile(args.text):                                            ⑦
        args.text = open(args.text).read().rstrip()

    return args                                                              ⑧

# --------------------------------------------------
def main():
    """Make a jazz noise here"""

    args = get_args()
    text = args.text
    random.seed(args.seed)                                                   ⑨
    alpha = ''.join(sorted(string.ascii_letters + string.punctuation))       ⑩
    len_text = len(text)                                                     ⑪
    num_mutations = round(args.mutations * len_text)                         ⑫
    new_text = text                                                          ⑬

    for i in random.sample(range(len_text), num_mutations):                  ⑭
        new_char = random.choice(alpha.replace(new_text[i], ''))             ⑮
        new_text = new_text[:i] + new_char + new_text[i + 1:]                ⑯

    print(f'You said: "{text}"\nI heard : "{new_text}"')                     ⑰

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① 导入我们需要用来选择随机字符的字符串模块。

② 为文本定义一个位置参数。这可以是文本字符串或需要读取的文件。

③ `--seed` 参数是一个默认值为 `None` 的整数值。

④ `--mutations` 参数是一个默认值为 0.1 的浮点数值。

⑤ 处理命令行中的参数。如果 `argparse` 检测到问题，例如种子或突变值的非数值，程序将在这里终止，用户将看到错误信息。如果此调用成功，则 `argparse` 已验证参数并转换了值。

⑥ 如果 `args.mutations` 不在可接受的 0-1 范围内，使用 `parser.error()` 停止程序并打印给定信息。注意使用反馈来将错误的 `args.mutation` 值回显给用户。

⑦ 如果 `args.text` 命名了一个现有文件，则读取该文件的内容并覆盖 `args.text` 的原始值。

⑧ 将处理后的参数返回给调用者。

⑨ 将 `random.seed()` 设置为用户提供的值。记住，`args.seed` 的默认值是 `None`，这与未设置种子相同。

⑩ 将 alpha 设置为我们将用于替换的字符。`sorted()` 函数将返回一个新列表，其中包含字符的正确顺序，然后我们可以使用 `str.join()` 函数将其转换回字符串值。

⑪ 由于我们多次使用 `len(text)`，我们将其放入一个变量中。

⑫ 通过将突变率乘以文本的长度来计算 `num_mutations`。

⑬ 复制文本。

⑭ 使用 `random.sample()` 获取要更改的 `num_mutations` 索引。此函数返回一个列表，我们可以使用 `for` 循环进行迭代。

⑮ 使用 `random.choice()` 从由将 alpha 变量中的当前字符（text[i]）替换为空创建的字符串中选择一个新字符。这确保了新字符不能与我们要替换的字符相同。

⑯ 通过连接当前索引之前的切片、新字符以及当前索引之后的切片来覆盖文本。

⑰ 打印文本。

## 10.3 讨论

`get_args()` 函数中没有你之前没有见过的内容。`--seed` 参数是一个 `int` 类型，我们将将其传递给 `random.seed()` 函数以控制测试中的随机性。默认的种子值是 `None`，这样我们就可以调用 `random.seed(args.seed)`，其中 `None` 与未设置相同。`--mutations` 参数是一个具有合理默认值的 `float` 类型，如果值不在适当的范围内，我们使用 `parser.error()` 创建错误信息。与其他程序一样，我们测试 `text` 参数是否是一个文件，如果是，则读取其内容。

### 10.3.1 修改字符串

你之前看到我们不能只是改变 `text` 字符串：

```
>>> text = 'The quick brown fox jumps over the lazy dog.'
>>> text[13] = 'b'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'str' object does not support item assignment
```

我们必须使用文本的 `i` 前后部分创建一个新的字符串，我们可以通过使用字符串切片 `text[start:stop]` 来获取它。如果你省略 `start`，Python 从 `0`（字符串的开始）开始，如果你省略 `stop`，它将延伸到末尾，所以 `text[:]` 是整个字符串的副本。

如果 `i` 是 `13`，则 `i` 前的位是

```
>>> i = 13
>>> text[:i]
'The quick bro'
```

`i` `+` `1` 后的位是

```
>>> text[i+1:]
'n fox jumps over the lazy dog.'
```

现在来看看中间应该放什么。我注意到我们应该使用 `random.choice()` 从 `alpha` 中选择一个字符，`alpha` 是所有 ASCII 字母和标点符号的组合，但不包括当前字符。我使用 `str.replace()` 方法来去除当前的字母：

```
>>> alpha = ''.join(sorted(string.ascii_letters + string.punctuation))
>>> alpha.replace(text[i], '')
'!"#$%&\'()*+,-./:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\\]^_`abcdefghijklmnopqrstuvxyz{|}~'
```

然后，我使用它来获取一个新字母，它不会包括它所替换的内容：

```
>>> new_char = random.choice(alpha.replace(text[i], ''))
>>> new_char
'Q'
```

有许多方法可以将字符串连接成新的字符串。`+` 操作符可能是最简单的：

```
>>> text = text[:i] + new_char + text[i+1:]
>>> text
'The quick broQn fox jumps over the lazy dog.'
```

我为 `random.sample()` 中的每个索引执行此操作，每次都覆盖 `text`。在 `for` 循环完成后，我已经突变了输入字符串的所有位置，并且可以 `print()` 它。

### 10.3.2 使用列表而不是字符串

字符串是不可变的，但列表不是。你已经看到像 `text[13]` `=` `'b'` 这样的操作会创建一个异常，但我们可以将 `text` 改成一个列表，并使用相同的语法直接修改它：

```
>>> text = list(text)
>>> text[13] = 'b'
```

然后，我们可以通过在空字符串上连接它来将那个 `list` 转换回一个 `str`：

```
>>> ''.join(text)
'The quick brobn fox jumps over the lazy dog.'
```

这里是使用此方法的 `main()` 版本：

```
def main():
    args = get_args()
    text = args.text
    random.seed(args.seed)
    alpha = ''.join(sorted(string.ascii_letters + string.punctuation))
    len_text = len(text)
    num_mutations = round(args.mutations * len_text)
    new_text = list(text)                                                   ①

    for i in random.sample(range(len_text), num_mutations):
        new_text[i] = random.choice(alpha.replace(new_text[i], ''))         ②

    print('You said: "{}"\nI heard : "{}"'.format(text, ''.join(new_text))) ③
```

① 将 new_text 初始化为原始文本值的列表。

② 现在我们可以直接修改 new_text 中的值。

③ 在空字符串上连接 new_list 以创建一个新的 `str`。

没有一种方法比另一种方法有特别的优势，但我会个人选择第二种方法，因为我不喜欢与字符串切片打交道。对我来说，就地修改 `list` 比反复切割和拼接 `str` 要有意义得多。

DNA 中的突变

值得注意的是，这个程序（某种程度上）模仿了 DNA 随时间变化的方式。复制 DNA 的机制会出错，突变会随机发生。通常，这种变化对生物体没有有害的影响。

我们的示例仅更改字符为其他字符——生物学家称之为“点突变”、“单核苷酸变异”（SNV）或“单核苷酸多态性”（SNP）。我们可以编写一个版本，它还会随机删除或插入新字符，这些称为“in-dels”（插入-删除）。突变（不会导致生物体死亡）以相当标准的速率发生，因此，通过计算任何两个生物体保守区域之间的突变数量，可以估计它们从共同祖先分离的时间。

## 10.4 进一步探索

+   将突变应用于随机选择的单词而不是整个字符串。

+   除了突变之外，还要执行插入和删除操作；也许可以为每种操作的百分比创建参数，并选择在指定的频率下添加或删除字符。

+   添加 `-o` 或 `--output` 选项，指定要写入输出的文件名。默认情况下，应打印到 `STDOUT`。

+   添加一个标志以限制替换仅限于字符值（不包括标点）。

+   为 test.py 中的每个新功能添加测试，并确保程序正常工作。

## 摘要

|

+   字符串不能直接修改，但包含字符串的变量可以被新值反复覆盖。

+   列表可以直接修改，因此有时使用 `list` 将字符串转换为列表，修改该列表，然后使用 `str.join()` 将其转换回字符串可能会有所帮助。

+   `string` 模块提供了各种字符串的便捷定义。

| ![图片](img/10-unnumb-4.png)  |
| --- |
