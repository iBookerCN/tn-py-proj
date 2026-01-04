# 3 去野餐：使用列表

写代码让我饿了！让我们写一个程序来列出一些我们想吃的美食。

到目前为止，我们处理的是单个变量，比如一个名字来打招呼，或者一个航海主题的对象来指出。在这个程序中，我们想要跟踪一个或多个我们将存储在 `list` 中的食物，`list` 是一个可以存储任意数量项目的变量。我们在现实生活中经常使用列表。也许它是你最喜欢的五首歌曲，你的生日愿望清单，或者是一个最佳类型桶的清单。

在本章中，我们将去野餐，并想打印一个要携带的项目列表。你将学习到

+   编写一个接受多个位置参数的程序

+   使用 `if`、`elif` 和 `else` 来处理三个或更多选项的条件分支

+   在列表中查找和修改项目

+   对列表进行排序和反转

+   将列表格式化为新的字符串

| 列表中的项目将通过位置参数传递。当只有一个项目时，你会打印它：

```
$ ./picnic.py salad
You are bringing salad.
```

| ![](img/3-unnumb-1.png) |
| --- |

| 什么？谁会在野餐时带沙拉？当有两个项目时，你会在它们之间打印“和”：

```
$ ./picnic.py salad chips
You are bringing salad and chips.
```

| ![](img/3-unnumb-2.png) |
| --- |

| 嗯，薯片。这是一个改进。当有三个或更多项目时，你会用逗号分隔它们：

```
$ ./picnic.py salad chips cupcakes
You are bringing salad, chips, and cupcakes.
```

还有另一个转折。程序还需要接受一个 `--sorted` 参数，这将要求你在打印之前对项目进行排序。我们稍后会处理这个问题。 | ![](img/3-unnumb-3.png) |

因此，你的 Python 程序必须执行以下操作：

+   在列表中存储一个或多个位置参数

+   计算参数数量

+   可能对项目进行排序

+   使用 `list` 打印一个新字符串，该字符串根据项目数量格式化参数

我们应该如何开始？

## 3.1 启动程序

我总是会推荐你通过运行 new.py 或将 template/template.py 复制到程序名称来开始编程。这次程序应该叫做 picnic.py，并且你需要将其创建在 03_picnic 目录中。

你可以使用存储在存储库顶层的 new.py 程序来做这件事：

```
$ bin/new.py 03_picnic/picnic.py
Done, see new script "03_picnic/picnic.py."
```

现在进入 03_picnic 目录并运行 `make` `test` 或 `pytest` `-xv` `test.py`。你应该通过前两个测试（程序存在，程序创建用法）并失败第三个测试：

```
test.py::test_exists PASSED                                              [ 14%]
test.py::test_usage PASSED                                               [ 28%]
test.py::test_one FAILED                                                 [ 42%]
```

其余的输出抱怨测试期望的是“你将带来薯片”，但得到的是其他东西：

```
=================================== FAILURES ===================================
___________________________________ test_one ___________________________________

    def test_one():
        """one item"""

        out = getoutput(f'{prg} chips')                                     ①
>       assert out.strip() == 'You are bringing chips.'                     ②
E       assert 'str_arg = ""...nal = "chips"' == 'You are bringing chips.'
E         + You are bringing chips.                                         ③
E         - str_arg = ""                                                    ④
E         - int_arg = "0"
E         - file_arg = ""
E         - flag_arg = "False"
E         - positional = "chips"

test.py:31: AssertionError
====================== 1 failed, 2 passed in 0.56 seconds ======================
```

① 程序正在使用参数“chips”运行。

② 这行代码导致了错误。输出被测试以查看它是否等于字符串“你将带来薯片”。

③ 以加号开始的行显示了预期的内容。

④ 以减号开始的行显示了程序返回的内容。

让我们用参数“chips”运行程序，看看它会得到什么：

```
$ ./picnic.py chips
str_arg = ""
int_arg = "0"
file_arg = ""
flag_arg = "False"
positional = "chips"
```

对，这完全不对！记住，模板还没有正确的参数，只是提供了一些示例，所以我们需要做的第一件事是修复 `get_args()` 函数。如果给定的 *无参数*，你的程序应该打印出如下用法说明：

```
$ ./picnic.py
usage: picnic.py [-h] [-s] str [str ...]
picnic.py: error: the following arguments are required: str
```

下面是 `-h` 或 `--help` 标志的用法：

```
$ ./picnic.py -h
usage: picnic.py [-h] [-s] str [str ...]

Picnic game

positional arguments:
  str           Item(s) to bring

optional arguments:
  -h, --help    show this help message and exit
  -s, --sorted  Sort the items (default: False)
```

我们需要一个或多个位置参数和一个名为 `--sorted` 的可选标志。修改你的 `get_args()` 函数，直到它产生前面的输出。

注意，应该有一个或多个 `item` 参数，因此你应该使用 `nargs='+'` 来定义它。有关详细信息，请参阅附录中的 A.4.5 部分。

## 3.2 编写 picnic.py

图 3.1 展示了我们将要编写的 picnic.py 程序的输入和输出。

![图片](img/3-1.png)

图 3.1 picnic 程序的字符串图，显示了程序将处理的各个输入和输出

程序应该接受一个或多个位置参数，用于携带野餐的物品，以及一个 `-s` 或 `--sorted` 标志来指示是否对物品进行排序。输出将是“你将携带”，然后是按照以下规则格式化的物品列表：

如果只有一个项目，请说明该项目：

```
$ ./picnic.py chips
You are bringing chips.
```

+   如果有两个物品，在物品之间放置“and”。注意，“potato chips”只是一个恰好包含两个单词的 *单个字符串*。如果你省略引号，程序会有三个参数。这里你使用单引号还是双引号无关紧要：

    ```
    $ ./picnic.py "potato chips" salad
    You are bringing potato chips and salad.
    ```

+   如果有三个或更多物品，在物品和“and”之前放置一个逗号和空格，并在最后一个元素之前放置一个逗号（有时称为“牛津逗号”），因为你的作者是一名英语文学专业的学生，虽然我可能最终停止在句子末尾使用两个空格，但你可以从我冰冷、死去的双手中夺走牛津逗号：

    ```
    $ ./picnic.py "potato chips" salad soda cupcakes
    You are bringing potato chips, salad, soda, and cupcakes.
    ```

如果指定了 `-s` 或 `--sorted` 标志，请确保对物品进行排序：

```
$ ./picnic.py --sorted salad soda cupcakes
You are bringing cupcakes, salad, and soda.
```

为了弄清楚我们有多少个物品，如何对它们进行排序和切片，以及如何格式化输出字符串，我们需要讨论 Python 中的 `list` 类型。

## 3.3 列表介绍

是时候学习如何定义位置参数，以便它们可以作为 `list` 使用。也就是说，如果我们像这样运行程序，

```
$ ./picnic.py salad chips cupcakes
```

参数 `salad` `chips` `cupcakes` 将作为程序内部的字符串 `list` 可用。如果你在 Python 中 `print()` 一个 `list`，你会看到如下内容：

```
['salad', 'chips', 'cupcakes']
```

| 方括号告诉我们这是一个 `list`，元素周围的引号告诉我们它们是字符串。注意，物品的顺序与命令行上提供的顺序相同。列表总是保持其顺序！ | ![图片](img/3-unnumb-4.png) |
| --- | --- |

让我们进入 REPL，创建一个名为 `items` 的变量来保存一些美味的食物，以便在野餐上携带。我真的很希望你自己输入这些命令，无论是在 `python3` REPL、IPython 还是 Jupyter Notebook 中。与语言进行实时交互非常重要。

要创建一个新的空 `list`，你可以使用 `list()` 函数：

```
>>> items = list()
```

或者你可以使用空方括号：

```
>>> items = []
```

检查 Python 对 `type()` 的输出。是的，它是一个 `list`：

```
>>> type(items)
<class 'list'>
```

我们需要知道的第一件事是我们要为野餐准备多少 `items`。就像 `str` 一样，我们可以使用 `len()`（长度）来获取 `items` 中的元素数量：

```
>>> len(items)
0
```

空列表的长度是 `0`。

### 3.3.1 向列表中添加一个元素

空列表并不很有用。让我们看看我们如何添加新项目。我们在上一章中使用了 `help(str)` 来阅读有关字符串方法的文档——属于 Python 中每个 `str` 的函数。这里我想让你使用 `help(list)` 来了解 `list` 方法：

```
>>> help(list)
```

记住，按空格键或 *F* 键（或 Ctrl-F）可以前进，按 *B* 键（或 Ctrl-B）可以后退。按 / 键可以搜索字符串。

你会看到很多“双下划线”方法，比如 `__len__`。跳过那些，第一个方法就是 `list.append()`，我们可以用它来向列表的末尾添加项目。

如果我们评估 `items`，空括号会告诉我们它是空的：

```
>>> items
[]
```

让我们向列表末尾添加“sammiches”：

```
>>> items.append('sammiches')
```

没有发生任何事，那么我们怎么知道它是否成功了？让我们检查长度。它应该是 `1`：

```
>>> len(items)
1
```

欢呼！这成功了。在测试的精神下，我们将使用 `assert` 语句来验证长度是 `1`：

```
>>> assert len(items) == 1
```

什么都没发生是好事。当断言失败时，它会触发一个异常，导致大量消息输出。

如果你输入 `items` 并在 REPL 中按 Enter 键，Python 将会显示其内容：

```
>>> items
['sammiches']
```

好极了，我们添加了一个元素。

### 3.3.2 向列表中添加多个元素

让我们尝试将“chips”和“ice cream”添加到 `items` 中：

```
>>> items.append('chips', 'ice cream')
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: append() takes exactly one argument (2 given)
```

这里有一个讨厌的异常，这些异常会导致你的程序 *崩溃*，我们无论如何都想避免这种情况。正如你所看到的，`append()` 函数需要 `exactly` 一个 `argument`，而我们给了它两个。如果你查看 `items`，你会看到什么都没加：

```
>>> items
['sammiches']
```

好吧，也许我们本应该给它一个要添加的 `list`？让我们试试：

```
>>> items.append(['chips', 'ice cream'])
```

好吧，这并没有引发异常，所以可能它成功了？我们预计会有三个 `items`，所以让我们用一个断言来检查一下：

```
>>> assert len(items) == 3
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AssertionError
```

我们又遇到了另一个异常，因为 `len(items)` 不是 `3`。长度是多少？

```
>>> len(items)
2
```

只有 `2` 个？让我们看看 `items`：

```
>>> items
['sammiches', ['chips', 'ice cream']]
```

检查一下！列表可以存储任何类型的数据，比如字符串、数字，甚至其他列表（见图 3.2）。我们要求 `items.append()` 添加 `['chips',` `'ice` `cream']`，这是一个列表，这正是它所做的事情。当然，这并不是我们想要的。

![图片 3-2](img/3-2.png)

图 3.2 列表可以存储任何混合类型的数据，例如字符串和另一个字符串列表。

让我们重置 `items` 以便修复这个问题：

```
>>> items = ['sammiches']
```

如果你继续阅读帮助文档，你会找到 `list.extend()` 方法：

```
|  extend(self, iterable, /)
|  Extend list by appending elements from the iterable.
```

| 让我们试试：

```
>>> items.extend('chips', 'ice cream')
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: extend() takes exactly one argument (2 given)
```

| ![图片 3-5](img/3-unnumb-5.png) |
| --- |

哎，真让人沮丧！现在 Python 告诉我们`extend()``恰好`需要`一个`参数，如果你查看`help`，它应该是一个`iterable`。`list`是一种你可以迭代的（从头到尾遍历）东西，所以这会起作用：

```
>>> items.extend(['chips', 'ice cream'])
```

没有发生任何事情。没有异常，所以可能成功了？让我们检查长度。它*应该*是 3：

```
>>> assert len(items) == 3
```

是的！让我们看看我们添加的项目：

```
>>> items
['sammiches', 'chips', 'ice cream']
```

太好了！这听起来像是一次相当美味的出行。

如果你知道将要放入`list`中的所有内容，你可以这样创建它：

```
>>> items = ['sammiches', 'chips', 'ice cream']
```

`list.append()`和`list.extend()`方法将新元素添加到给定`list`的*末尾*。`list.insert()`方法允许你通过指定索引将新项目放置在任何位置。我可以使用索引`0`将新元素放在`items`的开始位置：

```
>>> items.insert(0, 'soda')
>>> items
['soda', 'sammiches', 'chips', 'ice cream']
```

我建议你阅读所有的`list`函数，这样你就可以了解这个数据结构有多强大。除了`help(list)`之外，你还可以在这里找到很多优秀的文档：[`docs.python.org/3/tutorial/datastructures.html`](https://docs.python.org/3/tutorial/datastructures.html)。

### 3.3.3 列表索引

现在我们有一个`list`。我们知道如何使用`len()`来找出`items`列表中有多少个项目，现在我们需要知道如何获取列表的部分来格式化。

Python 中`list`的索引看起来与`str`的索引完全相同（图 3.3）。（这实际上让我有点不舒服，所以我倾向于想象一个`str`是一个字符的`list`，然后我感觉好一些。）

![](img/3-3.png)

图 3.3 列表和字符串的索引是相同的。对于两者，你都是从 0 开始计数的，你也可以使用负数来从末尾索引。

Python 中的所有索引都是零偏移的，所以`items`的第一个元素在索引`items[0]`：

```
>>> items[0]
'soda'
```

如果索引是负数，Python 将从`list`的末尾开始反向计数。索引`-1`是`list`的最后一个元素：

```
>>> items[-1]
'ice cream'
```

当使用索引来引用`list`中的元素时，你应该非常小心。这是不安全的代码：

```
>>> items[10]
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
IndexError: list index out of range
```

警告 引用不存在的索引将导致异常。

你很快就会学会如何安全地*迭代*，或者遍历`list`，这样你就不必使用索引来获取元素。

### 3.3.4 列表切片

你可以通过使用`list[start:stop]`来从`list`中提取“切片”（子列表）。要获取前两个元素，你使用`[0:2]`。记住，`2`实际上是第三个元素的索引，但它不是包含的，如图 3.4 所示。

```
>>> items[0:2]
['soda', 'sammiches']
```

![](img/3-4.png)

图 3.4 列表切片的`stop`值不包括在内。如果省略了`stop`值，切片将延伸到列表的末尾。

如果你省略了`start`，它将默认为`0`的值，所以以下行做的是同样的事情：

```
>>> items[:2]
['soda', 'sammiches']
```

如果你省略了`stop`，它将延伸到`list`的末尾：

```
>>> items[2:]
['chips', 'ice cream']
```

奇怪的是，切片使用不存在的`列表`索引是完全**安全的**。例如，我们可以要求从索引`10`到末尾的所有元素，即使索引`10`处没有任何内容。而不是异常，我们得到一个空的`列表`：

```
>>> items[10:]
[]
```

对于本章的练习，你需要将单词“and”插入到`列表`中，如果列表中有三个或更多元素。你能使用`列表`索引来完成这个操作吗？

### 3.3.5 在列表中查找元素

我们记得要带上薯片吗？

通常，你可能会想知道某个项目是否在`列表`中。`index`方法将返回元素在`列表`中的位置：

```
>>> items.index('chips')
2
```

注意，`list.index()`是不安全的代码，因为它如果参数不在`列表`中将会引发异常。看看如果我们检查一个烟雾机会发生什么：

```
>>> items.index('fog machine')
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ValueError: 'fog machine' is not in list
```

你永远不应该使用`list.index()`，除非你首先验证元素是否存在。我们在第二章中使用`x in y`方法来检查一个字母是否在元音字符串中，也可以用于列表。如果`x`在`y`的集合中，我们得到一个`True`值：

```
>>> 'chips' in items
True
```

| 我希望它们是盐和醋味的薯片。如果元素不存在，相同的代码会返回`False`：

```
>>> 'fog machine' in items
False
```

我们需要与规划委员会谈谈。没有烟雾机，野餐会是什么样子？| ![](img/3-unnumb-6.png) |

### 3.3.6 从列表中删除元素

`list.pop()`方法将删除并返回索引处的元素，如图 3.5 所示。默认情况下，它将删除最后一个项目（`-1`）。

```
>>> items.pop()
'ice cream'
```

![](img/3-5.png)

图 3.5 `list.pop()`方法将从列表中删除一个元素。

如果我们查看`items`，我们会看到它现在比之前短了一个：

```
>>> items
['soda', 'sammiches', 'chips']
```

我们可以使用索引值来删除特定位置的元素。例如，我们可以使用`0`来删除第一个元素（见图 3.6）：

```
>>> items.pop(0)
'soda'
```

![](img/3-6.png)

图 3.6 你可以指定一个索引值给`list.pop()`以删除特定的元素。

现在`items`变得更短了：

```
>>> items
['sammiches', 'chips']
```

你也可以使用`list.remove()`方法来删除给定项目的第一个出现（见图 3.7）：

```
>>> items.remove('chips')
>>> items
['sammiches']
```

![](img/3-7.png)

图 3.7 `list.remove()`方法将删除与给定值匹配的元素。

警告：如果元素不存在，`list.remove()`方法将引发异常。

| 如果我们尝试使用`items.remove()`再次删除薯片，我们会得到一个异常：

```
>>> items.remove('chips')
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ValueError: list.remove(x): x not in list
```

| ![](img/3-unnumb-7.png) |
| --- |

所以，除非你已验证给定元素在`列表`中，否则不要使用此代码：

```
item = 'chips'
if item in items:
    items.remove(item)
```

### 3.3.7 对列表进行排序和反转

如果使用`--sorted`标志调用我们的程序，我们需要对项目进行排序。你可能会在帮助文档中注意到，两个方法`list.reverse()`和`list.sort()`都强调它们是**就地操作**。这意味着**列表**本身将被反转或排序，而不会返回任何内容。所以，给定这个`列表`，

```
>>> items = ['soda', 'sammiches', 'chips', 'ice cream']
```

| `items.sort()`方法将返回空值：

```
>>> items.sort()
```

如果你检查`items`，你会看到项目已经按字母顺序排序：

```
>>> items
['chips', 'ice cream', 'sammiches', 'soda']
```

| ![](img/3-unnumb-8.png) |
| --- |

与 `list.sort()` 一样，`list.reverse()` 调用不会返回任何内容：

```
>>> items.reverse()
```

但现在 `items` 的顺序是相反的：

```
>>> items
['soda', 'sammiches', 'ice cream', 'chips']
```

`list.sort()` 和 `list.reverse()`*方法* 容易与 `sorted()` 和 `reversed()`*函数* 混淆。`sorted()`*函数* 接受一个 `list` 作为参数并 *返回* 一个新的 `list`：

```
>>> items = ['soda', 'sammiches', 'chips', 'ice cream']
>>> sorted(items)
['chips', 'ice cream', 'sammiches', 'soda']
```

重要的是要注意，`sorted()` 函数 *不会改变* 给定的 `list`：

```
>>> items
['soda', 'sammiches', 'chips', 'ice cream']
```

注意，Python 会按 *数值* 对 `list` 进行排序，所以我们有这个优势，这很好：

```
>>> sorted([4, 2, 10, 3, 1])
[1, 2, 3, 4, 10]
```

警告：混合字符串和数字的 `list` 排序将导致异常！

```
>>> sorted([1, 'two', 3, 'four'])
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: '<' not supported between instances of 'str' and 'int'
```

`list.sort()`*方法* 是属于 `list` 的函数。它可以接受影响排序方式的参数。让我们查看 `help(list.sort)`：

```
sort(self, /, *, key=None, reverse=False)
    Stable sort *IN PLACE*.
```

这意味着我们也可以按相反顺序对 `items` 进行排序，如下所示：

```
>>> items.sort(reverse=True)
```

现在它们看起来是这样的：

```
>>> items
['soda', 'sammiches', 'ice cream', 'chips']
```

| ![](img/3-unnumb-9.png) | `reversed()` 函数的工作方式略有不同：

```
>>> reversed(items)
<list_reverseiterator object at 0x10e012ef0>
```

我敢打赌你期望看到一个新的 `list`，其中的项目顺序相反。这是一个 Python 中 *惰性* 函数的例子。反转 `list` 的过程可能需要一段时间，所以 Python 正在显示它已经生成了一个 *迭代器对象*，当我们实际需要元素时，它将提供反转的 `list`。|

我们可以通过使用 `list()` 函数来评估迭代器，在 REPL 中查看我们的 `reversed()` 列表中的值：

```
>>> list(reversed(items))
['ice cream', 'chips', 'sammiches', 'soda']
```

与 `sorted()` 函数一样，原始的 `items` 保持不变：

```
>>> items
['soda', 'sammiches', 'chips', 'ice cream']
```

如果你使用 `list.sort()` 方法而不是 `sorted()` 函数，你可能会丢失你的数据。想象一下，你想要将 `items` 设置为排序后的 `items` 列表，如下所示：

```
>>> items = items.sort()
```

`items` 中现在有什么？如果你在 REPL 中打印 `items`，你不会看到任何有用的内容，所以检查 `type()`：

```
>>> type(items)
<class 'NoneType'>
```

它不再是 `list`。我们将其设置为调用 `items.sort()` 方法的返回结果，这将 *就地* 改变 `items` 并返回 `None`。

如果你的程序中提供了 `--sorted` 标志，你需要对项目进行排序才能通过测试。你会使用 `list.sort()` 还是 `sorted()` 函数？

### 3.3.8 列表是可变的

正如你所看到的，我们可以很容易地改变 `list`。`list.sort()` 和 `list.reverse()` 方法改变整个列表，但你也可以通过索引引用来更改任何单个元素。也许我们应该通过用苹果替换薯片来使我们的野餐稍微健康一些：

```
>>> items
['soda', 'sammiches', 'chips', 'ice cream']
>>> if 'chips' in items:                     ①
...     idx = items.index('chips')           ②
...     items[idx] = 'apples'                ③
...
```

① 检查字符串 'chips' 是否在项目列表中。

② 将 'chips' 的索引分配给变量 idx。

③ 使用索引 idx 将元素更改为 'apples'。

让我们查看 `items` 以验证结果：

```
>>> items
['soda', 'sammiches', 'apples', 'ice cream']
```

| 我们也可以编写几个测试：

```
>>> assert 'chips' not in items     ①
>>> assert 'apples' in items        ②
```

① 确保菜单上不再有“chips”。② 检查我们现在是否有“apples”。 | ![](img/3-unnumb-10.png) |

当有三个或更多项目时，你需要在最后一个元素之前将单词“and”放入你的列表中。你能用这个想法吗？

### 3.3.9 列表连接

在本章的练习中，你需要根据给定列表中的元素数量打印一个字符串。该字符串将在列表元素之间插入其他字符串，如逗号和空格（`,` `'`）。

以下语法将使用由逗号和空格组成的字符串连接列表：

```
>>> ', '.join(items)
'soda, sammiches, chips, ice cream'
```

![](img/3-unnumb-11.png)

之前的代码使用了 `str.join()` 方法并将 `list` 作为参数传递。这对我来说总感觉是反过来的，但就是这样。

`str.join()` 的结果是一个新的字符串：

```
>>> type(', '.join(items))
<class 'str'>
```

原始的 `list` 保持不变：

```
>>> items
['soda', 'sammiches', 'chips', 'apples']
```

我们可以用 Python 的 `list` 做很多事情，但这应该足以让你解决本章的问题。

## 3.4 使用 if/elif/else 的条件分支

你需要根据项目数量使用条件分支，以正确格式化输出。在第二章的练习中，有两个条件——要么是元音，要么不是——所以我们使用了 `if`/`else` 语句。这里我们有三个选项要考虑，所以你将不得不使用 `elif`（else-if）。

例如，假设我们想要通过三个选项来根据年龄对某人进行分类：

+   如果他们的年龄大于 `0`，则是有效的。

+   如果他们的年龄小于 `18`，他们是未成年人。

+   否则，他们 18 岁或以上，这意味着他们可以投票。

我们可以这样编写代码：

```
>>> age = 15
>>> if age < 0:
...     print('You are impossible.')
... elif age < 18:
...     print('You are a minor.')
... else:
...     print('You can vote.')
...
You are a minor.
```

看看你是否能使用这个例子来弄清楚如何为 picnic.py 编写三个选项。首先编写处理一个项目的分支。然后编写处理两个项目的分支。接着编写处理三个或更多项目的最后一个分支。每次修改你的程序后都要运行测试。

### 3.4.1 写作时间

在你看我的解决方案之前，先自己写程序。这里有一些提示：

+   进入你的 03_picnic 目录并运行 `new.py` `picnic.py` 来创建你的程序。然后运行 `make` `test`（或 `pytest` `-xv` `test.py`）。你应该通过前两个测试。

+   接下来，努力让你的 `--help` 使用说明看起来像本章前面展示的示例。正确定义你的参数非常重要。对于 `items` 参数，查看 `argparse` 中的 `nargs`，如附录 A.4.5 节所述。

+   如果你使用 new.py 来启动你的程序，确保保留布尔标志并修改你的 `sorted` 标志。

+   按顺序解决测试！首先处理一个项目，然后处理两个项目，接着处理三个。然后处理排序后的项目。

在你阅读解决方案之前，尝试编写程序并通过测试，这将让你从这本书中获得最大的收益！

## 3.5 解决方案

这是一种满足测试的方法。如果你写了不同的代码并且通过了，那也很好！

```
#!/usr/bin/env python3
"""Picnic game"""

import argparse

# --------------------------------------------------
def get_args():                                              ①
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Picnic game',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('item',                             ②
                        metavar='str',
                        nargs='+',
                        help='Item(s) to bring')

    parser.add_argument('-s',                               ③
                        '--sorted',
                        action='store_true',
                        help='Sort the items')

    return parser.parse_args()                              ④

# --------------------------------------------------
def main():                                                 ⑤
    """Make a jazz noise here"""

    args = get_args()                                       ⑥
    items = args.item                                       ⑦
    num = len(items)                                        ⑧

    if args.sorted:                                         ⑨
        items.sort()                                        ⑩

    bringing = ''                                           ⑪
    if num == 1:                                            ⑫
        bringing = items[0]                                 ⑫
    elif num == 2:                                          ⑬
        bringing = ' and '.join(items)                      ⑬
    else:                                                   ⑭
        items[-1] = 'and ' + items[-1]                      ⑭
        bringing = ', '.join(items)                         ⑮

    print('You are bringing {}.'.format(bringing))          ⑯

# --------------------------------------------------
if __name__ == '__main__':                                  ⑰
    main()                                                  ⑰
```

① 将 get_args() 函数放在前面，这样我们就可以在阅读时轻松地看到程序接受的内容。请注意，这里的函数顺序对 Python 来说并不重要，只对我们读者来说重要。

② 项目参数使用 nargs='+'，这样它将接受一个或多个位置参数，这些参数将是字符串。

③ 短名（-s）和长名（--sorted）中的破折号使这成为一个选项。此参数没有关联的值。它要么存在（在这种情况下为 True），要么不存在（False）。

④ 处理命令行参数并将它们返回给调用者。

⑤ main()函数是程序开始的地方。

⑥ 调用 get_args()函数并将返回值放入变量 args 中。如果解析参数时出现问题，程序将在返回值之前失败。

⑦ 将 args 中的项目列表复制到新变量 items 中。

⑧ 使用 len()函数获取列表中的项目数量。由于我们使用 nargs='+’定义了参数，所以项目数量永远不会为零。

⑨ args.sorted 的值将是 True 或 False。

⑩ 如果我们需要排序项目，调用 items.sort()方法就地排序它们。

⑪ 使用空字符串初始化一个变量来保存我们要带来的项目。

⑫ 如果项目数量为 1，我们将一个项目分配给 bringing。

⑬ 如果项目数量为 2，在项目之间插入字符串'和'。

⑭ 否则，将 items 中的最后一个元素更改为在现有内容之前追加字符串'和'。

⑮ 将项目用逗号和空格连接起来。

⑯ 使用 str.format()方法将变量插入到输出字符串中。

⑰ 当 Python 运行程序时，它将读取到这一点的所有行，但不会运行任何内容。在这里我们查看我们是否在“main”命名空间中。如果是，我们调用 main()函数使程序开始。

## 3.6 讨论

怎么样？写你的版本花了很长时间吗？它与我的版本有多大的不同？让我们谈谈我的解决方案。如果你的解决方案与我的不同，只要通过测试就可以。

### 3.6.1 定义参数

此程序可以接受可变数量的参数，这些参数都是同一类型（字符串）。在我的`get_args()`方法中，我定义了一个`item`如下：

```
parser.add_argument('item',                    ①
                    metavar='str',             ②
                    nargs='+',                 ③
                    help='Item(s) to bring')   ④
```

① 调用参数

② 在使用说明中对用户指示这是一个字符串

③ 参数的数量，其中“+”表示一个或多个

④ 较长的帮助描述，在-h 或--help 选项中显示

此程序还接受`-s`和`--sorted`参数。它们是“标志”，通常意味着如果它们存在则为 True，不存在则为 False。记住，前面的破折号使它们成为可选的。

```
parser.add_argument('-s',                    ①
                    '--sorted',              ②
                    action='store_true',     ③
                    help='Sort the items')   ④
```

① 短标志名

② 长标志名

③ 如果标志存在，存储 True 值。默认值将是 False。

④ 较长的帮助描述

### 3.6.2 分配和排序项目

在`main()`函数中，我调用`get_args()`来获取参数，并将它们分配给`args`变量。然后我创建`items`变量来保存`args.item`值：

```
def main():
    args = get_args()
    items = args.item
```

如果`args.sorted`为 True，我需要排序`items`。在这里我选择了就地`sort`方法：

```
if args.sorted:
    items.sort()
```

现在我有了项目，如果需要，已经排序，我需要将它们格式化以供输出。

### 3.6.3 格式化项目

我建议你按顺序解决测试。我们需要解决四个条件：

+   没有项目

+   一个项目

+   两个项目

+   三个或更多项目

第一个测试实际上是由`argparse`处理的--如果用户没有提供任何参数，他们会收到一个用法信息：

```
$ ./picnic.py
usage: picnic.py [-h] [-s] str [str ...]
picnic.py: error: the following arguments are required: str
```

由于`argparse`处理了没有参数的情况，我们必须处理其他三种情况。这里有一个这样做的方法：

```
bringing = ''                          ①
if num == 1:                           ②
    bringing = items[0]                ③
elif num == 2:                         ④
    bringing = ' and '.join(items)     ⑤
else:                                  ⑥
    items[-1] = 'and ' + items[-1]     ⑦
    bringing = ', '.join(items)        ⑧
```

① 初始化一个变量来表示我们要带什么。

② 检查项目数量是否为 1。

③ 如果只有一个项目，那就带这一个项目。

④ 检查项目数量是否为 2。

⑤ 如果有两个项目，我们将项目连接在字符串`' and '`上。

⑥ 否则...

⑦ 在最后一个项目之前插入字符串`'and '`。

⑧ 将所有项目连接在字符串`', '`上。

你能想出其他做这件事的方法吗？

### 3.6.4 打印项目

最后，为了`print()`输出，我使用了一个格式化字符串，其中`{}`表示一个值的占位符，如下所示：

```
>>> print('You are bringing {}.'.format(bringing))
You are bringing salad, soda, and cupcakes.
```

如果你愿意，可以使用一个`f''`-字符串：

```
>>> print(f'You are bringing {bringing}.')
You are bringing salad, soda, and cupcakes.
```

他们都完成了工作。

## 3.7 进一步了解

+   添加一个选项，让用户可以选择不使用牛津逗号（尽管这是一个在道德上无法辩护的选择）。

+   添加一个选项，允许用户使用传递给用户的字符（如如果项目列表需要包含逗号，则使用分号）来分隔项目。

确保在 test.py 程序中添加测试以确保你的新功能是正确的！

## 摘要

+   Python 列表是有序的 Python 数据类型的序列，如字符串和数字。

+   有像`list.append()`和`list.extend()`这样的方法可以向`list`中添加元素。使用`list.pop()`和`list.remove()`来删除元素。

+   你可以使用`x in y`来询问元素`x`是否在列表`y`中。你也可以使用`list.index()`来查找元素的索引，但如果元素不存在，这将引发异常。

+   列表可以排序和反转，列表内的元素可以修改。当元素的顺序很重要时，列表很有用。

+   字符串和列表共享许多特性，例如使用`len()`来找到它们的长度，使用基于 0 的索引，其中`0`是第一个元素，`-1`是最后一个，以及使用切片从整体中提取较小的部分。

+   `str.join()`方法可以用来从一个`list`中创建一个新的`str`。

+   `if`/`elif`/`else`可以根据条件分支代码。
