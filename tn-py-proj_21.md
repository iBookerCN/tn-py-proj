# 20 密码强度：生成安全且易记的密码

创建既难以猜测又容易记住的密码并不容易。一个 XKCD 漫画描述了一个算法，通过建议密码由“四个随机常用词汇”组成，提供了安全性和记忆力的双重保障 ([`xkcd.com/936/`](https://xkcd.com/936/))。例如，漫画建议由“correct”、“horse”、“battery”和“staple”这些单词组成的密码将提供“~44 位的熵”，这意味着在每秒 1000 次猜测的情况下，需要大约 550 年才能被计算机猜出。

我们将编写一个名为 password.py 的程序，通过随机组合一些输入文件中的词汇来创建密码。许多计算机都有一个列出数千个英语单词的文件，每个单词单独一行。在我的大多数系统中，我可以在/usr/share/dict/words 中找到这个文件，它包含超过 235,000 个单词！由于文件可能因系统而异，我已经在仓库中添加了一个版本，这样我们就可以使用相同的文件。这个文件有点大，所以我将其压缩到 inputs/words.txt.zip。在使用之前，你应该解压缩它：

```
$ unzip inputs/words.txt.zip
```

现在我们都应该有相同的输入文件/words.txt，这样你才能重现这个过程：

```
$ ./password.py ../inputs/words.txt --seed 14
CrotalLeavesMeeredLogy
NatalBurrelTizzyOddman
UnbornSignerShodDehort
```

嗯，也许这些并不是最容易记住的！也许我们更应该对词汇的来源更加谨慎？我们正在从超过 200,000 个词汇的库中抽取，但平均说话者通常使用 20,000 到 40,000 个词汇。

![图片](img/20-unnumb-1.png)

（图片使用 xkcd.com 的许可）

我们可以通过从实际的英文文本中抽取，例如美国宪法，来生成更多易记的密码。请注意，为了以这种方式使用输入文本，我们需要移除任何标点符号，就像我们在之前的练习中所做的那样：

```
$ ./password.py --seed 8 ../inputs/const.txt
DulyHasHeadsCases
DebtSevenAnswerBest
ChosenEmitTitleMost
```

生成易记词汇的另一种策略可能是限制词汇池到更有趣的词性，例如从小说或诗歌等文本中提取的名词、动词和形容词。我包括了一个我编写的程序 harvest.py，它使用 Python 中的自然语言处理库 spaCy ([`spacy.io`](https://spacy.io))，可以将这些词性提取到文件中，我们可以将这些文件作为程序的输入。如果你想在自己的输入文件上使用这个程序，你需要确保首先安装这个模块：

```
$ python3 -m pip install spacy
```

我在几个文本上运行了 harvest.py 程序，并将输出放置在源仓库的 20_password 目录下的目录中。例如，这里是从美国宪法中找到的名词的输出：

```
$ ./password.py --seed 5 const/nouns.txt
TaxFourthYearList
TrialYearThingPerson
AidOrdainFifthThing
```

这里我们展示了仅使用纳撒尼尔·霍桑的《红字》中找到的动词生成的密码：

```
$ ./password.py --seed 1 scarlet/verbs.txt
CrySpeakBringHold
CouldSeeReplyRun
WearMeanGazeCast
```

这里还有一些是从威廉·莎士比亚的十四行诗中提取的形容词生成的密码：

```
$ ./password.py --seed 2 sonnets/adjs.txt
BoldCostlyColdPale
FineMaskedKeenGreen
BarrenWiltFemaleSeldom
```

如果这不足以生成一个足够强大的密码，我们还将提供一个`--l33t`标志，通过进一步混淆文本来提供：

1.  将生成的密码通过第十二章的 ransom.py 算法进行传递

1.  用给定的表格替换各种字符，就像我们在第四章的 jump_the_five.py 中做的那样

1.  在末尾添加一个随机选择的标点符号字符

这是使用此编码的莎士比亚密码的样子：

```
$ ./password.py --seed 2 sonnets/adjs.txt --l33t
B0LDco5TLYColdp@l3,
f1n3M45K3dK3eNGR33N[
B4rReNW1LTFeM4l3seldoM/
```

在这个练习中，你将

+   将一个或多个输入文件作为位置参数

+   使用正则表达式删除非单词字符

+   通过某些最小长度要求过滤单词

+   使用集合创建唯一的列表

+   通过组合一定数量的随机选择的单词生成给定数量的密码

+   可选地使用我们之前编写的算法组合对文本进行编码

## 20.1 编写 password.py

我们应该将程序编写在 20_password 目录中，并将其命名为 password.py。它将通过从来自一个或多个输入文件的唯一单词集中随机选择一些 `--num_words` 数量的单词（默认，`4`）来创建一些 `--num` 数量的密码（默认，`3`）。由于它将使用 `random` 模块，程序还将接受一个随机的 `--seed` 参数，它应该是一个整数值，默认为 `None`。输入文件中的单词需要满足 `--min_word_len` 最小长度（默认，`3`）到 `--max_word_len` 最大长度（默认，`6`）的要求，在移除非字符后。

像往常一样，我们的首要任务是整理程序的输入。在程序能够通过 `-h` 或 `--help` 标志产生此用法并通过前八个测试之前，不要继续前进：

```
$ ./password.py -h
usage: password.py [-h] [-n num_passwords] [-w num_words] [-m minimum]
                   [-x maximum] [-s seed] [-l]
                   FILE [FILE ...]

Password maker

positional arguments:
  FILE                  Input file(s)

optional arguments:
  -h, --help            show this help message and exit
  -n num_passwords, --num num_passwords
                        Number of passwords to generate (default: 3)
  -w num_words, --num_words num_words
                        Number of words to use for password (default: 4)
  -m minimum, --min_word_len minimum
                        Minimum word length (default: 3)
  -x maximum, --max_word_len maximum
                        Maximum word length (default: 6)
  -s seed, --seed seed  Random seed (default: None)
  -l, --l33t            Obfuscate letters (default: False)
```

输入文件中的单词将被首字母大写（第一个字母大写，其余小写），我们可以使用 `str.title()` 方法来实现这一点。这使得在输出中更容易看到和记住单个单词。请注意，我们可以调整每个密码中包含的单词数量以及生成的密码数量：

```
$ ./password.py --num 2 --num_words 3 --seed 9 sonnets/*
QueenThenceMasked
GullDeemdEven
```

`--min_word_len` 参数有助于过滤掉像“a”，“I”，“an”，“of”等较短、不太有趣的单词，而 `--max_word_len` 参数防止密码变得过长。如果你增加这些值，密码会有很大的变化：

```
$ ./password.py -n 2 -w 3 -s 9 -m 10 -x 20 sonnets/*
PerspectiveSuccessionIntelligence
DistillationConscienceCountenance
```

`--l33t` 标志是对“leet”-speak 的一种致敬，其中 `31337` `H4X0R` 代表“ELITE HACKER”。1 当这个标志存在时，我们将以两种方式对每个密码进行编码。首先，我们将通过我们在第十二章中编写的 `ransom()` 算法传递单词：

```
$ ./ransom.py MessengerRevolutionImportune
MesSENGeRReVolUtIonImpoRtune
```

然后，我们将使用以下替换表以与第四章中相同的方式替换字符：

```
a => @
A => 4
O => 0
t => +
E => 3
I => 1
S => 5
```

最后，我们将使用 `random.choice()` 从 `string.punctuation` 中选择一个字符添加到末尾：

```
$ ./password.py --num 2 --num_words 3 --seed 9 --min_word_len 10 --max_word_len 20 sonnets/* --l33t
p3RsPeC+1Vesucces5i0niN+3lL1Genc3$
D1s+iLl@+ioNconsc1eNc3coun+eN@Nce^
```

图 20.1 显示了总结输入的字符串图。

### 20.1.1 创建唯一的单词列表

让我们从让我们的程序打印每个输入文件的名称开始：

```
def main():
    args = get_args()
    random.seed(args.seed)      ①

    for fh in args.file:        ②
        print(fh.name)          ③
```

① 总是立即设置 random.seed()，因为它将全局影响 `random` 模块的所有操作。

② 遍历文件参数。

③ 打印文件名。

![](img/20-1.png)

图 20.1 我们程序有许多可能的选项，但只需要一个或多个输入文件。输出将是不可破解的密码。

让我们用`words.txt`文件来测试它：

```
$ ./password.py ../inputs/words.txt
../inputs/words.txt
```

现在让我们用一些其他输入来试一试：

```
$ ./password.py scarlet/*
scarlet/adjs.txt
scarlet/nouns.txt
scarlet/verbs.txt
```

我们的首要目标是创建一个唯一的单词列表，我们可以用它来进行抽样。到目前为止，我们使用列表来保持有序集合，如字符串和数字。列表中的元素不必是唯一的。我们也使用字典来创建键/值对，字典的键是唯一的。由于我们不在乎值，我们可以将字典的每个键设置为某个任意值，比如`1`：

```
def main():
    args = get_args()
    random.seed(args.seed)
    words = {}                                      ①

    for fh in args.file:                            ②
        for line in fh:                             ③
            for word in line.lower().split():       ④
                words[word] = 1                     ⑤

    print(words)
```

① 创建一个空的字典来存储唯一的单词。

② 遍历文件。

③ 遍历文件的行。

④ 将行转换为小写并在空格处拆分为单词。

⑤ 将关键字[word]的键设置为 1 以表示我们看到了它。我们只使用字典来获取唯一的键。我们不在乎值，所以你可以使用任何你喜欢的值。

如果你在这份《美国宪法》上运行它，你应该看到一个相当长的单词列表（此处省略了一些输出）：

```
$ ./password.py ../inputs/const.txt
{'we': 1, 'the': 1, 'people': 1, 'of': 1, 'united': 1, 'states,': 1, ...}
```

我可以注意到一个问题，即单词`'states,'`附有一个逗号。如果我们尝试在 REPL 中使用宪法的第一部分文本，我们可以看到这个问题：

```
>>> 'We the People of the United States,'.lower().split()
['we', 'the', 'people', 'of', 'the', 'united', 'states,']
```

我们如何去除标点符号？

### 20.1.2 清理文本

我们已经多次看到，在空格上拆分会留下标点符号，但在非单词字符上拆分可能会将缩写词如“Don’t”拆分成两部分。我们希望有一个函数可以对单词进行`clean()`。

首先，让我们想象一下对这个的测试。注意，在这个练习中，我会把所有的单元测试都放在一个名为`unit.py`的文件中，我可以使用`pytest` `-xv` `unit.py`来运行它。

这里是我们`clean()`函数的测试：

```
def test_clean():
    assert clean('') == ''                    ①
    assert clean("states,") == 'states'       ②
    assert clean("Don't") == 'Dont'           ③
```

① 总是测试你的函数在无输入的情况下，以确保它做了合理的事情。

② 函数应该移除字符串末尾的标点符号。

③ 函数不应该将缩写词拆分成两部分。

我想将此应用于将每一行拆分为单词后返回的所有元素，`map()`是一个很好的方法来做这件事。我们经常在编写`map()`时使用`lambda`，如图 20.2 所示。

![](img/20-2.png)

图 20.2 使用`lambda`编写`map()`以接受从字符串拆分得到的每个单词

我们实际上不需要为`map()`编写`lambda`，因为`clean()`函数期望一个单一参数，如图 20.3 所示。

![](img/20-3.png)

图 20.3 不使用`lambda`编写`map()`，因为函数期望一个单一值

看看它是如何与代码集成的：

```
def main():
    args = get_args()
    random.seed(args.seed)
    words = {}

    for fh in args.file:
        for line in fh:
            for word in map(clean, line.lower().split()):      ①
                words[word] = 1

    print(words)
```

① 使用`map()`将`clean()`函数应用于在空格上拆分行的结果。不需要`lambda`，因为`clean()`期望一个单一参数。

如果我们再次在《美国宪法》上运行它，我们可以看到`'states'`已经被固定：

```
$ ./password.py ../inputs/const.txt
{'we': 1, 'the': 1, 'people': 1, 'of': 1, 'united': 1, 'states': 1, ...}
```

我将把这个任务留给你来编写一个 `clean()` 函数，以满足那个测试。你可能可以使用列表推导式、`filter()` 或可能是一个正则表达式。选择权在你，只要它通过测试即可。

### 20.1.3 使用集合

对于我们的目的，有一个比 `dict` 更好的数据结构。它被称为 `set`，你可以把它想象成一个唯一的 `list` 或 `dict` 的键。以下是我们可以如何更改我们的代码以使用 `set` 来跟踪 *唯一* 单词的示例：

```
def main():
    args = get_args()
    random.seed(args.seed)
    words = set()                                          ①

    for fh in args.file:
        for line in fh:
            for word in map(clean, line.lower().split()):
                words.add(word)                            ②

    print(words)
```

① 使用 `set()` 函数创建一个空集合。

② 使用 `set.add()` 向集合中添加一个值。

如果你现在运行这段代码，你会看到略微不同的输出，Python 会用花括号 (`{}`) 显示一个数据结构，这会让你想到 `dict`，但你也会注意到内容看起来更像一个 `list`（如图 20.4 所示）：

```
$ ./password.py ../inputs/const.txt
{'', 'impartial', 'imposed', 'jared', 'levying', ...}
```

![图 20.4](img/20-4.png)

图 20.4 集合看起来像是字典和列表的交叉。

我们在这里使用集合，因为它们可以很容易地让我们保持一个唯一的单词列表，但集合的功能远不止于此。例如，你可以通过使用 `set.intersection()` 来找到两个列表之间的共享值：

```
>>> nums1 = set(range(1, 10))
>>> nums2 = set(range(5, 15))
>>> nums1.intersection(nums2)
{5, 6, 7, 8, 9}
```

你可以在 REPL 或在线文档中阅读 `help(set)` 来了解你可以用集合做所有惊人的事情。

### 20.1.4 过滤单词

如果我们再次查看我们的输出，我们会看到空字符串是第一个元素：

```
$ ./password.py ../inputs/const.txt
{'', 'impartial', 'imposed', 'jared', 'levying', ...}
```

我们需要一种方法来过滤掉不想要的值，比如太短的字符串。在第十四章中，我们研究了 `filter()` 函数，它是一个高阶函数，它接受两个参数：

+   一个接受一个元素并返回 `True`（如果元素应该被保留）或 `False`（如果元素应该被排除）的函数

+   一些“可迭代”对象（如 `list` 或 `map()`），它产生一系列要过滤的元素

在我们的情况下，我们只想接受长度大于或等于 `--min_word_len` 参数且小于或等于 `--max_word_len` 参数的单词。在 REPL 中，我们可以使用 `lambda` 创建一个匿名函数，该函数接受一个 `word` 并进行这些比较。比较的结果是 `True` 或 `False`。只有长度在 3 到 6 之间的单词是被允许的，因此这起到了移除短且无趣单词的作用。记住，`filter()` 是惰性的，所以我必须使用 REPL 中的 `list` 函数来强制转换它以查看输出：

```
>>> shorter = ['', 'a', 'an', 'the', 'this']
>>> min_word_len = 3
>>> max_word_len = 6
>>> list(filter(lambda word: min_word_len <= len(word) <= max_word_len, shorter))
['the', 'this']
```

这个 `filter()` 也会移除会使我们的密码变得繁琐的较长的单词：

```
>>> longer = ['that', 'other', 'egalitarian', 'disequilibrium']
>>> list(filter(lambda word: min_word_len <= len(word) <= max_word_len, longer))
['that', 'other']
```

我们可以结合 `filter()` 的一种方法是通过创建一个 `word_len()` 函数来封装前面的 `lambda`。请注意，我将其定义在 `main()` 内部，是为了创建一个 *闭包*，因为我想要引用 `args.min_word_len` 和 `args.max_word_len` 的值：

```
def main():
    args = get_args()
    random.seed(args.seed)
    words = set()

    def word_len(word):                                                     ①
        return args.min_word_len <= len(word) <= args.max_word_len

    for fh in args.file:
        for line in fh:
            for word in filter(word_len, map(clean, line.lower().split())): ②
                words.add(word)

    print(words)
```

① 如果给定单词的长度在允许的范围内，这个函数将返回 `True`。

② 我们可以将 `word_len`（不带括号）用作 `filter()` 的函数参数。

我们可以再次尝试我们的程序，看看它会产生什么：

|

```
$ ./password.py ../inputs/const.txt
{'measures', 'richard', 'deprived', 'equal', ...}
```

在多个输入上尝试，例如来自《红字》的所有名词、形容词和动词：

```
$ ./password.py scarlet/*
{'walk', 'lose', 'could', 'law', ...}
```

| ![图片](img/20-unnumb-2.png) |
| --- |

### 20.1.5 将单词大写

我们使用了`line.lower()`函数将所有输入转换为小写，但生成的密码需要每个单词都使用“标题大小写”，即第一个字母大写，其余单词小写。你能想出如何更改程序以生成这种输出吗？

```
$ ./password.py scarlet/*
{'Dark', 'Sinful', 'Life', 'Native', ...}
```

现在我们有了一种方法来处理任意数量的文件，以生成一个独特的标题化单词列表，其中已移除非单词字符，并已过滤掉太短或太长的单词。这只是在几行代码中打包了相当多的功能！

### 20.1.6 采样并创建密码

我们将使用`random.sample()`函数从我们的`set`中随机选择`--num`数量的单词来创建一个不可破解但易于记忆的密码。我们之前已经讨论过使用随机种子的重要性，以确保我们的“随机”选择是可重复的。同样重要的是，从其中采样的项目总是以相同的方式排序，以便做出相同的选择。如果我们对`set`使用`sorted()`函数，我们会得到一个排序后的`list`，这对于与`random.sample()`一起使用是完美的。

我们可以将此行添加到之前的代码中：

```
words = sorted(words)
print(random.sample(words, args.num_words))
```

现在我用`The Scarlet Letter`作为输入运行程序，我会得到一个可能有趣的密码的单词列表：

```
$ ./password.py scarlet/*
['Lose', 'Figure', 'Heart', 'Bad']
```

`random.sample()`的结果是一个`list`，您可以通过空字符串将其连接起来以创建一个新的密码：

```
>>> ''.join(random.sample(words, num_words))
'TokenBeholdMarketBegin'
```

您需要创建用户指示的密码数量，类似于我们在第九章中创建的一些侮辱性词汇。您将如何做到这一点？

### 20.1.7 l33t-ify

我们程序的最后一部分是创建一个`l33t()`函数，该函数将混淆密码。第一步是将密码转换为与我们在`ransom.py`中编写的相同算法。我将为这个创建一个`ransom()`函数，这里是`unit.py`中的测试：

```
def test_ransom():
    state = random.getstate()                ①
    random.seed(1)                           ②
    assert ransom('Money') == 'moNeY'
    assert ransom('Dollars') == 'DOLlaRs'
    random.setstate(state)                   ③
```

① 保存当前的全球状态。

② 将`random.seed()`设置为测试中已知的值。

③ 恢复状态。

我将把这个任务留给你来创建满足这个测试的函数。

注意：您可以通过运行`pytest -xv unit.py`来执行单元测试。程序将导入您的`password.py`文件中的各种函数进行测试。打开`unit.py`并检查它，以了解这是如何发生的。

接下来，我将根据以下表格替换一些字符。我建议您重新阅读第四章，看看您是如何做到这一点的：

```
a => @
A => 4
O => 0
t => +
E => 3
I => 1
S => 5
```

我编写了一个`l33t()`函数，该函数结合了`ransom()`函数和前面的替换操作，然后通过追加`random.choice(string.punctuation)`来添加一个标点符号。

这里是您可以使用来编写您函数的`test_l33t()`函数。它几乎与之前的测试完全相同，所以我将省略注释：

```
def test_l33t():
    state = random.getstate()
    random.seed(1)
    assert l33t('Money') == 'moNeY{'
    assert l33t('Dollars') == 'D0ll4r5`'
    random.setstate(state)
```

### 20.1.8 将所有内容组合在一起

不透露结局，我想说的是，你需要非常小心包含 `random` 模块的运算顺序。在我的第一次实现中，当使用 `--l33t` 标志时，给定相同的种子会打印出不同的密码。以下是普通密码的输出：

```
$ ./password.py -s 1 -w 2 sonnets/*
EagerCarcanet
LilyDial
WantTempest
```

我原本期望得到的是完全相同的密码，只是进行了编码。以下是我程序产生的结果：

```
$ ./password.py -s 1 -w 2 sonnets/* --l33t
3@G3RC@rC@N3+{
m4dnes5iNcoN5+4n+|
MouTh45s15T4nCe^
```

第一个密码看起来没问题，但那另外两个是什么？我修改了我的代码来打印原始密码和 `l33ted` 版本：

```
$ ./password.py -s 1 -w 2 sonnets/* --l33t
3@G3RC@rC@N3+{ (EagerCarcanet)
m4dnes5iNcoN5+4n+| (MadnessInconstant)
MouTh45s15T4nCe^ (MouthAssistance)
```

`random` 模块使用全局状态来使其每个“随机”选择。在我的第一次实现中，我在选择第一个密码后立即使用 `l33t()` 函数修改新密码，从而修改了这个状态。因为 `l33t()` 函数也使用 `random` 函数，所以状态被改变，影响了下一个密码。我的解决方案是首先生成所有密码，然后如果需要，使用 `l33t()` 函数修改它们。

这些是你编写程序所需的所有部分。你有单元测试来帮助验证函数，你还有集成测试来确保你的程序作为一个整体工作。

## 20.2 解决方案

我希望你会使用你的程序来生成你的密码。务必与你的作者分享它们，特别是那些用于银行账户和最喜欢的购物网站的密码！

```
#!/usr/bin/env python3
"""Password maker, https://xkcd.com/936/"""

import argparse
import random
import re
import string

# --------------------------------------------------
def get_args():
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Password maker',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('file',
                        metavar='FILE',
                        type=argparse.FileType('rt'),
                        nargs='+',
                        help='Input file(s)')

    parser.add_argument('-n',
                        '--num',
                        metavar='num_passwords',
                        type=int,
                        default=3,
                        help='Number of passwords to generate')

    parser.add_argument('-w',
                        '--num_words',
                        metavar='num_words',
                        type=int,
                        default=4,
                        help='Number of words to use for password')

    parser.add_argument('-m',
                        '--min_word_len',
                        metavar='minimum',
                        type=int,
                        default=3,
                        help='Minimum word length')

    parser.add_argument('-x',
                        '--max_word_len',
                        metavar='maximum',
                        type=int,
                        default=6,
                        help='Maximum word length')

    parser.add_argument('-s',
                        '--seed',
                        metavar='seed',
                        type=int,
                        help='Random seed')

    parser.add_argument('-l',
                        '--l33t',
                        action='store_true',
                        help='Obfuscate letters')

    return parser.parse_args()

# --------------------------------------------------
def main():
    args = get_args()
    random.seed(args.seed)                                                    ①
    words = set()                                                             ②

    def word_len(word):                                                       ③
        return args.min_word_len <= len(word) <= args.max_word_len

    for fh in args.file:                                                      ④
        for line in fh:                                                       ⑤
            for word in filter(word_len, map(clean, line.lower().split())):   ⑥
                words.add(word.title())                                       ⑦

    words = sorted(words)                                                     ⑧
    passwords = [                                                             ⑨
        ''.join(random.sample(words, args.num_words)) for _ in range(args.num)
    ]

    if args.l33t:                                                            ⑩
        passwords = map(l33t, passwords)                                     ⑪

    print('\n'.join(passwords))                                              ⑫

# --------------------------------------------------
def clean(word):                                                              ⑬
    """Remove non-word characters from word"""

    return re.sub('[^a-zA-Z]', '', word)                                      ⑭

# --------------------------------------------------
def l33t(text):                                                               ⑮
    """l33t"""

    text = ransom(text)                                                       ⑯
    xform = str.maketrans({                                                   ⑰
        'a': '@', 'A': '4', 'O': '0', 't': '+', 'E': '3', 'I': '1', 'S': '5'
    })
    return text.translate(xform) + random.choice(string.punctuation)          ⑱

# --------------------------------------------------
def ransom(text):                                                             ⑲
    """Randomly choose an upper or lowercase letter to return"""

    return ''.join(                                                           ⑳
        map(lambda c: c.upper() if random.choice([0, 1]) else c.lower(), text))

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① 将 `random.seed()` 设置为给定的值或默认的 `None`，这与不设置种子相同。

② 创建一个空集合来存储我们从文本中提取的所有唯一单词。

③ 为 `filter()` 创建一个 `word_len()` 函数，如果单词的长度在允许的范围内则返回 `True`，否则返回 `False`。

④ 遍历每个打开的文件句柄。

⑤ 遍历文件句柄中的每一行文本。

⑥ 遍历由分割小写行并使用 `clean()` 函数移除非单词字符以及过滤出可接受长度的单词生成的每个单词。

⑦ 在将单词添加到集合之前将其转换为标题大小写。

⑧ 使用 `sorted()` 函数将单词排序到一个新的列表中。

⑨ 使用列表推导式和 `range()` 创建正确数量的密码。由于我不需要 `range()` 的实际值，我可以使用 `_` 来忽略它。

⑩ 检查 `args.l33t` 标志是否为 `True`。

⑪ 使用 `map()` 运行所有密码通过 `l33t()` 函数，以产生一个新的密码列表。在这里调用 `l33t()` 函数是安全的。如果我们使用它在列表推导式中，它将改变随机模块的全局状态，从而改变后续的密码。

⑫ 打印在新行上连接的密码。

⑬ 定义一个 `clean()` 函数来清理单词。

⑭ 使用正则表达式将非英文字母字符替换为空字符串。

⑮ 定义一个 `l33t()` 函数来转换单词。

⑯ 使用 `ransom()` 函数随机大写字母。

⑰ 创建一个用于字符替换的转换表/字典。

⑱ 使用 str.translate()函数执行替换，并附加一个随机的标点符号。

⑲ 定义一个函数，用于从第十二章的 ransom()算法。

⑳ 返回一个新字符串，该字符串通过随机将每个单词中的字母大写或小写来创建。

## 20.3 讨论

希望您觉得这个程序具有挑战性和趣味性。`get_args()`中没有什么新内容，但，再次强调，大约一半的代码行都只在这个函数中。我觉得这表明正确定义和验证程序输入是多么重要！

现在，让我们继续讨论辅助函数。

### 20.3.1 清理文本

我选择使用正则表达式来删除任何不在大小写英文字符集合之外的字符：

```
def clean(word):
    """Remove non-word characters from word"""
    return re.sub('[^a-zA-Z]', '', word)            ①
```

① re.sub()函数将用第二个参数给出的值替换在给定文本中找到的与模式（第一个参数）匹配的任何文本。

回想第十八章，我们可以编写字符类`[a-zA-Z]`来定义 ASCII 表中由这两个范围限定的字符。然后我们可以通过在该类内部放置一个感叹号（`^`）来*否定*或补充该类，所以`[^a-zA-Z]`可以读作“任何不匹配 a 到 z 或 A 到 Z 的字符。”

在 REPL 中看到它的实际操作可能更容易理解。在下面的例子中，从文本“A1b*C!d4”中只会留下字母“AbCd”：

```
>>> import re
>>> re.sub('[^a-zA-Z]', '', 'A1b*C!d4')
'AbCd'
```

如果唯一的目标是匹配 ASCII 字母，可以通过查找`string.ascii_letters`中的成员资格来解决它：

```
>>> import string
>>> text = 'A1b*C!d4'
>>> [c for c in text if c in string.ascii_letters]
['A', 'b', 'C', 'd']
```

可以使用带有守卫器的列表推导式来编写`filter()`：

```
>>> list(filter(lambda c: c in string.ascii_letters, text))
['A', 'b', 'C', 'd']
```

这两种非正则表达式版本在我看来似乎需要更多的努力。此外，如果函数需要更改以允许，例如，数字和几个特定的标点符号，正则表达式版本就变得更容易编写和维护。

### 20.3.2 一笔巨款

`ransom()`函数直接从第十二章的 ransom.py 程序中提取，所以关于它没有太多可说的，除了，嘿，看看我们走了多远！原本一个整章的想法现在在一个更长、更复杂的程序中只是一行：

```
def ransom(text):
    """Randomly choose an upper or lowercase letter to return"""
    return ''.join(                                                             ①
        map(lambda c: c.upper() if random.choice([0, 1]) else c.lower(), text)) ②
```

① 使用空字符串将 map()的结果列表连接起来，创建一个新的字符串。

② 使用 map()遍历文本中的每个字符，并根据“抛硬币”的结果选择字符的大写或小写版本，使用 random.choice()在“真值”（1）或“假值”（0）之间进行选择。

### 20.3.3 如何 l33t()

`l33t()`函数基于`ransom()`并添加了来自第四章的直接文本替换。我喜欢那个程序的`str.translate()`版本，所以我在这里再次使用了它：

```
def l33t(text):
    """l33t"""
    text = ransom(text)                                                    ①
    xform = str.maketrans({                                                ②
        'a': '@', 'A': '4', 'O': '0', 't': '+', 'E': '3', 'I': '1', 'S': '5'
    })
    return text.translate(xform) + random.choice(string.punctuation)       ③
```

① 随机大写给定的文本。

② 从给定的字典中创建一个转换表，描述如何将一个字符修改为另一个字符。任何未列在该字典键中的字符将被忽略。

③ 使用 str.translate()方法进行所有字符替换。使用 random.choice()从 string.punctuation 中选择一个额外的字符附加到末尾。

### 20.3.4 处理文件

要使用这些函数，我们需要创建一个包含我们输入文件中所有单词的唯一集合。我写这段代码时既关注性能也关注风格：

```
words = set()
for fh in args.file:                                                        ①
    for line in fh:                                                         ②
        for word in filter(word_len, map(clean, line.lower().split())):     ③
            words.add(word.title())                                         ④
```

① 遍历每个打开的文件句柄。

② 使用 for 循环逐行读取文件句柄，而不是使用像 fh.read()这样的方法，它会一次性读取文件的全部内容。

③ 阅读此代码需要从末尾开始，我在那里按空格分割 line.lower()。str.split()中的每个单词都进入 clean()，然后必须通过 filter()函数。

④ 在将单词添加到集合之前将其转换为标题格式。

图 20.5 显示了该`for`行的示意图。

1.  `line.lower()`将返回`line`的小写版本。

1.  `str.split()`方法将根据空白字符分割文本以返回单词。

1.  每个单词都输入到`clean()`函数中，以删除任何不在英语字母表中的字符。

1.  清洗后的单词通过`word_len()`函数进行过滤。

1.  生成的`word`已经过转换、清洗和过滤。

![](img/20-5.png)

图 20.5 展示了各种函数操作顺序的可视化。

如果你不喜欢`map()`和`filter()`函数，你可以这样重写代码：

```
words = set()
for fh in args.file:                                                   ①
    for line in fh:                                                    ②
        for word in line.lower().split():                              ③
            word = map(clean)                                          ④
            if args.min_word_len <= len(word) <= args.max_word_len:    ⑤
                words.add(word.title()                                  ⑥
```

① 遍历每个打开的文件句柄。

② 遍历文件句柄的每一行。

③ 遍历从按空格分割小写行得到的每个“单词”。

④ 移除不需要的字符。

⑤ 检查单词是否为可接受的长度。

⑥ 将标题格式的单词添加到集合中。

无论你选择如何处理文件，到这一点你应该有一个包含输入文件中所有唯一、标题格式单词的完整`set`。

### 20.3.5 抽样和创建密码

如前所述，为了验证我们正在做出一致的选择，对`words`进行排序对于我们的测试至关重要。如果你只想随机选择而不关心测试，你不需要担心排序——但如果你不测试，那么你就是一个道德上有缺陷的人，所以不要想这个！我选择使用`sorted()`函数，因为没有其他方法可以排序`set`：

```
words = sorted(words)      ①
```

① 没有 set.sort()函数。集合在 Python 内部是有序的。对集合调用 sorted()将创建一个新的、排序后的列表。

我们需要创建一定数量的密码，我认为使用带有`range()`的`for`循环可能最简单。在我的代码中，我使用了`for _ in range(...)`，就像在第九章中一样，因为我每次通过循环不需要知道值。下划线（`_`）是一种表示你正在忽略值的方式。如果你想，可以说`for i in range(...)`，但一些 linters 可能会抱怨，如果看到你的代码声明了变量`i`但从未使用它。这可能是真正的错误，所以最好使用`_`来表明你打算忽略这个值。

这里是导致我之前提到的错误的代码的第一种写法，即使我使用了相同的随机种子，也会选择不同的密码。你能找到错误吗？

```
for _ in range(args.num):                                        ①
    password = ''.join(random.sample(words, args.num_words))     ②
    print(l33t(password) if args.l33t else password)             ③
```

① 遍历要创建的 args.num 个密码。

② 每个密码将基于从单词中随机采样生成，我将选择 args.num_words 中给出的值。random.sample()函数返回一个单词列表，我使用 str.join()在空字符串上连接这些单词以创建一个新的字符串。

③ 如果 args.l33t 标志为 True，我们将打印密码的 l33t 版本；否则，我将按原样打印密码。这是错误！在这里调用 l33t()修改了随机模块使用的全局状态，所以下次我调用 random.sample()时，我会得到不同的样本。

解决方案是将生成密码和可能修改密码的关注点分开：

```
passwords = [                                                              ①
    ''.join(random.sample(words, args.num_words)) for _ in range(args.num)
]

if args.l33t:                                                              ②
    passwords = map(l33t, passwords)

print('\n'.join(passwords))                                                ③
```

① 使用列表推导式遍历 range(args.num)以生成正确数量的密码。

② 如果 args.leet 标志为 True，使用 l33t()函数修改密码。

③ 打印以换行符连接的密码。

## 20.4 进一步学习

+   `l33t()`函数的替换部分会更改每个可用的字符，这可能会使密码难以记住。最好只修改密码的约 10%，就像我们在第十章的“电话”练习中更改输入字符串那样。

+   创建结合你所学其他技能的程序。比如，可能是一个歌词生成器，它会随机选择你最喜欢的乐队歌曲文件中的歌词，然后将文本编码成第十五章所述的形式，接着将所有元音字母都改为一个元音字母，就像第八章中做的那样，最后像第五章中那样大声喊出来？

## 摘要

|

+   `set`是一个唯一的值集合。集合可以与其他集合交互以创建差异、交集、并集等。

+   使用`random`模块改变操作顺序可能会改变程序输出，因为`random`模块的全局状态可能会受到影响。

+   短小、经过测试的函数可以组合成更复杂、经过测试的程序。在这里，我们以简洁、强大的表达方式结合了之前练习中的许多想法。

| ![](img/20-unnumb-3.png)  |
| --- |

* * *

1 请参阅“Leet”维基百科页面([`en.wikipedia.org/wiki/Leet`](https://en.wikipedia.org/wiki/Leet))或 Cryptii 翻译器[`cryptii.com/`](https://cryptii.com/).
