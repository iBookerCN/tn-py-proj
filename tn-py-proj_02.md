# 1  如何编写和测试 Python 程序

| 在你开始做练习之前，我想讨论如何编写有文档和测试的程序。具体来说，我们将

+   编写一个 Python 程序来输出“Hello, World!”

+   使用 `argparse` 处理命令行参数

+   使用 Pytest 运行代码测试。

+   了解 `$PATH`

+   使用像 YAPF 和 Black 这样的工具来格式化代码

+   使用像 Flake8 和 Pylint 这样的工具来查找代码中的问题

+   使用 new.py 程序来创建新程序

| ![](img/1-unnumb-1.png) |
| --- |

## 1.1 创建你的第一个程序

在任何语言中，将“Hello, World!”作为你的第一个程序是很常见的，所以让我们从这里开始。我们将努力制作一个版本，它可以问候作为参数传递的任何名字。当需要时，它还会打印一条有用的消息，我们将使用测试来确保它正确地完成所有操作。

在 01_hello 目录中，你会看到我们将要编写的 hello 程序的几个版本。还有一个名为 test.py 的程序，我们将用它来测试程序。

首先，在那个目录中创建一个名为 hello.py 的文本文件。如果你在 VS Code 或 PyCharm 中工作，你可以使用文件 > 打开来将 01_hello 目录作为项目打开。这两个工具都有一个类似文件 > 新建菜单选项，允许你在该目录中创建新文件。在 01_hello 目录内创建 hello.py 文件非常重要，这样 test.py 程序才能找到它。

一旦你开始了一个新文件，添加以下行：

```
print('Hello, World!')
```

是时候运行你的新程序了！在 VS Code 或 PyCharm 中打开一个终端窗口，或者在任何其他终端中，导航到你的 hello.py 程序所在的目录。你可以使用命令 `python3 hello.py` 来运行它——这将导致 Python 3 版本执行名为 hello.py 的文件中的命令。你应该看到以下内容：

```
$ python3 hello.py
Hello, World!
```

图 1.1 显示了它在 Repl.it 界面中的样子。

![](img/1-1.png)

图 1.1 使用 Repl.it 编写和运行我们的第一个程序

如果这是你的第一个 Python 程序，恭喜你！

## 1.2 注释行

| 在 Python 中，`#` 字符及其后面的任何内容都会被 Python 忽略。这有助于在代码中添加注释或在测试和调试时临时禁用代码行。始终记录你的程序是个好主意，表明程序的目的或作者的姓名和电子邮件地址，或者两者都要。我们可以用注释来做这件事： | ![](img/1-unnumb-2.png) |
| --- | --- |

```
# Purpose: Say hello
print('Hello, World!')
```

如果你再次运行此程序，你应该看到与之前相同的输出，因为“目的”行被忽略了。请注意，任何位于 `#` 左侧的文本都会被执行，所以如果你喜欢，可以在行尾添加注释。

## 1.3 测试你的程序

我最想教给你的基本思想是如何测试你的程序。我在 01_hello 目录中编写了一个 test.py 程序，我们可以用它来测试我们新的 hello.py 程序。

我们将使用 pytest 来执行所有命令并告诉我们我们通过了多少个测试。我们将包括 `-v` 选项，它告诉 pytest 创建“详细”输出。如果你这样运行它，你应该看到以下输出作为前几行。之后将跟随更多行，显示有关未通过测试的更多信息。

注意：如果你得到“pytest: 命令未找到”的错误，你需要安装 `pytest` 模块。请参阅本书引言中的“安装模块”部分。

```
$ pytest -v test.py
============================= test session starts ==============================
...
collected 5 items

test.py::test_exists PASSED                                              [ 20%] ①
test.py::test_runnable PASSED                                            [ 40%] ②
test.py::test_executable FAILED                                          [ 60%] ③
test.py::test_usage FAILED                                               [ 80%] ④
test.py::test_input FAILED                                               [100%] ⑤

=================================== FAILURES ===================================
```

① 第一次测试始终检查预期的文件是否存在。这里测试正在寻找 hello.py。

② 第二次测试尝试使用 python3 hello.py 运行程序，然后检查程序是否打印了 “Hello, World!” 如果你遗漏了任何一个字符，比如忘记了一个逗号，测试将指出错误，所以请仔细阅读！

③ 第三次测试检查程序是否“可执行”。这个测试失败了，所以接下来我们将讨论如何让它通过。

④ 第四次测试请求程序帮助，但没有得到任何回应。我们将添加打印 “usage” 语句的能力，该语句描述了如何使用我们的程序。

⑤ 最后一次测试检查程序能否问候我们作为参数传递的名字。由于我们的程序尚未接受参数，我们还需要添加这个功能。

我已经按照我希望帮助你以逻辑顺序编写程序的顺序编写了测试。如果程序未通过某个测试，就没有理由在它之后继续运行测试。我建议你始终使用 `-x` 标志运行测试，以在第一个失败的测试时停止，并使用 `-v` 标志以打印详细输出。你可以将这些标志组合起来，例如 `-xv` 或 `-vx`。以下是使用这些选项时我们的测试看起来像什么：

```
$ pytest -xv test.py
============================= test session starts ==============================
...
collected 5 items

test.py::test_exists PASSED                                              [ 20%]
test.py::test_runnable PASSED                                            [ 40%]
test.py::test_executable FAILED                                          [ 60%]  ①

=================================== FAILURES ===================================
_______________________________ test_executable ________________________________

    def test_executable():
        """Says 'Hello, World!' by default"""

        out = getoutput({prg})
>       assert out.strip() == 'Hello, World!'                                    ②
E       AssertionError: assert '/bin/sh: ./h...ission denied' == 'Hello, World!' ③
E         - /bin/sh: ./hello.py: Permission denied                               ④
E         + Hello, World!                                                        ⑤

test.py:30: AssertionError
!!!!!!!!!!!!!!!!!!!!!!!!!! stopping after 1 failures !!!!!!!!!!!!!!!!!!!!!!!!!!!
========================= 1 failed, 2 passed in 0.09s ==========================
```

① 这个测试失败了。因为我们使用了 -x 选项运行 pytest，所以不再运行更多测试。

② 这行开头的尖括号 (>) 表示后续错误的来源。

③ 这行开头的 “E” 表示这是一个“错误”你应该阅读。AssertionError 表示 test.py 程序正在尝试执行 ./hello.py 命令以查看它是否会输出文本 “Hello, World!”

④ 横杠字符 (-) 表示实际命令的输出是“权限被拒绝。”

⑤ 加号 (+) 表示测试期望得到 “Hello, World!”

让我们谈谈如何修复这个错误。

## 1.4 添加 #! (shebang) 行

你到目前为止学到的一件事是，Python 程序生活在纯文本文件中，你要求 `python3` 来执行。许多其他编程语言，如 Ruby 和 Perl，以相同的方式工作--我们把这些语言的命令输入到文本文件中，并用正确的语言运行它。在这些程序中放置一个特殊的注释行来指示需要使用哪种语言来执行文件中的命令是很常见的。

这条注释行以 `#!` 开头，这个昵称叫“shebang”（发音为“shuh-bang”——我总是把 `#` 想象成“shuh”，把 `!` 想象成“bang！”）。就像任何其他注释一样，Python 会忽略 shebang，但操作系统（如 macOS 或 Windows）会使用它来决定使用哪个程序来运行文件的其余部分。

这里是你应该添加的 shebang：

```
#!/usr/bin/env python3
```

`env` 程序会告诉你关于你的“环境”的信息。当我在我电脑上运行 `env` 时，我看到许多输出行，如 `USER=kyclark` 和 `HOME=/Users/kyclark`。这些值可以作为变量 `$USER` 和 `$HOME` 访问：

```
$ echo $USER
kyclark
$ echo $HOME
/Users/kyclark
```

如果你在你电脑上运行 `env`，你应该看到你的登录名和你的主目录。当然，它们的值会与我的不同，但我们（可能）都有这两个概念。

你可以使用 `env` 命令来查找并运行程序。如果你运行 `env python3`，如果它能找到，就会运行一个 `python3` 程序。以下是我电脑上的显示结果：

```
$ env python3
Python 3.8.1 (v3.8.1:1b293b6006, Dec 18 2019, 14:08:53)
[Clang 6.0 (clang-600.0.57)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

`env` 程序正在环境中寻找 `python3`。如果 Python 没有安装，它将无法找到它，但 Python 也可能被安装了多次。你可以使用 `which` 命令来查看它找到了哪个 `python3`：

```
$ which python3
/Library/Frameworks/Python.framework/Versions/3.8/bin/python3
```

如果我在 Repl.it 上运行这个命令，我可以看到 `python3` 存在于不同的位置。它在你的电脑上存在在哪里？

```
$ which python3
/home/runner/.local/share/virtualenvs/python3/bin/python3
```

正如我的 `$USER` 名称与你的不同一样，我的 `python3` 可能也与你的不同。如果 `env` 命令能够找到 `python3`，它就会执行它。如前所述，如果你单独运行 `python3`，它将打开一个 REPL。

如果我把我的 `python3` 路径放在 shebang 行，就像这样，

```
#!/Library/Frameworks/Python.framework/Versions/3.8/bin/python3
```

如果我的程序在另一个安装了 `python3` 但位置不同的电脑上运行，它可能不会工作。我怀疑它在你电脑上也不会工作。这就是为什么你应该始终使用 `env` 程序来查找特定于运行它的机器的 `python3`。

现在你的程序应该看起来是这样的：

```
#!/usr/bin/env python3       ①
# Purpose: Say hello         ②
print('Hello, World!')       ③
```

① Shebang 行指示操作系统使用 /usr/bin/env 来查找 python3 以解释这个程序。

② 一条注释行，记录程序的用途

③ 一个 Python 命令，用于将一些文本打印到屏幕上

## 1.5 使程序可执行

| 到目前为止，我们一直是明确地告诉 `python3` 运行我们的程序，但自从我们添加了 shebang 之后，我们可以直接执行程序，让操作系统自行判断应该使用 `python3`。这种做法的优势在于，我们可以将我们的程序复制到其他程序所在的目录中，并在电脑的任何位置执行它。完成这一步的第一步是使用 `chmod` 命令（*改变模式*）使我们的程序“可执行”。把它想象成把你的程序“打开”。运行以下命令使 hello.py 可执行： | ![](img/1-unnumb-3.png) |
| --- | --- |

```
$ chmod +x hello.py       ①
```

① +x 将向文件添加一个“可执行”属性。

现在你可以这样运行程序：

```
$ ./hello.py      ①
Hello, World!
```

① `./` 是当前目录，当你与程序在同一个目录时运行程序是必要的。

## 1.6 理解 $PATH

设置 shebang 行并使你的程序可执行的最大原因之一是，你可以像其他命令和程序一样安装你的 Python 程序。我们之前使用了 `which` 命令来找到 Repl.it 实例中 `python3` 的位置：

```
$ which python3
/home/runner/.local/share/virtualenvs/python3/bin/python3
```

`env` 程序是如何找到它的？Windows、macOS 和 Linux 都有一个 `$PATH` 变量，它是操作系统查找程序的目录列表。例如，这是我 Repl.it 实例的 `$PATH`：

```
> echo $PATH
/home/runner/.local/share/virtualenvs/python3/bin:/usr/local/bin:\
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

目录之间由冒号 (`:`) 分隔。注意，`python3` 所在的目录是 `$PATH` 中的第一个。这是一个相当长的字符串，所以我用反斜杠 (`\`) 字符将其断开，以便更容易阅读。如果你将你的 hello.py 程序复制到 `$PATH` 中列出的任何目录，你就可以执行像 hello.py 这样的程序，而不需要前面的 `./`，也不需要在与程序相同的目录中。

这样想一下 `$PATH`：如果你在家里找不到钥匙，你会从左上角的厨房橱柜开始找，然后逐个检查每个橱柜，接着是存放餐具和厨房小工具的抽屉，然后转到浴室和卧室的衣柜？还是你会先从你通常放钥匙的地方开始找，比如前门旁边的钥匙挂钩，然后继续检查你最喜欢的夹克口袋和钱包或背包，然后可能看看沙发垫下，等等？

`$PATH` 变量是告诉计算机只在可执行程序可能存在的位置查找的一种方式。唯一的替代方案是让操作系统搜索 *每一个目录*，这可能会花费几分钟甚至几个小时！你可以控制 `$PATH` 变量中目录的名称及其相对顺序，以便操作系统可以找到你需要的程序。

程序通常会被安装到 `/usr/local/bin`，所以我们可以尝试使用 `cp` 命令将我们的程序复制到那里。不幸的是，我在 Repl.it 上没有权限这样做：

```
> cp 01_hello/hello.py /usr/local/bin
cp: cannot create regular file '/usr/local/bin/hello.py': Permission denied
```

但是我可以在自己的笔记本电脑上这样做：

```
$ cp hello.py /usr/local/bin/
```

我可以验证程序已被找到：

```
$ which hello.py
/usr/local/bin/hello.py
```

现在我可以从计算机上的任何目录执行它：

```
$ hello.py
Hello, World!
```

### 1.6.1 修改你的 $PATH

通常，你可能会发现自己正在一台不允许你将程序安装到 `$PATH` 的计算机上工作，比如在 Repl.it 上。一个替代方案是修改你的 `$PATH`，使其包括一个你可以放置程序的目录。例如，我经常在我的主目录中创建一个 bin 目录，这通常可以用波浪号 (~) 来表示。

在大多数计算机上，`~/bin` 意味着“我的主目录中的 bin 目录。”也常见到 `$HOME/bin`，其中 `$HOME` 是你主目录的名称。以下是我如何在 Repl.it 机器上创建这个目录，将程序复制到其中，并将其添加到我的 `$PATH` 的方法：

```
$ mkdir ~/bin                      ①
$ cp 01_hello/hello.py ~/bin       ②
$ PATH=~/bin:$PATH                 ③
$ which hello.py                   ④
/home/runner/bin/hello.py
```

① 使用 mkdir（“创建目录”）命令创建 ~/bin。

② 使用 cp 命令将 01_hello/hello.py 程序复制到 ~/bin 目录。

③ 将 ~/bin 目录放在 $PATH 的第一位。

④ 使用 which 命令查找 hello.py 程序。如果前面的步骤成功了，操作系统现在应该能够在 $PATH 中列出的目录之一中找到程序。

现在，我可以在任何目录下，

```
$ pwd
/home/runner/tinypythonprojects
```

然后，我可以运行它：

```
$ hello.py
Hello, World!
```

尽管 shebang 和可执行内容可能看起来像很多工作，但回报是你可以创建一个 Python 程序，可以安装到你的电脑或任何其他人的电脑上，就像其他任何程序一样运行。

## 1.7 添加参数和帮助

在整本书中，我将使用弦图来可视化我们将要编写的程序的输入和输出。如果我们现在为我们的程序创建一个（如图 1.2 所示），那么将没有输入，输出将始终是“Hello, World!”

![](img/1-2.png)

图 1.2 表示我们的 hello.py 程序的弦图，该程序不接受任何输入并总是产生相同的输出

对于我们的程序总是说“Hello, World!”来说，这并不特别有趣。如果它能对其他事物说“Hello”，比如整个宇宙，那就更好了。我们可以通过以下方式更改代码来实现这一点：

```
print('Hello, Universe')
```

但这意味着我们每次想要让它问候不同的名字时，都必须更改代码。更好的做法是在不总是需要更改*程序本身*的情况下更改程序的行为。

我们可以通过找到我们想要更改的程序的部分（比如要问候的名字）并将该值作为*参数*提供给我们的程序来实现这一点。也就是说，我们希望我们的程序像这样工作：

```
$ ./hello.py Terra
Hello, Terra!
```

使用我们程序的人将如何知道如何这样做？*这是我们的程序的责任，提供帮助信息！* 大多数命令行程序会对 `-h` 和 `--help` 这样的参数做出响应，显示有关如何使用程序的有用信息。我们需要我们的程序打印出类似以下内容：

```
$ ./hello.py -h
usage: hello.py [-h] name

Say hello

:
  name        Name to greet      ①

:
  -h, --help  show this help message and exit
```

① 注意，name 被称为位置参数。

要做到这一点，我们可以使用 `argparse` 模块。模块是我们可以将它们带入我们程序的代码文件。我们还可以创建模块以与他人共享我们的代码。Python 中有数百到数千个模块可供使用，这也是为什么使用这种语言如此令人兴奋的原因之一。

`argparse` 模块将“解析”程序的“参数”。要使用它，按照以下方式更改你的程序。我建议你自己输入所有内容，不要复制粘贴。

```
#!/usr/bin/env python3                                      ①
# Purpose: Say hello                                        ②

import argparse                                             ③

parser = argparse.ArgumentParser(description='Say hello')   ④
parser.add_argument('name', help='Name to greet')           ⑤
args = parser.parse_args()                                  ⑥
print('Hello, ' + args.name + '!')                          ⑦
```

① 命令行告诉操作系统使用哪个程序来执行此程序。

② 这条注释记录了程序的目的。

③ 我们必须导入 argparse 模块才能使用它。

④ 解析器将确定所有参数。描述将显示在帮助信息中。

⑤ 我们需要告诉解析器预期一个将成为我们问候对象的名称。

⑥ 我们要求解析器解析程序的任何参数。

⑦ 我们使用 args.name 的值打印问候语。

图 1.3 显示了我们现在程序的字符串图。

现在你尝试像以前一样运行程序时，会触发一个错误和一个“用法”语句（注意“用法”是输出的第一个单词）：

```
$ ./hello.py                                                   ①
usage: hello.py [-h] name                                      ②
hello.py: error: the following arguments are required: name    ③
```

① 我们不带参数运行程序，但现在程序期望一个单独的参数（一个“名称”）。

② 由于程序没有获取到预期的参数，它停止并打印一个“用法”信息，让用户知道如何正确调用程序。

③ 错误信息告诉用户他们没有提供名为“名称”的必需参数。

![图片 1-3](img/1-3.png)

图 1.3 现在我们的字符串图显示程序可以接受一个参数并根据该值生成消息。

我们已经更改了程序，使其需要名称才能运行。这很酷！让我们给它一个问候的名称：

```
$ ./hello.py Universe
Hello, Universe!
```

尝试使用`-h`和`--help`参数运行你的程序，并验证你是否看到了帮助信息。

程序现在工作得很好，并且有很好的文档，这都是因为我们添加了那些使用`argparse`的几行代码。这是一个很大的改进。

## 1.8 使参数可选

假设我们想像以前一样不带参数运行程序，并让它打印“Hello, World!”我们可以通过将参数名称更改为`--name`来使`name`参数可选：

```
#!/usr/bin/env python3
# Purpose: Say hello

import argparse

parser = argparse.ArgumentParser(description='Say hello')
parser.add_argument('-n', '--name', metavar='name',           ①
                    default='World', help='Name to greet')
args = parser.parse_args()
print('Hello, ' + args.name + '!')
```

① 对这个程序唯一的更改是添加了-n 和--name 作为“短”和“长”选项名称。我们还指明了一个默认值。“metavar”将在用法中显示，以描述参数。

现在我们可以像以前一样运行它：

```
$ ./hello.py
Hello, World!
```

或者我们可以使用`--name`选项：

```
$ ./hello.py --name Terra
Hello, Terra!
```

并且我们的帮助信息已经更改：

```
$ ./hello.py -h
usage: hello.py [-h] [-n NAME]

Say hello

optional arguments:
  -h, --help            show this help message and exit
  -n name, --name name  Name to greet                     ①
```

① 现在参数是可选的，不再是位置参数。提供短名和长名以方便输入选项是很常见的。这里出现“name”的 metavar 值来描述值应该是什么。

图 1.4 显示了一个描述我们程序的字符串图。

![图片 1-4](img/1-4.png)

图 1.4 现在`name`参数是可选的。程序将问候一个给定的名称，或者当它缺失时将使用默认值。

现在程序非常灵活，在没有参数运行时问候默认值，或者允许我们向其他东西说“嗨”。记住，以连字符开头的参数是*可选的*，因此可以省略，并且可能有默认值。不以连字符开头的参数是*位置的*，通常需要，因此没有默认值。

表 1.1 两种命令行参数

| 类型 | 示例 | 必需 | 默认 |
| --- | --- | --- | --- |
| 位置 | `name` | 是 | 否 |
| 可选 | `-n`（短），`--name`（长） | 否 | 是 |

## 1.9 运行我们的测试

让我们再次运行我们的测试，看看我们做得怎么样：

```
$ make test
pytest -xv test.py
============================= test session starts ==============================
...
collected 5 items

test.py::test_exists PASSED                                              [ 20%]
test.py::test_runnable PASSED                                            [ 40%]
test.py::test_executable PASSED                                          [ 60%]
test.py::test_usage PASSED                                               [ 80%]
test.py::test_input PASSED                                               [100%]

============================== 5 passed in 0.38s ===============================
```

哇，我们通过了所有的测试！我每次看到我的程序通过所有测试都会感到兴奋，即使是我自己写的测试。在我们之前，使用和输入测试都失败了。添加 `argparse` 代码修复了这两个问题，因为它允许我们的程序在运行时接受参数，并且它还会创建有关如何运行我们的程序的文档。

## 1.10 添加 main() 函数

我们的程序现在工作得很好，但它还没有达到社区的标准和期望。例如，对于计算机程序来说，非常常见的是从名为 `main()` 的地方开始——不仅限于用 Python 编写的程序。大多数 Python 程序定义了一个名为 `main()` 的函数，并且在代码的末尾调用 `main()` 函数是一个惯例，如下所示：

```
#!/usr/bin/env python3
# Purpose: Say hello

import argparse

def main():                                                     ①
    parser = argparse.ArgumentParser(description='Say hello')
    parser.add_argument('-n', '--name', metavar='name',
                        default='World', help='Name to greet')
    args = parser.parse_args()
    print('Hello, ' + args.name + '!')

if __name__ == '__main__':                                      ②
    main()                                                      ③
```

① def 定义了一个函数，在这个例子中命名为 main()。空括号表示这个函数不接受任何参数。

② 每个 Python 程序或模块都有一个名称，可以通过变量 __name__ 访问。当程序正在执行时，__name__ 被设置为 “__main__”。1

③ 如果这是真的，调用 main() 函数。

随着我们的程序变得越来越长，我们将开始创建更多的函数。Python 程序员以不同的方式处理这个问题，但在这本书中，我将始终创建和执行一个 `main()` 函数以保持一致性。一开始，我们总是将程序的主体部分放在 `main()` 函数中。

## 1.11 添加 get_args() 函数

从个人喜好来说，我喜欢将所有的 `argparse` 代码放在一个单独的地方，我总是称之为 `get_args()`。获取和验证参数在我的脑海中是一个概念，所以它应该单独存在。对于某些程序，这个函数可能会变得相当长。

我总是将 `get_args()` 放在第一个函数中，这样我可以在阅读源代码时立即看到它。我通常将 `main()` 放在它之后。当然，你可以按照你喜欢的任何方式来组织你的程序。

现在程序看起来是这样的：

```
#!/usr/bin/env python3
# Purpose: Say hello

import argparse

def get_args():                                                 ①
    parser = argparse.ArgumentParser(description='Say hello')
    parser.add_argument('-n', '--name', metavar='name',
                        default='World', help='Name to greet')
    return parser.parse_args()                                  ②

def main():                                                     ③
    args = get_args()                                           ④
    print('Hello, ' + args.name + '!')

if __name__ == '__main__':
    main()
```

① get_args() 函数专门用于获取参数。现在所有的 argparse 代码都放在这里。

② 我们需要调用 return 来将解析参数的结果发送回 main() 函数。

③ main() 函数现在要短得多。

④ 调用 get_args() 函数来获取解析后的参数。如果参数有问题或用户请求 --help，程序将不会到达这一点，因为 argparse 将导致它退出。如果我们的程序真的做到了这一点，那么...

程序的工作方式没有任何改变。我们只是组织代码，将想法分组在一起——处理 `argparse` 的代码现在位于 `get_args()` 函数中，其余的代码位于 `main()` 中。为了确保一切正常，去运行测试套件吧！

### 1.11.1 检查样式和错误

| ![图片 1](img/1-unnumb-4.png) | 我们的项目现在运行得非常好。我们可以使用像 Flake8 和 Pylint 这样的工具来检查我们的程序是否存在问题。这些工具被称为*linters*，它们的工作是建议改进程序的方法。如果您还没有安装它们，现在可以使用`pip`模块来安装： |
| --- | --- |

```
$ python3 -m pip install flake8 pylint
```

Flake8 程序要求我在每个函数`def`定义之间放置两个空白行：

```
$ flake8 hello.py
hello.py:6:1: E302 expected 2 blank lines, found 1
hello.py:12:1: E302 expected 2 blank lines, found 1
hello.py:16:1: E305 expected 2 blank lines after class or function definition, found 1
```

Pylint 表示函数缺少文档（“docstrings”）：

```
$ pylint hello.py
************* Module hello
hello.py:1:0: C0114: Missing module docstring (missing-module-docstring)
hello.py:6:0: C0116: Missing function or method docstring (missing-function-docstring)
hello.py:12:0: C0116: Missing function or method docstring (missing-function-docstring)

---------------------------------------------------------------------
Your code has been rated at 7.00/10 (previous run: -10.00/10, +17.00)
```

*docstring*是一个出现在函数`def`之后的字符串。对于函数，通常会有几行文档，因此程序员经常使用 Python 的三重引号（单引号或双引号）来创建多行字符串。以下是我添加文档字符串后的程序的样子。我还使用了 YAPF 来格式化程序并修复间距问题，但您也可以使用 Black 或其他您喜欢的工具。

```
#!/usr/bin/env python3
"""                                                ①
Author:  Ken Youens-Clark <kyclark@gmail.com>
Purpose: Say hello
"""

import argparse

# --------------------------------------------     ②
def get_args():
    """Get the command-line arguments"""           ③

    parser = argparse.ArgumentParser(description='Say hello')
    parser.add_argument('-n', '--name', default='World', help='Name to greet')
    return parser.parse_args()

# --------------------------------------------------
def main():
    """Make a jazz noise here"""                   ④

    args = get_args()
    print('Hello, ' + args.name + '!')

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① 整个程序的三重引号，多行文档字符串。在 shebang 之后写一个长的文档字符串来记录函数的整体目的是常见的做法。我喜欢包括至少我的名字、电子邮件地址和脚本的用途，这样任何未来使用这个程序的人都会知道是谁编写的，如果他们有问题如何与我联系，以及程序应该做什么。

② 一个大的水平“行”注释，帮助我找到函数。如果您不喜欢这些，可以省略。

③ `get_args()`函数的文档字符串。我喜欢即使是单行注释也使用三重引号，因为它们帮助我更好地看到文档字符串。

④ `main()`函数只是程序开始的地方，所以在文档字符串中没有什么好说的。我认为总是放“在这里制造爵士乐声音”是（至少有一点）有趣的，但您可以放任何您喜欢的东西。

要了解如何在命令行上使用 YAPF 或 Black，运行它们时使用`-h`或`--help`标志并阅读文档。如果您使用的是 VS Code 或 PyCharm 这样的 IDE，或者如果您使用的是 Repl.it 界面，都有命令可以重新格式化您的代码。

## 1.12 测试 hello.py

我们对我们的程序做了很多修改--我们确定它仍然可以正确运行吗？让我们再次运行我们的测试。

这是你将实际做数百次的事情，所以我创建了一个你可能喜欢的快捷方式。在每一个目录中，您都会找到一个名为 Makefile 的文件，看起来像这样：

```
$ cat Makefile
.PHONY: test

test:
    pytest -xv test.py
```

如果您在计算机上安装了`make`程序，您可以在 01_hello 目录中运行`make test`。`make`程序将在您当前的工作目录中查找 Makefile，然后查找名为`test`的配方。在那里，它会找到运行`test`目标的命令是`pytest -xv test.py`，因此它会为您运行该命令。

```
$ make test
pytest -xv test.py
============================= test session starts ==============================
...
collected 5 items

test.py::test_exists PASSED                                              [ 20%]
test.py::test_runnable PASSED                                            [ 40%]
test.py::test_executable PASSED                                          [ 60%]
test.py::test_usage PASSED                                               [ 80%]
test.py::test_input PASSED                                               [100%]

============================== 5 passed in 0.75s ===============================
```

如果您没有安装 `make`，您可能想安装它并了解 Makefiles 如何用于执行复杂的命令集。如果您不想安装或使用 `make`，您始终可以自己运行 `pytest -xv test.py`。它们都完成相同的任务。

重要的点是，我们能够使用我们的测试来验证我们的程序仍然完全按照预期执行。当您编写程序时，您可能想要尝试不同的解决方案。测试让您有自由重写程序（也称为“重构您的代码”）并知道它仍然有效。

## 1.13 使用 new.py 开始新程序

| `argparse` 模块是一个标准模块，总是与 Python 一起安装。它被广泛使用，因为它可以为我们节省大量解析和验证程序参数的时间。您将在本书的每个程序中使用 `argparse`，您将学习如何使用它将文本转换为数字、验证和打开文件以及更多。有如此多的选项，我创建了一个名为 new.py 的 Python 程序，它将帮助您开始编写使用 `argparse` 的新 Python 程序。 | ![图片](img/1-unnumb-5.png) |
| --- | --- |

我已经将这个新的 new.py 程序放入了 GitHub 仓库的 bin 目录中。我建议您在编写每个新程序时都使用它。例如，您可以使用 new.py 创建 hello.py 的新版本。前往您的仓库顶层并运行以下命令：

```
$ bin/new.py 01_hello/hello.py
"01_hello/hello.py" exists.  Overwrite? [yN] n
Will not overwrite. Bye!
```

new.py 程序不会覆盖现有文件，除非您告诉它这样做，因此您可以使用它而不用担心可能会擦除您的工作。尝试使用它创建一个具有不同名称的程序：

```
$ bin/new.py 01_hello/hello2.py
Done, see new script "01_hello/hello2.py."
```

现在尝试执行该程序：

```
$ 01_hello/hello2.py
usage: hello2.py [-h] [-a str] [-i int] [-f FILE] [-o] str
hello2.py: error: the following arguments are required: str
```

让我们看看新程序的源代码：

```
#!/usr/bin/env python3                                    ①
"""                                                       ②
Author : Ken Youens-Clark <kyclark@gmail.com>
Date   : 2020-02-28
Purpose: Rock the Casbah
"""

import argparse                                           ③
import os
import sys

# --------------------------------------------------
def get_args():                                           ④
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Rock the Casbah',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('positional',                     ⑤
                        metavar='str',
                        help='A positional argument')

    parser.add_argument('-a',                             ⑥
                        '--arg',
                        help='A named string argument',
                        metavar='str',
                        type=str,
                        default='')

    parser.add_argument('-i',                             ⑦
                        '--int',
                        help='A named integer argument',
                        metavar='int',
                        type=int,
                        default=0)

    parser.add_argument('-f',                             ⑧
                        '--file',
                        help='A readable file',
                        metavar='FILE',
                        type=argparse.FileType('r'),
                        default=None)

    parser.add_argument('-o',                             ⑨
                        '--on',
                        help='A boolean flag',
                        action='store_true')

    return parser.parse_args()                            ⑩

# --------------------------------------------------
def main():                                               ⑪
    """Make a jazz noise here"""

    args = get_args()                                     ⑫
    str_arg = args.arg                                    ⑬
    int_arg = args.int
    file_arg = args.file
    flag_arg = args.on
    pos_arg = args.positional

    print(f'str_arg = "{str_arg}"')
    print(f'int_arg = "{int_arg}"')
    print('file_arg = "{}"'.format(file_arg.name if file_arg else ''))
    print(f'flag_arg = "{flag_arg}"')
    print(f'positional = "{pos_arg}"')

# --------------------------------------------------
if __name__ == '__main__':                               ⑭
    main()                                               ⑮
```

① 应该使用 env 程序来查找 python3 程序的 shebang 行。

② 这个文档字符串是针对整个程序的。

③ 这些行导入了程序需要的各种模块。

④ get_args() 函数负责解析和验证参数。

⑤ 定义一个“位置”参数，就像我们 hello.py 的第一个版本中具有名称参数的那样。

⑥ 定义一个“可选”参数，就像我们改为使用 --name 选项时一样。

⑦ 定义一个可选参数，该参数必须是整数值。

⑧ 定义一个可选参数，该参数必须是文件。

⑨ 定义一个“标志”选项，当存在时为“开启”，当不存在时为“关闭”。您将在后面了解更多关于这些内容。

⑩ 将解析后的参数返回给主函数（main()）。如果有任何问题，比如如果 --int 的值是文本而不是像 42 这样的数字，argparse 将打印错误消息和“用法”信息给用户。

⑪ 定义主函数（main()），程序从这里开始。

⑫ 我们的主函数（main()）将始终做的第一件事是调用 get_args() 来获取参数。

⑬ 每个参数的值都可以通过参数的长名称访问。不需要同时具有短名称和长名称，但这很常见，并且往往会使您的程序更易于阅读。

⑭ 当程序正在执行时，__name__ 的值将等于文本“__main__”。

⑮ 如果条件为真，则调用 main()函数。

此程序将接受以下参数：

+   一个单一的`str`类型的定位参数。*定位*意味着它没有前缀来命名它，但因为它相对于命令名的位置而有意义。

+   一个自动的`-h`或`--help`标志，这将导致`argparse`打印用法。

+   一个名为`-a`或`--arg`的字符串选项。

+   一个名为`-i`或`--int`的命名选项参数。

+   一个名为`-f`或`--file`的文件选项。

+   一个名为`-o`或`--on`的布尔（开/关）标志。

看看前面的列表，你可以看到 new.py 为您做了以下事情：

+   创建了一个名为 hello2.py 的新 Python 程序

+   使用模板生成一个包含文档字符串、一个用于启动程序的`main()`函数、一个用于解析和记录各种类型的参数的`get_args()`函数以及用于在`main()`函数中启动程序运行的代码的完整工作程序。

+   使新程序可执行，以便可以像`./hello2.py`一样运行。

结果是一个您可以立即执行并生成如何运行该程序的文档的程序。在您使用 new.py 创建新程序后，您应该使用您的编辑器打开它，并修改参数名称和类型以适应您程序的需求。例如，在第二章中，您将能够删除除了位置参数之外的所有内容，您应该将`'positional'`重命名为类似`'word'`的东西（因为该参数将是一个单词）。

注意，您可以通过在您的家目录中创建一个名为.new.py（注意前面的点！）的文件来控制 new.py 使用的“名称”和“电子邮件”值。以下是我的示例：

```
$ cat ~/.new.py
name=Ken Youens-Clark
email=kyclark@gmail.com
```

## 1.14 使用 template.py 作为 new.py 的替代方案

如果您不想使用 new.py，我已经包含了前面程序的样本作为 template/template.py，您可以复制它。例如，在第二章中，您将需要创建程序 02_crowsnest/crowsnest.py。

您可以从存储库的顶层使用 new.py 来做这件事：

```
$ bin/new.py 02_crowsnest/crowsnest.py
```

或者，您可以使用`cp`（复制）命令将模板复制到您的新的程序中：

```
$ cp template/template.py 02_crowsnest/crowsnest.py
```

主要观点是您不必每次都从头开始编写每个程序。我认为从一个完整且可工作的程序开始并对其进行修改要容易得多。

注意：您可以将 new.py 复制到您的~/bin 目录中。然后您可以从任何目录使用它来创建新的程序。

一定要浏览附录——它包含了许多使用`argparse`的程序示例。您可以将这些示例中的许多复制过来以帮助您完成练习。

## 摘要

+   Python 程序是存储在文件中的纯文本。您需要`python3`程序来解释和执行程序文件。

+   您可以将程序设置为可执行，并将其复制到您的`$PATH`中的某个位置，这样您就可以像运行计算机上的任何其他程序一样运行它。请确保设置 shebang 以使用`env`来找到正确的`python3`。

+   `argparse` 模块将帮助您记录和解析程序的所有参数。您可以验证参数的类型和数量，这些参数可以是位置参数、可选参数或标志。用法将自动生成。

+   我们将使用 `pytest` 程序运行每个练习的 test.py 程序。`make test` 快捷键将执行 `pytest -xv test.py`，或者您可以直接运行此命令。

+   您应该经常运行测试以确保一切正常工作。

+   代码格式化工具如 YAPF 和 Black 将自动将您的代码格式化为社区标准，使其更易于阅读和调试。

+   代码检查工具如 Pylint 和 Flake8 可以帮助您纠正程序性和风格问题。

+   您可以使用 new.py 程序生成使用 `argparse` 的新 Python 程序。

* * *

1 请参阅 Python 对 `main` 的文档以获取更多信息：[`docs.python.org/3/library/__main__.html`](https://docs.python.org/3/library/__main__.html)。
