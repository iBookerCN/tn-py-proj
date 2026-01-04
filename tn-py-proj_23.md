# 22 井字棋重制：带有类型提示的交互式版本

| 在这个最后一个练习中，我们将回顾上一章的井字棋游戏。那个版本通过接受一个初始 `--board` 并在 `--player` 和 `--cell` 存在有效选项时修改它来玩一局游戏。它打印了一个板和获胜者（如果有的话）。我们将扩展这些想法到一个版本，它将始终从一个空板开始，并玩尽可能多的回合来完成游戏，以获胜或平局结束。 | ![](img/22-unnumb-1.png)  |
| --- | --- |

这个程序将与其他本书中的所有程序不同，因为它不接受任何命令行参数。游戏将始终从一个空白的“板”开始，并以 X 玩家为先手。它将使用 `input()` 函数交互式地询问每个玩家（X 和 O），请求移动。任何无效的移动，如选择已占用的或不存在单元格，都将被拒绝。在每个回合结束时，游戏将决定停止，如果它确定有胜利或平局。

在本章中，你将

+   使用并跳出无限循环

+   为你的代码添加类型提示

+   探索元组、命名元组和类型化字典

+   使用 `mypy` 分析代码中的错误，特别是类型误用

## 22.1 编写 itictactoe.py

这是我不会提供集成测试的一个程序。程序不接收任何参数，我无法轻松编写与程序动态交互的测试。这也使得展示字符串图变得困难，因为程序输出的结果将取决于你的操作。尽管如此，图 22.1 是你可以如何思考程序从没有输入开始，然后循环直到确定某个结果或玩家退出的大致情况。

![](img/22-1.png)

图 22.1 这个版本的井字棋不接受任何参数，将在无限循环中玩，直到得出结论，如胜利、平局或弃权。

我鼓励你首先运行 solution1.py 程序，玩几轮游戏。你可能会注意到的第一件事是程序清除了屏幕上的所有文本，并显示了一个空板，以及 X 玩家的移动提示。我会输入 `1` 并按 Enter：

```
-------------
| 1 | 2 | 3 |
-------------
| 4 | 5 | 6 |
-------------
| 7 | 8 | 9 |
-------------
Player X, what is your move? [q to quit]: 1
```

然后你会看到单元格 `1` 现在已被 X 占用，玩家已切换到 O：

```
-------------
| X | 2 | 3 |
-------------
| 4 | 5 | 6 |
-------------
| 7 | 8 | 9 |
-------------
Player O, what is your move? [q to quit]:
```

如果我再次选择 `1`，我会被告知该单元格已被占用：

```
-------------
| X | 2 | 3 |
-------------
| 4 | 5 | 6 |
-------------
| 7 | 8 | 9 |
-------------
Cell “1” already taken
Player O, what is your move? [q to quit]:
```

注意，玩家仍然是 O，因为之前的操作无效。如果输入的值无法转换为整数，也会发生相同的情况：

```
-------------
| X | 2 | 3 |
-------------
| 4 | 5 | 6 |
-------------
| 7 | 8 | 9 |
-------------
Invalid cell “biscuit”, please use 1-9
Player O, what is your move? [q to quit]:
```

或者如果输入的整数超出了范围：

```
-------------
| X | 2 | 3 |
-------------
| 4 | 5 | 6 |
-------------
| 7 | 8 | 9 |
-------------
Invalid cell “10”, please use 1-9
Player O, what is your move? [q to quit]:
```

你应该能够重用第二十一章版本游戏中的一些想法来验证用户输入。

如果我把游戏玩到一方连赢三行，它会打印获胜的板并宣布胜利者：

```
-------------
| X | O | 3 |
-------------
| 4 | X | 6 |
-------------
| 7 | O | X |
-------------
X has won!
```

### 22.1.1 元组讨论

在这个版本中，我们将编写一个交互式游戏，它总是从一个空白的网格开始，并玩尽可能多的回合，以达到一个有赢或平局的结论。上一轮游戏中“状态”的概念仅限于棋盘——哪些玩家在哪些单元格。这个版本要求我们在游戏状态中跟踪更多变量：

+   棋盘的单元格，例如`..XO..X.O`

+   当前玩家，即`X`或`O`

+   任何错误，例如玩家输入一个已被占用或不存在或无法转换为数字的单元格

+   用户是否希望提前退出游戏

+   不论游戏是否平局，这种情况发生在网格的所有单元格都被占用，但没有赢家

+   如果有的话，赢家，这样我们知道游戏何时结束

你不需要按照我写的方式编写你的程序，但你仍然可能发现自己需要跟踪许多项目。`dict`是一个自然的数据结构，但我想要介绍一个新的数据结构，称为“命名元组”，因为它与 Python 的类型提示配合得很好，这将在我的解决方案中占重要地位。

在练习中我们已经遇到了元组。它们在正则表达式中包含捕获括号时被返回，例如在第十四章和第十七章；当使用`zip`组合两个列表时，例如在第十九章；或者当使用`enumerate()`从`list`中获取索引值和元素时。`tuple`是一个不可变的`list`，我们将探讨这种不可变性如何防止我们在程序中引入微妙的错误。

你在值之间放置逗号时创建`tuple`：

```
>>> cell, player
(1, 'X')
```

通常在它们周围加上括号以使其更明确：

```
>>> (cell, player)
(1, 'X')
```

我们可以将其分配给一个名为`state`的变量：

```
>>> state = (cell, player)
>>> type(state)
<class 'tuple'>
```

我们使用`list`索引值来索引`tuple`：

```
>>> state[0]
1
>>> state[1]
'X'
```

与`list`不同，我们无法更改`tuple`内的任何值：

```
>>> state[1] = 'O'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'tuple' object does not support item assignment
```

记住第一个位置是`cell`，第二个位置是`player`会有些不方便，当我们添加所有其他字段时，情况会变得更糟。我们可以切换到使用`dict`，这样我们就可以使用字符串来访问`state`的值，但字典是可变的，而且很容易拼写键名错误。

### 22.1.2 命名元组

将不可变的`tuple`与命名字段结合起来会很方便，这正是`namedtuple()`函数所提供的。首先，你必须从`collections`模块导入它：

```
>>> from collections import namedtuple
```

`namedtuple()`函数允许我们描述一个用于值的新的`class`。假设我们想要创建一个描述`State`概念的`class`。一个`class`是一组变量、数据和函数的组合，可以一起用来表示某个概念。例如，Python 语言本身就有`str`类，它表示可以包含在具有某些`len`（长度）的变量中的字符序列的概念，并且可以使用`str.upper()`将其转换为大写，可以使用`for`循环迭代，等等。所有这些概念都被组合到`str`类中，我们使用`help(str)`在 REPL 中读取该类的文档。

类名是我们传递给`namedtuple()`的第一个参数，第二个参数是类中字段名称的`list`。将类名首字母大写是一种常见的做法：

```
>>> State = namedtuple('State', ['cell', 'player'])
```

我们刚刚创建了一个名为`State`的新`type`！

```
>>> type(State)
<class 'type'>
```

正如有一个名为`list()`的函数来创建`list`类型一样，我们现在可以使用`State()`函数来创建一个具有两个命名字段`cell`和`player`的`State`类型的命名元组：

```
>>> state = State(1, 'X')
>>> type(state)
<class '__main__.State'>
```

我们仍然可以使用索引值来访问字段，就像任何`list`或`tuple`一样：

```
>>> state[0]
1
>>> state[1]
'X'
```

但我们也可以使用它们的名称，这要优雅得多。注意，末尾没有括号，因为我们是在访问一个字段，而不是调用一个方法：

```
>>> state.cell
1
>>> state.player
'X'
```

因为`state`是一个元组，所以我们一旦创建了它的值，就不能再修改它：

```
>>> state.cell = 1
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: can't set attribute
```

这实际上在许多情况下是**好的**。一旦程序开始运行，更改数据值通常是非常危险的。当你想要一个不能意外修改的列表或字典样式的结构时，你应该使用元组或命名元组。

然而，这里有一个问题，那就是没有任何东西可以阻止我们用一个**乱序**且**类型错误**的`state`字段实例化——`cell`应该是`int`类型，而`player`应该是`str`类型！

```
>>> state2 = State('O', 2)
>>> state2
State(cell='O', player=2)
```

为了避免这种情况，你可以使用字段名称，这样它们的顺序就不再重要了：

```
>>> state2 = State(player='O', cell=2)
>>> state2
State(cell=2, player='O')
```

现在你有一个看起来像`dict`但具有`tuple`不可变性的数据结构！

### 22.1.3 添加类型提示

尽管如此，我们仍然有一个大问题，那就是没有任何东西可以阻止我们将一个`str`赋值给`cell`，而`cell`应该是一个`int`，反之亦然，对于`int`和`player`：

```
>>> state3 = State(player=3, cell='X')
>>> state3
State(cell='X', player=3)
```

从 Python 3.6 开始，`typing`模块允许你添加**类型提示**来描述变量的数据类型。你应该阅读 PEP 484（www.python.org/dev/peps/pep-0484/）以获取更多信息，但基本思想是我们可以使用这个模块来描述变量的适当类型和函数的类型签名。

我打算通过使用`typing`模块中的`NamedTuple`类作为基类来改进我们的`State`类。首先，我们需要从`typing`模块中导入我们将需要的类，例如`NamedTuple`、`List`和`Optional`，其中`Optional`描述了一种可以是`None`或像`str`这样的其他类的类型：

```
from typing import List, NamedTuple, Optional
```

现在，我们可以指定一个具有命名字段、类型甚至默认值的 `State` 类来表示游戏的初始状态，其中棋盘为空（所有点）且玩家 X 先走。注意，我决定将 `board` 存储为一个字符 `list` 而不是字符串：

```
class State(NamedTuple):
    board: List[str] = list('.' * 9)
    player: str = 'X'
    quit: bool = False
    draw: bool = False
    error: Optional[str] = None
    winner: Optional[str] = None
```

我们可以使用 `State()` 函数来创建一个设置为初始状态的新的值：

```
>>> state = State()
>>> state.board
['.', '.', '.', '.', '.', '.', '.', '.', '.']
>>> state.player
'X'
```

你可以通过提供字段名和值来覆盖任何默认值。例如，我们可以通过指定 `player='O'` 来以玩家 `O` 开始游戏。任何我们没有指定的字段将使用默认值：

```
>>> state = State(player='O')
>>> state.board
['.', '.', '.', '.', '.', '.', '.', '.', '.']
>>> state.player
'O'
```

如果我们拼写字段名错误，比如将 `playre` 而不是 `player`，我们会得到一个异常：

```
>>> state = State(playre='O')
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: __new__() got an unexpected keyword argument 'playre'
```

### 22.1.4 使用 Mypy 进行类型验证

虽然上述内容都很不错，但 *Python 不会在赋值错误时生成运行时错误*。例如，我可以将 `quit` 赋值为字符串 `'True'` 而不是布尔值 `True`，而什么都不会发生：

```
>>> state = State(quit='True')
>>> state.quit
'True'
```

类型提示的好处来自于使用像 Mypy 这样的程序来检查我们的代码。让我们将所有这些代码放入一个名为 typehints.py 的小程序中，存放在仓库里：

```
#!/usr/bin/env python3
""" Demonstrating type hints """

from typing import List, NamedTuple, Optional

class State(NamedTuple):
    board: List[str] = list('.' * 9)
    player: str = 'X'
    quit: bool = False            ①
    draw: bool = False
    error: Optional[str] = None
    winner: Optional[str] = None

state = State(quit='False')       ②

print(state)
```

① `quit` 被定义为布尔类型，这意味着它只能允许 True 和 False 的值。

② 我们正在将字符串值 'True' 而不是布尔值 True 赋值给，这可能会是一个容易犯的错误，尤其是在一个非常大的程序中。我们希望知道这种错误会被捕获！

程序将 *无错误地执行*：

```
$ ./typehints.py
State(board=['.', '.', '.', '.', '.', '.', '.', '.', '.'], player='X', \
quit='False', draw=False, error=None, winner=None)
```

但 Mypy 程序会报告我们的错误：

```
$ mypy typehints.py
typehints.py:16: error: Argument "quit" to "State" has incompatible type "str"; expected "bool"
Found 1 error in 1 file (checked 1 source file)
```

如果我像这样纠正程序，

```
#!/usr/bin/env python3
""" Demonstrating type hints """

from typing import List, NamedTuple, Optional

class State(NamedTuple):
    board: List[str] = list('.' * 9)
    player: str = 'X'
    quit: bool = False              ①
    draw: bool = False
    error: Optional[str] = None
    winner: Optional[str] = None

state = State(quit=True)            ②

print(state)
```

① 再次，`quit` 是一个布尔值。

② 我们必须分配一个实际的布尔值才能通过 Mypy 的检查。

现在 Mypy 会满意：

```
$ mypy typehints2.py
Success: no issues found in 1 source file
```

### 22.1.5 更新不可变结构

如果使用 `NamedTuples` 的一个优点是它们的不可变性，我们将如何跟踪程序中的更改？考虑我们的初始状态是一个空网格，玩家 X 先走：

```
>>> state = State()
```

假设 X 取了第 1 个格子，因此我们需要将 `board` 改为 `X........`，并将 `player` 改为 `O`。我们不能直接修改 `state`：

```
>>> state.board=list('X.........')
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: can't set attribute
```

我们可以使用 `State()` 函数来创建一个新的值来覆盖现有的 `state`。也就是说，由于我们无法更改 `state` 变量内部的任何内容，我们可以改为将 `state` 指向一个全新的值。我们在第八章的第二种解决方案中就是这样做的，因为我们需要更改一个 `str` 值，因为它们在 Python 中也是不可变的。

要做到这一点，我们可以复制所有未更改的当前值，并将它们与更改的值结合起来：

```
>>> state = State(board=list('X.........'), player='O', quit=state.quit, \
    draw=state.draw, error=state.error, winner=state.winner)
```

然而，`namedtuple._replace()` 方法提供了一个更简单的方式来做到这一点。只有我们提供的值会被改变，结果是一个新的 `State`：

```
>>> state = state._replace(board=list('X.........'), player='O')
```

我们用 `state._replace()` 的返回值覆盖 `state` 变量，就像我们反复用新值覆盖字符串变量一样：

```
>>> state
State(board=['X', '.', '.', '.', '.', '.', '.', '.', '.', '.'], player='O', \
      quit=False, draw=False, error=None, winner=None)
```

这比列出所有字段要方便得多——我们只需要指定已更改的字段。我们还防止意外修改其他任何字段，同样也防止忘记或拼写字段错误，或者将它们设置为错误的类型。

### 22.1.6 在函数定义中添加类型提示

现在，让我们看看我们如何可以在函数定义中添加类型提示。例如，我们可以修改我们的 `format_board()` 函数，通过添加 `board:` `List[str]` 来指示它接受一个名为 `board` 的参数，该参数是一个字符串值的列表。此外，该函数返回一个 `str` 值，因此我们可以在 `def` 后的冒号后添加 `->` `str` 来表示这一点，如图 22.2 所示。

![图片](img/22-2.png)

图 22.2 添加类型提示来描述参数和返回值的类型

`main()` 的注解表明返回 `None` 值，如图 22.3 所示。

![图片](img/22-3.png)

图 22.3 `main()` 函数不接受任何参数并返回 `None`。

真正令人兴奋的是，我们可以定义一个接受 `State` 类型值的函数，Mypy 将检查是否实际传递了这种类型的值（见图 22.4）。

![图片](img/22-4.png)

图 22.4 我们可以在类型提示中使用自定义类型。此函数接受并返回 `State` 类型的值。

尝试玩我的游戏版本，然后编写一个行为类似的自己的游戏。然后看看我是如何编写一个结合了数据不可变性和类型安全性的交互式解决方案的。

## 22.2 解决方案

这就是最后一个程序！我希望在前一章中编写的简单版本能给你一些想法，让你能够使这个程序工作。类型提示和单元测试也帮到了你吗？

```
#!/usr/bin/env python3
""" Interactive Tic-Tac-Toe using NamedTuple """

from typing import List, NamedTuple, Optional                                 ①

class State(NamedTuple):                                                      ②
    board: List[str] = list('.' * 9)
    player: str = 'X'
    quit: bool = False
    draw: bool = False
    error: Optional[str] = None
    winner: Optional[str] = None

# --------------------------------------------------
def main() -> None:
    """Make a jazz noise here"""

    state = State()                                                           ③

    while True:                                                               ④
        print("\033[H\033[J")                                                 ⑤
        print(format_board(state.board))                                      ⑥

        if state.error:                                                       ⑦
            print(state.error)
        elif state.winner:                                                    ⑧
            print(f'{state.winner} has won!')
            break

        state = get_move(state)                                               ⑨

        if state.quit:                                                        ⑩
            print('You lose, loser!')
            break
        elif state.draw:                                                      ⑪
            print("All right, we'll call it a draw.")
            break

# --------------------------------------------------
def get_move(state: State) -> State:                                          ⑫
    """Get the player's move"""

    player = state.player                                                     ⑬
    cell = input(f'Player {player}, what is your move? [q to quit]: ')        ⑭

    if cell == 'q':                                                           ⑮
        return state._replace(quit=True)                                      ⑯

    if not (cell.isdigit() and int(cell) in range(1, 10)):                    ⑰
        return state._replace(error=f'Invalid cell "{cell}", please use 1-9') ⑱

    cell_num = int(cell)                                                      ⑲
    if state.board[cell_num - 1] in 'XO':                                     ⑳
        return state._replace(error=f'Cell "{cell}" already taken')           ㉑

    board = state.board                                                       ㉒
    board[cell_num - 1] = player                                              ㉓
    return state._replace(board=board,                                        ㉔
                          player='O' if player == 'X' else 'X',
                          winner=find_winner(board),
                          draw='.' not in board,
                          error=None)

# --------------------------------------------------
def format_board(board: List[str]) -> str:                                   ㉕
    """Format the board"""

    cells = [str(i) if c == '.' else c for i, c in enumerate(board, 1)]
    bar = '-------------'
    cells_tmpl = '| {} | {} | {} |'
    return '\n'.join([
        bar,
        cells_tmpl.format(*cells[:3]), bar,
        cells_tmpl.format(*cells[3:6]), bar,
        cells_tmpl.format(*cells[6:]), bar
    ])

# --------------------------------------------------
def find_winner(board: List[str]) -> Optional[str]:                          ㉖
    """Return the winner"""

    winning = [[0, 1, 2], [3, 4, 5], [6, 7, 8], [0, 3, 6], [1, 4, 7],
               [2, 5, 8], [0, 4, 8], [2, 4, 6]]

    for player in ['X', 'O']:
        for i, j, k in winning:
            combo = [board[i], board[j], board[k]]
            if combo == [player, player, player]:
                return player

    return None

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① 从 `typing` 模块导入我们需要的类。

② 声明一个基于 `NamedTuple` 类的类。定义该类可以持有的字段名称、类型和默认值。

③ 将初始状态实例化为一个空网格，并将第一个玩家标记为 X。

④ 开始一个无限循环。当我们有理由停止时，我们可以退出循环。

⑤ 打印一个特殊序列，大多数终端都会将其解释为清除屏幕的命令。

⑥ 打印当前棋盘的状态。

⑦ 打印任何错误，例如用户没有选择有效的单元格。

⑧ 如果有胜者，宣布胜利者并退出循环。

⑨ 从玩家那里获取下一步行动。`get_move()` 函数接受一个 `State` 类型并返回一个。我们每次通过循环都会覆盖现有的状态变量。

⑩ 如果用户决定提前退出游戏，侮辱他们并退出循环。

⑪ 如果游戏达到了僵局，所有单元格都被占用但没有胜者，宣布平局并退出循环。

⑫ 定义一个 `get_move()` 函数，它接受并返回一个 `State` 类型。

⑬ 从状态中复制玩家，因为我们将在函数体中多次引用它。

⑭ 使用 input() 函数询问玩家他们的下一步移动。告诉他们如何提前退出游戏，这样他们就不必使用 Ctrl-C 来中断程序。

⑮ 首先检查用户是否想要退出。

⑯ 如果是，将状态中的退出值替换为 True 并返回新状态。注意状态中的其他值没有修改。

⑰ 检查用户输入的值是否可以使用 str.isdigit() 转换为数字，以及该值的整数版本是否在有效范围内。

⑱ 如果不是，则返回一个带有错误的更新后的状态。注意当前状态和玩家保持不变，以便相同的玩家可以在相同的棋盘上重试，直到他们提供有效的输入。

⑲ 在我们验证单元格是一个有效的整数值之后，将其转换为整数。

⑳ 检查指示的单元格是否开放。

㉑ 如果不是，则返回一个带有错误的更新后的状态。同样，状态的其他部分没有改变，所以我们使用相同的玩家和状态重试这一轮。

㉒ 复制当前棋盘，因为我们需要修改它，而 state.board 是不可变的。

㉓ 使用单元格值来更新棋盘，以当前玩家为准。

㉔ 返回一个新状态值，包含新的棋盘值，当前玩家切换到另一玩家，以及是否有胜者或平局。

㉕ 与此函数的先前版本相比，唯一的更改是添加了类型提示。该函数接受一个字符串值列表（当前棋盘），并返回一个格式化的棋盘状态网格。

㉖ 这与之前的功能相同，但增加了类型提示。该函数接受一个字符串列表作为棋盘，并返回一个可选的字符串值，这意味着它也可以返回 None。

### 22.2.1 使用 TypedDict 的版本

Python 3.8 的新特性是 `TypedDict` 类，它看起来与 `NamedTuple` 非常相似。让我们看看使用这个作为基类如何改变我们的程序的一部分。一个关键的区别是，你（目前）不能为字段设置默认值：

```
#!/usr/bin/env python3
""" Interactive Tic-Tac-Toe using TypedDict """

from typing import List, Optional, TypedDict     ①

class State(TypedDict):                          ②
    board: str
    player: str
    quit: bool
    draw: bool
    error: Optional[str]
    winner: Optional[str]
```

① 导入 TypedDict 而不是 NamedTuple。

② 在 TypedDict 上建立基础状态。

当我们实例化一个新的 `state` 时，我们必须设置我们的初始值：

```
def main() -> None:
    """Make a jazz noise here"""

    state = State(board='.' * 9,
                  player='X',
                  quit=False,
                  draw=False,
                  error=None,
                  winner=None)
```

在语法上，我更喜欢使用 `state.board` 而不是 `state['board']` 的字典访问：

```
while True:
    print("\033[H\033[J")
    print(format_board(state['board']))

    if state['error']:
        print(state['error'])
    elif state['winner']:
        print(f"{state['winner']} has won!")
        break

    state = get_move(state)

    if state['quit']:
        print('You lose, loser!')
        break
    elif state['draw']:
        print('No winner.')
        break
```

除了访问字段带来的便利之外，我更喜欢 `NamedTuple` 的只读特性，而不是可变的 `TypedDict`。注意在 `get_move()` 函数中，我们可以改变 `state`：

```
def get_move(state: State) -> State:
    """Get the player's move"""

    player = state['player']
    cell = input(f'Player {player}, what is your move? [q to quit]: ')

    if cell == 'q':
        state['quit'] = True                                          ①
        return state

    if not (cell.isdigit() and int(cell) in range(1, 10)):
        state['error'] = f'Invalid cell "{cell}", please use 1-9'     ②
        return state

    cell_num = int(cell)
    if state['board'][cell_num - 1] in 'XO':
        state['error'] = f'Cell "{cell}" already taken'
        return state

    board = list(state['board'])
    board[cell_num - 1] = player

    return State(
        board=''.join(board),
        player='O' if player == 'X' else 'X',
        winner=find_winner(board),
        draw='.' not in board,
        error=None,
        quit=False,
    )
```

① 这里我们直接修改了 TypedDict，而 NamedTuple 版本使用 state._replace() 来返回一个全新的状态值。

② 另一个可以直接修改状态的地方。你可能更喜欢这种方法。

在我看来，`NamedTuple` 拥有更简洁的语法、默认值和不可变性，优于 `TypedDict` 版本，所以我更喜欢它。无论你选择哪个，我希望传达的更重要的教训是，我们应该尽量明确程序的“状态”以及何时以及如何改变它。

### 22.2.2 思考状态

| 程序状态的概念是程序可以记住变量随时间的变化。在前一章中，我们的程序接受一个给定的 `--board` 和 `--cell` 以及 `--player` 的可能值，这些值可能会改变棋盘。然后游戏打印出棋盘的表示。在本章的交互式版本中，棋盘始终是一个空网格，并且随着每一回合的变化而变化，我们将它建模为一个无限循环。 | ![图片](img/22-unnumb-2.png) |
| --- | --- |

在这类程序中，程序员通常会在程序顶部声明全局变量，这些变量在函数定义之外，以便在整个程序中全局可见。虽然很常见，但这并不是最佳实践，我建议你除非没有其他选择，否则永远不要使用全局变量。相反，我建议你坚持使用接受所有所需值并返回单一类型值的函数。我还建议你使用像类型化、命名元组这样的数据结构来表示程序状态，并且要非常小心地保护状态的变化。

## 22.3 进一步探索

+   加入更辛辣的侮辱性言语。也许可以引入莎士比亚风格的生成器？

+   编写一个版本，允许用户在不退出和重新启动程序的情况下开始新游戏。

+   编写其他游戏，如猜谜游戏。

## 摘要

+   类型提示允许你注释变量以及函数参数和返回值，并指定它们的类型。

+   Python 本身会在运行时忽略类型提示，但 Mypy 可以在运行代码之前使用类型提示来查找错误。

+   `NamedTuple` 的行为有点像字典和对象，但保留了元组的不可变性。

+   `NamedTuple` 和 `TypedDict` 都允许你创建一个具有定义字段和类型的全新类型，你可以将其用作自己函数的类型提示。

+   我们程序使用 `NamedTuple` 创建了一个复杂的数据结构来表示程序的状态。状态包括许多变量，例如当前棋盘、当前玩家、任何错误、获胜者等，每个变量都使用类型提示进行了描述。

虽然为交互式程序编写集成测试很困难，但我们仍然可以将程序分解成小的函数（例如 `format_board()` 或 `get_winner()`），为这些函数编写和运行单元测试。
