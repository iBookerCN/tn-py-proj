# 21 井字棋：探索状态

| 我最喜欢的电影之一是 1983 年上映的*《战争游戏》*，由马修·布罗德里克主演，他的角色大卫是一个喜欢破解从学校成绩册到可能发射洲际弹道导弹的五角大楼服务器的年轻黑客。情节的核心是井字棋游戏，这是一个如此简单的游戏，通常以平局结束。 | ![图片](img/21-unnumb-1.png) |
| --- | --- |

在电影中，大卫与人工智能（AI）代理约书亚互动，约书亚能够玩很多很好的游戏，比如国际象棋。大卫更愿意与约书亚玩全球热核战争游戏。最终，大卫意识到约书亚正在使用战争游戏的模拟来欺骗美国军方对苏联进行核首先打击。理解相互确保摧毁（MAD）学说后，大卫要求约书亚自己玩井字棋，这样他就可以探索那些永远无法取得胜利的游戏的无意义。经过数百或数千轮都以平局结束，约书亚得出结论，“唯一的胜利策略是不玩”，这时约书亚停止了试图摧毁地球，并建议他们可以玩“一场美好的国际象棋游戏”。

我假设你已经知道井字棋游戏，但为了以防你的童年错过了无数与朋友玩的游戏，我们将简要回顾。游戏从一个 3x3 的方格网格开始。有两个玩家轮流在单元格中标记 X 和 O。一个玩家通过在水平、垂直或对角线上放置标记在任意三个单元格中获胜。这通常是不可能的，因为每个玩家通常都会利用他们的移动来阻止对手可能的胜利。

我们将在最后两章中编写井字棋。我们将探讨表示和跟踪程序*状态*的想法，这是一种思考程序组件随时间变化的方式。例如，我们将从一个空白的棋盘开始，第一个行动的玩家是 X。玩家轮流在单元格中标记 X 和 O，每一轮后，棋盘上的两个单元格将被两位玩家占据。我们需要记录这些移动以及更多内容，以便在任何时刻，我们都能知道游戏的状态。

如果你还记得，在第二十章中，`random`模块的隐藏状态证明是一个问题，我们探索的一个早期解决方案产生了不一致的结果，这取决于使用该模块的操作顺序。在这个练习中，我们将思考如何使我们的游戏状态及其任何更改明确化。

在本章中，我们将编写一个程序，该程序只玩一次游戏；然后在下一章中，我们将扩展程序以处理完整游戏。这个版本的程序将得到一个表示游戏过程中任何时刻棋盘状态的字符串。默认情况下，是游戏开始时空棋盘的状态，在任一玩家移动之前。程序还可以得到一个要添加到该棋盘上的移动。程序将打印棋盘的图片，并在移动后报告是否有赢家。

对于这个程序，我们需要在我们的状态中跟踪至少两个想法：

+   棋盘，标识哪个玩家标记了网格中的哪个方格

+   如果有赢家

对于下一个版本，我们将编写一个交互式游戏版本，其中我们需要通过完整的一局井字棋来跟踪和更新状态中的更多项目。

在这个练习中，你将

+   考虑如何使用字符串和列表等元素来表示程序的状态方面

+   在代码中强制执行游戏的规则，例如防止玩家在已被占用的单元格中玩游戏

+   使用正则表达式验证初始棋盘

+   使用`and`和`or`将布尔值的组合减少到单个值

+   使用列表的列表来找到获胜的棋盘

+   使用`enumerate()`函数迭代带有索引和值的`list`

## 21.1 编写 tictactoe.py

你将在 21_tictactoe 目录下创建一个名为 tictactoe.py 的程序。像往常一样，我建议你使用 new.py 或 template.py 来启动程序。让我们来讨论程序的参数。

棋盘的初始状态将来自`-b`或`--board`选项，该选项描述了哪个单元格被哪个玩家占据。由于有九个单元格，我们将使用一个九个字符长的字符串，只由字符`X`和`O`组成，或者用句点（`.`）表示单元格是开放的。默认棋盘将是一个由九个点组成的字符串。当你显示棋盘时，你将显示玩家的标记或单元格的编号，从一到九。在游戏的下一个版本中，这个数字将被玩家用来识别他们的移动。由于默认棋盘没有赢家，程序应打印“没有赢家”：

```
$ ./tictactoe.py
-------------
| 1 | 2 | 3 |
-------------
| 4 | 5 | 6 |
-------------
| 7 | 8 | 9 |
-------------
No winner.
```

`--board`选项将描述哪个单元格应该被哪个玩家标记，字符串中的位置描述了不同的单元格，从 1 到 9 递增。在字符串`X.O..O..X`中，位置 1 和 9 被“X”占据，位置 3 和 6 被“O”占据（见图 21.1）。

![图片](img/21-1.png)

图 21.1 棋盘由九个字符描述棋盘的九个单元格。

这是程序如何渲染该网格的：

```
$ ./tictactoe.py -b X.O..O..X
-------------
| X | 2 | O |
-------------
| 4 | 5 | O |
-------------
| 7 | 8 | X |
-------------
No winner.
```

我们还可以通过传递`-c`或`--cell`选项 1-9 和`-p`或`--player`选项“X”或“O”来修改给定的`--board`。例如，我们可以这样标记第一个单元格为“X”：

```
$ ./tictactoe.py --cell 1 --player X
-------------
| X | 2 | 3 |
-------------
| 4 | 5 | 6 |
-------------
| 7 | 8 | 9 |
-------------
No winner.
```

如果有赢家，应该热情地宣布：

```
$ ./tictactoe.py -b XXXOO....
-------------
| X | X | X |
-------------
| O | O | 6 |
-------------
| 7 | 8 | 9 |
-------------
X has won!
```

如同往常，我们将使用测试套件来确保我们的程序正常工作。图 21.2 显示了字符串图。

![图片](img/21-2.png)

图 21.2 我们的井字棋程序将使用棋盘、玩家和单元格进行一回合的游戏。它应该打印棋盘和胜者。

### 21.1.1 验证用户输入

需要进行相当多的输入验证。`--board` 需要确保任何参数恰好是 9 个字符，并且仅由 `X`、`O` 和 `.` 组成：

```
$ ./tictactoe.py --board XXXOOO..
usage: tictactoe.py [-h] [-b board] [-p player] [-c cell]
tictactoe.py: error: --board "XXXOOO.." must be 9 characters of ., X, O
```

同样，`--player` 只能是 `X` 或 `O`：

```
$ ./tictactoe.py --player A --cell 1
usage: tictactoe.py [-h] [-b board] [-p player] [-c cell]
tictactoe.py: error: argument -p/--player: \
invalid choice: 'A' (choose from 'X', 'O')
```

`--cell` 只能是一个从 1 到 9 的整数：

```
$ ./tictactoe.py --player X --cell 10
usage: tictactoe.py [-h] [-b board] [-p player] [-c cell]
tictactoe.py: error: argument -c/--cell: \
invalid choice: 10 (choose from 1, 2, 3, 4, 5, 6, 7, 8, 9)
```

`--player` 和 `--cell` 必须同时存在，或者两者都不存在：

```
$ ./tictactoe.py --player X
usage: tictactoe.py [-h] [-b board] [-p player] [-c cell]
tictactoe.py: error: Must provide both --player and --cell
```

最后，如果指定的 `--cell` 已经被 `X` 或 `O` 占据，程序应该报错：

```
$ ./tictactoe.py --player X --cell 1 --board X..O.....
usage: tictactoe.py [-h] [-b board] [-p player] [-c cell]
tictactoe.py: error: --cell "1" already taken
```

我建议你将这些错误检查放入 `get_args()` 中，这样你就可以使用 `parser.error()` 抛出错误并停止程序。

### 21.1.2 更改棋盘

初始棋盘，一旦验证通过，将描述哪些单元格被哪个玩家占据。可以通过添加 `--player` 和 `--cell` 参数来更改这个棋盘。虽然直接传递已经更改的 `--board` 可能看起来很愚蠢，但这对于编写交互式版本是必要的练习。

如果你将 `board` 表示为一个 `str` 值，例如 `'XX.O.O..X'`，并且你需要将单元格 3 改为 `X`，例如，你将如何做？首先，单元格 3 并不在给定的 `board` 的 *index* `3` 位置——索引比单元格号少一个。另一个问题是 `str` 是不可变的。就像第十章的电话程序一样，你需要想出一个方法来修改棋盘值中的一个字符。

### 21.1.3 打印棋盘

一旦你有了棋盘，你需要使用 ASCII 字符来格式化它，以创建一个网格。我建议你创建一个名为 `format_board()` 的函数，该函数接受 `board` 字符串作为参数，并返回一个使用破折号 (`-`) 和垂直管道 (`|`) 创建表格的 `str`。我已经提供了一个包含以下测试的 unit.py 文件，用于默认的、未被占据的网格：

```
def test_board_no_board():
    """makes default board"""

    board = """                                  ①
-------------
| 1 | 2 | 3 |
-------------
| 4 | 5 | 6 |
-------------
| 7 | 8 | 9 |
-------------
""".strip()

    assert format_board('.' * 9) == board        ②
```

① 使用三引号，因为字符串中嵌入了换行。最后的 str.strip() 调用将移除用于格式化代码的尾部换行符。

② 如果你将一个字符串乘以一个整数值，Python 将重复给定的字符串该次数。这里我们创建了一个由九个点组成的字符串作为 format_board() 的输入。我们期望返回的是一个格式化后的空棋盘，如下所示。

现在尝试使用其他组合格式化一个棋盘。以下是我编写的一个你可能想使用的测试，但当然你也可以编写自己的：

```
def test_board_with_board():
    """makes board"""

    board = """
-------------
| 1 | 2 | 3 |
-------------
| O | X | X |
-------------
| 7 | 8 | 9 |
-------------
""".strip()

    assert format_board('...OXX...') == board       ①
```

① 给定的棋盘应该第一行和第三行是开放的，第二行是“OXX”。

测试棋盘的每一种可能组合都是不切实际的。当你编写测试时，你通常会依赖于对代码进行抽查。这里我正在检查空棋盘和非空棋盘。假设函数可以处理这两个参数，它应该可以处理任何其他参数。

### 21.1.4 确定赢家

一旦你验证了输入并打印了棋盘，你的最后一个任务是如果有的话宣布赢家。我选择编写一个名为`find_winner()`的函数，如果其中一个玩家是赢家，则返回`X`或`O`，如果没有赢家，则返回`None`。为了测试这个，我编写了每个可能的获胜棋盘，以测试我的函数和两个玩家的值。你可以使用这个测试：

```
def test_winning():
    """test winning boards"""

    wins = [('PPP......'), ('...PPP...'), ('......PPP'), ('P..P..P..'),   ①
            ('.P..P..P.'), ('..P..P..P'), ('P...P...P'), ('..P.P.P..')]

    for player in 'XO':                                                   ②
        other_player = 'O' if player == 'X' else 'X'                      ③

        for board in wins:                                                ④
            board = board.replace('P', player)                            ⑤
            dots = [i for i in range(len(board)) if board[i] == '.']      ⑥
            mut = random.sample(dots, k=2)                                ⑦
            test_board = ''.join([                                        ⑧
                other_player if i in mut else board[i]
                for i in range(len(board))
            ])
            assert find_winner(test_board) == player                      ⑨
```

① 这是一个列表，如果棋盘索引被同一玩家占据，就会赢。

② 检查 X 和 O 两个玩家。

③ 确定 X 或 O 的对立玩家。

④ 遍历每个获胜组合。

⑤ 将给定棋盘中的所有 P（代表“玩家”）值更改为我们要检查的玩家。

⑥ 找到空格的索引（用点表示）。

⑦ 随机抽取两个空格。我们将对这些空格进行变异，所以我称它们为 mut。

⑧ 将棋盘改变，将两个选定的 mut 单元格更改为 other_player。

⑨ 断言 find_winner()将确定这个棋盘为给定玩家赢得比赛。

我还想要确保我不会错误地声称一个输掉的棋盘是赢的，所以我写了以下测试来确保在没有赢家时返回`None`：

```
def test_losing():
    """test losing boards"""

    losing_board = list('XXOO.....')                          ①

    for _ in range(10):                                       ②
        random.shuffle(losing_board)                          ③
        assert find_winner(''.join(losing_board)) is None     ④
```

① 无论这个棋盘如何排列，它都不能赢，因为每个玩家只有两个标记。

② 运行 10 次测试。

③ 将输掉的棋盘打乱成另一种配置。

④ 断言无论棋盘如何排列，我们都不会找到赢家。

如果你选择与我相同的函数名，你可以运行`pytest` `-xv` `unit.py`来运行我编写的单元测试。如果你希望编写不同的函数，你可以在你的`tictactoe.py`文件内或另一个单元文件中创建自己的单元测试。

在打印棋盘后，务必打印“{Winner}赢得了比赛！”或“没有赢家”取决于结果。好了，你有了命令，所以开始行动吧！

## 21.2 解决方案

我们正在朝着下一章的完整、交互式游戏迈出第一步。现在我们需要巩固一些基本知识，即如何进行一回合的游戏。制作困难的程序迭代是很好的，你从尽可能简单开始，然后逐渐添加功能来构建更复杂的概念。

```
#!/usr/bin/env python3
"""Tic-Tac-Toe"""

import argparse
import re

# --------------------------------------------------
def get_args():
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Tic-Tac-Toe',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('-b',                                                 ①
                        '--board',
                        help='The state of the board',
                        metavar='board',
                        type=str,
                        default='.' * 9)

    parser.add_argument('-p',                                                 ②
                        '--player',
                        help='Player',
                        choices='XO',
                        metavar='player',
                        type=str,
                        default=None)

    parser.add_argument('-c',                                                 ③
                        '--cell',
                        help='Cell 1-9',
                        metavar='cell',
                        type=int,
                        choices=range(1, 10),
                        default=None)

    args = parser.parse_args()

    if any([args.player, args.cell]) and not all([args.player, args.cell]):   ④
        parser.error('Must provide both --player and --cell')

    if not re.search('^[.XO]{9}$', args.board):                               ⑤
        parser.error (f'--board "{args.board}" must be 9 characters of ., X, O')

    if args.player and args.cell and args.board[args.cell - 1] in 'XO':       ⑥
        parser.error(f'--cell "{args.cell}" already taken')

    return args

# --------------------------------------------------
def main():
    """Make a jazz noise here"""

    args = get_args()
    board = list(args.board)                                               ⑦

    if args.player and args.cell:                                          ⑧
        board[args.cell - 1] = args.player                                 ⑨

    print(format_board(board))                                             ⑩
    winner = find_winner(board)                                            ⑪
    print(f'{winner} has won!' if winner else 'No winner.')                ⑫

# --------------------------------------------------
def format_board(board):                                                   ⑬
    """Format the board"""

    cells = [str(i) if c == '.' else c for i, c in enumerate(board, 1)]    ⑭
    bar = '-------------'
    cells_tmpl = '| {} | {} | {} |'
    return '\n'.join([                                                     ⑮
        cells_tmpl.format(*cells[:3]), bar,
        cells_tmpl.format(*cells[3:6]), bar,
        cells_tmpl.format(*cells[6:]), bar
    ])

# --------------------------------------------------
def find_winner(board):                                                    ⑯
    """Return the winner"""

    winning = [[0, 1, 2], [3, 4, 5], [6, 7, 8], [0, 3, 6], [1, 4, 7],
               [2, 5, 8], [0, 4, 8], [2, 4, 6]]                            ⑰

    for player in ['X', 'O']:                                              ⑱
        for i, j, k in winning:                                            ⑲
            combo = [board[i], board[j], board[k]]                         ⑳
            if combo == [player, player, player]:                          ㉑
                return player                                              ㉒

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① 程序默认的棋盘是九个点。如果你使用乘法运算符（*）与一个字符串值和一个整数（任意顺序）相乘，结果是字符串值重复那么多次。所以“'.' * 9”将产生'.........'。

② --player 必须是 X 或 O，可以使用 choices 进行验证。

③ --cell 必须是从 1 到 9 的整数，可以使用 type=int 和 choices=range(1, 10)进行验证，记住上限（10）不包括在内。

④ any()和 all()的组合是一种测试两个参数是否都存在或都不存在的方法。

⑤ 使用正则表达式检查--board 是否由恰好九个有效字符组成。

⑥ 如果--player 和--cell 都存在且有效，验证棋盘中的单元格目前没有被占据。

⑦ 由于我们可能需要修改棋盘，因此将其转换为列表是最容易的。

⑧ 如果单元格和玩家都是“真值”，则修改棋盘。由于在 get_args()中验证了参数，因此在这里使用它们是安全的。也就是说，我不会意外地分配一个超出范围的索引值，因为我已经花时间检查单元格值是否可接受。

⑨ 由于单元格从 1 开始编号，因此从单元格中减去 1 以更改棋盘中的正确索引。

⑩ 打印棋盘。

⑪ 在棋盘中寻找胜者。

⑫ 打印游戏结果。如果某个玩家获胜，`find_winner()`函数返回 X 或 O，如果没有胜者，则返回`None`。

定义一个用于格式化棋盘的函数。该函数不使用 print()打印棋盘，因为这会使测试变得困难。函数返回一个新的字符串值，该值可以被打印或测试。

⑭ 遍历棋盘中的单元格，并决定是否打印玩家，如果单元格被占用，或者单元格编号，如果它没有被占用。

⑮ 函数的返回值是由所有网格行通过换行符连接而成的新字符串。

⑯ 定义一个函数，该函数返回胜者或如果没有胜者则返回`None`。同样，该函数不使用 print()打印胜者，而只返回可以打印或测试的答案。

⑰ 有八个获胜的棋盘，这些棋盘定义为八个需要由同一玩家占用的单元格列表。请注意，我选择在这里表示实际的零偏移索引值，而不是我期望的用户提供的基于 1 的值。

⑱ 遍历两个玩家，X 和 O。

⑲ 遍历每个获胜的单元格组合，将它们解包到变量 i、j 和 k 中。

⑳ 为每个 i、j 和 k 创建一个组合，该组合是棋盘的值。

㉑ 检查组合是否在每个位置上都是同一玩家。

㉒ 如果这是真的，则返回玩家。如果这些组合中的任何一个永远不会为真，我们将不返回值地退出函数，因此默认返回`None`。

### 21.2.1 验证参数和修改棋盘

大多数验证可以通过有效地使用`argparse`来处理。`--player`和`--cell`选项都可以通过`choices`选项来处理。花时间欣赏`any()`和`all()`在此代码中的使用是值得的：

```
if any([args.player, args.cell]) and not all([args.player, args.cell]):
    parser.error('Must provide both --player and --cell')
```

我们可以在 REPL 中玩这些函数。`any()`函数与在布尔值之间使用`or`相同：

```
>>> True or False or True
True
```

如果给定`list`中的任何项是“真值”，则整个表达式将评估为`True`：

```
>>> any([True, False, True])
True
```

如果`cell`是一个非零值，并且`player`不是空字符串，它们都是“真值”：

```
>>> cell = 1
>>> player = 'X'
>>> any([cell, player])
True
```

`all()`函数与在`list`的所有元素之间使用`and`相同，因此为了使整个表达式为`True`，所有元素都需要是“真值”：

```
>>> cell and player
'X'
```

为什么返回`X`？它返回最后一个“真值”，即`player`值，因此如果我们反转参数，我们将得到`cell`值：

```
>>> player and cell
1
```

如果我们使用 `all()`，它将评估 `and` 值的真值，这将返回 `True`：

```
>>> all([cell, player])
True
```

我们正在试图弄清楚用户是否只提供了 `--player` 和 `--cell` 这两个参数中的一个，因为我们需要两者，或者我们都不需要。所以我们将 `cell` 假设为 `None`（默认值），而 `player` 是 `X`。确实，`any()` 这些值中的任何一个都是“真值”：

```
>>> cell = None
>>> player = 'X'
>>> any([cell, player])
True
```

但它们 *两个* 都不是：

```
>>> all([cell, player])
False
```

所以当我们 `and` 这两个表达式时，它们返回 `False`，

```
>>> any([cell, player]) and all([cell, player])
False
```

因为这等同于说：

```
>>> True and False
False
```

`--board` 的默认值是九个点，我们可以使用正则表达式来验证它是否正确：

```
>>> board = '.' * 9
>>> import re
>>> re.search('^[.XO]{9}$', board)
<re.Match object; span=(0, 9), match='.........'>
```

我们的正则表达式通过使用 `[.XO]` 创建了一个由点（`.`）、“X”和“O”组成的字符类。`{9}` 表示必须有恰好 9 个字符，`^` 和 `$` 字符分别将表达式锚定到字符串的开始和结束（见图 21.3）。

![](img/21-3.png)

图 21.3 我们可以使用正则表达式精确地描述一个有效的 `--board`。

你可以使用 `all()` 的魔法手动验证这一点：

+   `board` 的长度是否正好是 9 个字符？

+   是否每个字符都是允许的字符之一？

这是一种编写方式：

```
>>> board = '...XXXOOO'
>>> len(board) == 9 and all([c in '.XO' for c in board])
True
```

`all()` 部分正在检查这一点：

```
>>> [c in '.XO' for c in board]
[True, True, True, True, True, True, True, True, True]
```

由于 `board` 中的每个字符 `c`（“单元格”）都在允许的字符集中，所有比较都是 `True`。如果我们更改其中一个字符，就会显示 `False`：

```
>>> board = '...XXXOOA'
>>> [c in '.XO' for c in board]
[True, True, True, True, True, True, True, True, False]
```

`all()` 表达式中的任何 `False` 值都会返回 `False`：

```
>>> all([c in '.XO' for c in board])
False
```

最后的验证检查即将设置的 `--cell` 为 `--player` 是否已被占用：

```
if args.player and args.cell and args.board[args.cell - 1] in 'XO':
    parser.error(f'--cell "{args.cell}" already taken')
```

因为 `--cell` 从 1 开始计数而不是 0，所以当我们用它作为 `--board` 参数的索引时，我们必须减去 1。给定以下输入，第一个单元格已被设置为 `X`，现在 `O` 想要相同的单元格：

```
>>> board = 'X........'
>>> cell = 1
>>> player = 'O'
```

我们可以询问 `board` 中 `cell` `-` `1` 的值是否已经被设置：

```
>>> board[cell - 1] in 'XO'
True
```

或者，你也可以检查该位置是否 *不是* 点：

```
>>> boards[cell - 1] != '.'
True
```

验证所有输入相当累人，但这是确保游戏正确进行的唯一方法。

在 `main()` 函数中，如果存在单元格和玩家的参数，我们可能需要更改游戏的 `board`。我决定将 `board` 变成一个 `list`，正是因为我可能需要以这种方式更改它：

```
if player and cell:
    board[cell - 1] = player
```

### 21.2.2 格式化网格

现在是时候创建网格了。我选择创建一个返回字符串值的函数，这样我就可以测试它，而不是直接打印网格。这是我的版本：

```
def format_board(board):
    """Format the board"""

    cells = [str(i) if c == '.' else c for i, c in enumerate(board, start=1)] ①
    bar = '-------------'
    cells_tmpl = '| {} | {} | {} |'
    return '\n'.join([
        bar,
        cells_tmpl.format(*cells[:3]), bar,                                   ②
        cells_tmpl.format(*cells[3:6]), bar,
        cells_tmpl.format(*cells[6:]), bar
    ])
```

① 我使用列表推导式通过 `enumerate()` 函数遍历 `board` 的每个位置和字符。因为我更愿意从索引位置 1 开始计数而不是 0，所以我使用了 `start=1` 选项。如果字符是点，我想打印位置作为单元格编号；否则，我打印字符，这将可能是 X 或 O。

② 星号，或“splat” (*)，是展开列表切片操作返回的列表的简写，以便 `str.format()` 函数可以使用。

`*cell[:3]`的“展开”语法是编写代码的更简短方式，如下所示：

```
return '\n'.join([
    bar,
    cells_tmpl.format(cells[0], cells[1], cells[2]), bar,
    cells_tmpl.format(cells[3], cells[4], cells[5]), bar,
    cells_tmpl.format(cells[6], cells[7], cells[8]), bar
])
```

`enumerate()`函数返回一个包含列表中每个元素的索引和值的元组列表（见图 21.4）。由于它是一个惰性函数，我必须在 REPL 中使用`list()`函数来查看值：

```
>>> board = 'XX.O.O...'
>>> list(enumerate(board))
[(0, 'X'), (1, 'X'), (2, '.'), (3, 'O'), (4, '.'), (5, 'O'), (6, '.'), (7, '.'), (8, '.')]
```

![图片](img/21-4.png)

图 21.4 `enumerate()`函数将返回一系列中的项的索引和值。默认情况下，初始索引为 0。

在这种情况下，我宁愿从 1 开始计数，所以我可以使用`start=1`选项：

```
>>> list(enumerate(board, start=1))
[(1, 'X'), (2, 'X'), (3, '.'), (4, 'O'), (5, '.'), (6, 'O'), (7, '.'), (8, '.'), (9, '.')]
```

这个列表推导式也可以写成`for`循环的形式：

```
cells = []                                             ①
for i, char in enumerate(board, start=1):              ②
    cells.append(str(i) if char == '.' else char)      ③
```

① 初始化一个空列表来存储单元格。

② 将棋盘上每个字符的索引（从 1 开始）和值分别解包到变量 i（代表“整数”）和 char 中。

③ 如果 char 是一个点，使用 i 值的字符串版本；否则，使用 char 值。

图 21.5 说明了`enumerate()`是如何解包到`i`和`char`中的。

![图片](img/21-5.png)

图 21.5 `enumerate()` 返回的包含索引和值的元组可以被分配到`for`循环中的两个变量中。

这个版本的`format_board()`通过了在 unit.py 中找到的所有测试。

### 21.2.3 寻找获胜者

程序的最后一个主要部分是确定是否有玩家通过在水平、垂直或对角线上放置三个标记来获胜。

```
def find_winner(board):
    """Return the winner"""

    winning = [[0, 1, 2], [3, 4, 5], [6, 7, 8], [0, 3, 6], [1, 4, 7],   ①
               [2, 5, 8], [0, 4, 8], [2, 4, 6]]

    for player in ['X', 'O']:
        for i, j, k in winning:                                         ②
            combo = [board[i], board[j], board[k]]
            if combo == [player, player, player]:
                return player
```

① 有八个获胜位置——三个水平行、三个垂直列和两个对角线，所以我决定创建一个列表，其中每个元素也是一个列表，包含获胜配置中的三个单元格。

② 通常使用 i 作为“整数”值的变量名，尤其是当它们的生命周期相对较短时，就像这里一样。当需要在同一作用域中使用更多类似的名字时，也常见使用 j、k、l 等。你可能更喜欢使用 cell1、cell2 和 cell3 这样的名字，这些名字更具描述性，但打字也更长。单元格值的解包与之前`enumerate()`代码中的元组解包完全相同（见图 21.6）。

![图片](img/21-6.png)

图 21.6 与`enumerate()`元组的展开类似，三个元素的列表可以在`for`循环中解包到三个变量中。

其余的代码检查`X`或`O`是否是三个位置中唯一的字符。我找到了六种不同的写法，但我会分享这个使用两个我最喜欢的函数`all()`和`map()`的替代版本：

```
for combo in winning:                              ①
    group = list(map(lambda i: board[i], combo))   ②
    for player in ['X', 'O']:                      ③
        if all(x == player for x in group):        ④
            return player                          ⑤
```

① 遍历获胜的每个单元格组合。

② 使用`map()`获取组合中每个位置的棋盘值。

③ 检查每个玩家，X 和 O。

④ 检查组中的所有值是否都等于给定玩家。

⑤ 如果是这样，返回那个玩家。

如果一个函数没有明确的`return`语句或者从未执行过`return`语句，就像这里没有胜者的情况一样，Python 将使用`None`值作为默认的`return`。当我们打印游戏的输出结果时，我们将`None`解释为没有胜者：

```
winner = find_winner(board)
print(f'{winner} has won!' if winner else 'No winner.')
```

这涵盖了只玩一局井字棋的这个游戏版本。在下一章中，我们将扩展这些想法，将其扩展为一个交互式版本，该版本从空白棋盘开始，并动态请求用户输入来玩游戏。

## 21.3 进一步探索

+   编写一个游戏，该游戏将玩一局类似黑杰克（二十一点）或战争牌类的游戏。

## 摘要

+   这个程序使用一个`str`值来表示井字棋棋盘，用九个字符表示`X`、`O`或`.`来指示已占用的或空白的单元格。我们有时将其转换为`list`，以便更容易修改。

+   正则表达式是一种方便的方式来验证初始棋盘。我们可以声明性地描述它应该是一个由`.`、`X`和`O`字符组成的、恰好九个字符长的字符串。

+   `any()`函数类似于在多个布尔值之间使用`or`。如果任何值是“真值”，它就会返回`True`。

+   `all()`函数类似于在多个布尔值之间使用`and`。只有当所有值都是“真值”时，它才会返回`True`。

+   `enumerate()`函数将为可迭代对象（如`list`）中的每个元素返回索引和值。
