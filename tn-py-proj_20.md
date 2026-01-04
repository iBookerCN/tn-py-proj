# 19 每日锻炼：解析 CSV 文件，创建文本表格输出

| 几年前，我加入了一个锻炼小组。我们每周在教练未铺路的车道上见面几次。我们拿起和放下重物，四处跑动，试图让死神再远离我们一天。我不是力量和健康的典范，但这是锻炼和与朋友交流的好方法。我最喜欢的部分之一是教练会在黑板上写一个“每日锻炼”或“WOD”。无论上面写的是什么，我都会做。如果那天我实际上不想做 200 个俯卧撑，我也会不管花多长时间都完成它们。1 | ![图片](img/19-unnumb-1.png) |
| --- | --- |

按照这个精神，我们将编写一个名为 wod.py 的程序，帮助我们创建一个随机每日锻炼计划，无需提问：

```
$ ./wod.py
Exercise              Reps
------------------  ------
Pushups                 40
Plank                   38
Situps                  99
Hand-stand pushups       5
```

注意：每次运行程序时，你都必须立即执行所有练习。嘿，甚至只是 *阅读* 它们就意味着你必须做。就像 *现在* 一样。抱歉，我制定不了规则。还是开始做仰卧起坐吧！

我们将从存储在分隔文本文件中的一系列练习中选择。在这种情况下，“分隔符”是逗号，它将分隔每个字段值。使用逗号作为分隔符的数据文件通常被称为 *逗号分隔值* 或 CSV 文件。通常，文件的第一个行命名列，每个后续行代表表格中的一行：

```
$ head -3 inputs/exercises.csv
exercise,reps
Burpees,20-50
Situps,40-100
```

在这个练习中，你将

+   使用 `csv` 模块解析分隔文本文件

+   将文本值强制转换为数字

+   使用 `tabulate` 模块打印表格数据

+   处理缺失和格式不正确的数据

本章和下一章的难度将有所提高。你将应用在前几章中学到的许多技能，所以准备好吧！

## 19.1 编写 wod.py

你将在 19_wod 目录下创建一个名为 wod.py 的程序。让我们先看看当它用 `-h` 或 `--help` 运行时应该打印的用法。修改你的程序参数，直到它产生以下内容：

```
$ ./wod.py -h
usage: wod.py [-h] [-f FILE] [-s seed] [-n exercises] [-e]

Create Workout Of (the) Day (WOD)

optional arguments:
  -h, --help            show this help message and exit
  -f FILE, --file FILE  CSV input file of exercises (default:
                        inputs/exercises.csv)
  -s seed, --seed seed  Random seed (default: None)
  -n exercises, --num exercises
                        Number of exercises (default: 4)
  -e, --easy            Halve the reps (default: False)
```

我们程序将读取一个输入 `-f` 或 `--file`，它应该是一个可读的文本文件（默认，inputs/exercises.csv）。输出将是一定数量的 `-n` 或 `--num` 练习（默认，`4`）。可能有一个 `-e` 或 `--easy` 标志来指示每个练习的重复次数应该减半。由于我们将使用 `random` 模块来选择练习，我们需要接受一个 `-s` 或 `--seed` 选项（默认为 `None` 的 `int`）来传递给 `random.seed()` 以进行测试目的。

### 19.1.1 读取分隔文本文件

我们将使用 `csv` 模块来解析输入文件。这是一个标准模块，应该已经安装在你的系统上。你可以通过打开一个 `python3` REPL 并尝试导入它来验证。如果这成功了，你就准备好了：

```
>>> import csv
```

我们还将查看两个你可能需要安装的其他模块：

+   使用 `csvkit` 模块的工具查看命令行上的输入文件

+   使用 `tabulate` 模块来格式化输出表格

运行此命令来安装这些模块：

```
$ python3 -m pip install csvkit tabulate
```

此外，还有一个 requirements.txt 文件，这是记录程序依赖项的常见方式。您可以使用以下命令安装所有模块，而不是之前的命令：

```
$ python3 -m pip install -r requirements.txt
```

| 尽管名字中有“csv”，但 `csvkit` 模块可以处理几乎所有分隔文本文件。例如，通常也使用制表符（`\t`）作为分隔符。该模块包括许多工具，您可以在其文档中了解更多信息（[`csvkit.readthedocs.io/en/1.0.3/`](https://csvkit.readthedocs.io/en/1.0.3/)）。我在 19_wod/inputs 目录中包含了一些分隔文件，您可以使用它们来测试您的程序。 | ![](img/19-unnumb-2.png)  |
| --- | --- |

安装 `csvkit` 后，您应该可以使用 `csvlook` 将 inputs/exercises.csv 文件解析为显示列的表格结构：

```
$ csvlook --max-rows 3 inputs/exercises.csv
| exercise | reps   |
| -------- | ------ |
| Burpees  | 20-50  |
| Situps   | 40-100 |
| Pushups  | 25-75  |
| ...      | ...    |
```

输入文件的“重复”列将包含由破折号分隔的两个数字，例如 `10-20` 表示“从 10 到 20 次重复。”要选择最终的重复次数，您将使用 `random.randint()` 函数在低值和高值之间选择一个整数值。当使用种子运行时，您的输出应与以下内容完全匹配：

```
$ ./wod.py --seed 1 --num 3
Exercise      Reps
----------  ------
Pushups         32
Situps          71
Crunches        27
```

当使用 `--easy` 标志运行时，重复次数应减半：

```
$ ./wod.py --seed 1 --num 3 --easy
Exercise      Reps
----------  ------
Pushups         16
Situps          35
Crunches        13
```

`--file` 选项应默认为 inputs/exercises.csv 文件，或者我们可以指定不同的输入文件：

```
$ ./wod.py --file inputs/silly-exercises.csv
Exercise             Reps
-----------------  ------
Hanging Chads          46
Squatting Chinups      46
Rock Squats            38
Red Barchettas         32
```

图 19.1 显示了我们信任的字符串图，以帮助您思考。

![](img/19-1.png)

图 19.1 WOD 程序将随机从 CSV 文件中选择练习和重复次数，以创建列出每日锻炼的表格。

### 19.1.2 手动读取 CSV 文件

首先，我将向您展示如何手动解析 CSV 文件中的每个记录到字典列表中，然后我会向您展示如何使用 `csv` 模块更快地完成这项工作。我们想要将每个记录转换为字典的原因是，这样我们可以获取每个练习的值和重复次数（重复，或重复给定练习的次数）。我们需要将重复次数分为低值和高值，以便从其中随机选择重复次数。最后，我们将随机选择一些练习及其重复次数来制定锻炼计划。哇，仅仅描述这个过程就已经是一项锻炼了！

注意，重复次数是以一个低数到高数的范围给出的，由破折号分隔：

```
$ head -3 inputs/exercises.csv
exercise,reps
Burpees,20-50
Situps,40-100
```

读取为字典列表会更方便，其中第一行的列名与数据行的每一行结合，如下所示：

```
$ ./manual1.py
[{'exercise': 'Burpees', 'reps': '20-50'},
 {'exercise': 'Situps', 'reps': '40-100'},
 {'exercise': 'Pushups', 'reps': '25-75'},
 {'exercise': 'Squats', 'reps': '20-50'},
 {'exercise': 'Pullups', 'reps': '10-30'},
 {'exercise': 'Hand-stand pushups', 'reps': '5-20'},
 {'exercise': 'Lunges', 'reps': '20-40'},
 {'exercise': 'Plank', 'reps': '30-60'},
 {'exercise': 'Crunches', 'reps': '20-30'}]
```

对于只包含两列的记录使用字典似乎有些过度，但我经常处理包含数十甚至数百列的记录，这时字段名就变得至关重要。字典实际上处理大多数分隔文本文件的唯一合理方式，因此学习这样的小例子是很好的。

让我们来看看将执行此操作的 manual1.py 代码：

```
#!/usr/bin/env python3

from pprint import pprint                                       ①

with open('inputs/exercises.csv') as fh:                        ②
    headers = fh.readline().rstrip().split(',')                 ③
    records = []                                                ④
    for line in fh:                                             ⑤
        rec = dict(zip(headers, line.rstrip().split(',')))      ⑥
        records.append(rec)                                     ⑦

    pprint(records)                                             ⑧
```

① 我们将使用 pretty-print 模块来打印数据结构。

② 使用 “with” 构造来以 fh 变量打开练习。使用 “with” 的一个优点是，当代码超出代码块时，文件句柄将自动关闭。

③ 使用 `fh.readline()` 只读取文件的第一行。从右侧移除空格（`str.rstrip()`），然后使用 `str.split()` 在逗号处拆分结果字符串，创建一个字符串列表，这些字符串是列标题。

④ 将记录初始化为一个空列表。

⑤ 使用 for 循环读取 fh 的其余行。

⑥ 去除空格并拆分文本行为一个字段值的列表。使用 `zip()` 函数创建一个包含每个标题与每个值配对的元组的新列表。使用 `dict()` 函数将这个元组列表转换为字典。

⑦ 将生成的字典追加到记录中。

⑧ 美化打印记录。

让我们更详细地分析一下。首先我们将 `open()` 文件并读取第一行：

```
>>> fh = open('exercises.csv')
>>> fh.readline()
'exercise,reps\n'
```

| 这行仍然有一个换行符，所以我们可以使用 `str.rstrip()` 函数来移除它：

```
>>> fh = open('exercises.csv')
>>> fh.readline().rstrip()
'exercise,reps'
```

| ![图片 19-unnumb-3.png] |
| --- |

注意：为了演示，我需要不断重新打开这个文件，否则每次调用 `fh.readline()` 都会读取下一行的文本。

现在让我们使用 `str.split()` 来根据逗号拆分该行，以获取一个字符串 `list`：

```
>>> fh = open('exercises.csv')
>>> headers = fh.readline().rstrip().split(',')
>>> headers
['exercise', 'reps']
```

我们同样可以读取文件的下一 `line`，以获取字段值的 `list`：

```
>>> line = fh.readline().rstrip().split(',')
>>> line
['Burpees', '20-50']
```

接下来我们使用 `zip()` 函数将两个列表合并成一个列表，其中每个列表的元素都与其在相同位置的对应元素配对。这听起来可能很复杂，但想想婚礼仪式结束时，新娘和新郎转身面对聚集的人群。通常他们会手牵手，开始沿着通道走下，离开仪式。想象有三名伴郎 (`'G'`) 和三名伴娘 (`'B'`) 分别站在各自的两侧面对面站立：

```
>>> groomsmen = 'G' * 3
>>> bridesmaids = 'B' * 3
```

如果有两行，每行包含三个人，那么我们最终会得到一行包含三个配对的行：

```
>>> pairs = list(zip(groomsmen, bridesmaids))
>>> pairs
[('G', 'B'), ('G', 'B'), ('G', 'B')]
>>> len(pairs)
3
```

| 或者想象两行车辆合并出停车场。通常情况下，一个车道（比如说，“A”）的一辆车会并入交通，然后是另一个车道（比如说，“B”）的一辆车。车辆就像拉链的牙齿一样合并，结果是“A”，“B”，“A”，“B”，以此类推。 | ![图片 19-unnumb-4.png] |
| --- | --- |

`zip()` 函数会将列表的元素组合成元组，将第一个位置的所有元素组合在一起，然后是第二个位置，以此类推，如图 19.2 所示。请注意，这是一个另一个 *lazy* 函数，所以我在 REPL 中会使用 `list` 来强制转换：

```
>>> list(zip('abc', '123'))
[('a', '1'), ('b', '2'), ('c', '3')]
```

![图片 19-2](img/19-2.png)

图 19.2 将两个列表“zipping”会创建一个包含元素对的新的列表。

`zip()` 函数可以处理超过两个列表。请注意，它只为最短的列表创建分组。在以下示例中，前两个列表有四个元素（“abcd”和“1234”），但最后一个只有三个（“xyz”），因此只创建了三个元组：

```
>>> list(zip('abcd', '1234', 'xyz'))
[('a', '1', 'x'), ('b', '2', 'y'), ('c', '3', 'z')]
```

在我们的数据中，`zip()` 将标题“exercise”与值“Burpees”以及标题“reps”与值“20-50”组合（见图 19.3）：

```
>>> list(zip(headers, line))
[('exercise', 'Burpees'), ('reps', '20-50')]
```

![](img/19-3.png)

图 19.3 将标题和值一起压缩以创建元组列表

这创建了一个 `tuple` 值的 `list`。而不是 `list()`，我们可以使用 `dict()` 来创建一个字典：

```
>>> rec = dict(zip(headers, line))
>>> rec
{'exercise': 'Burpees', 'reps': '20-50'}
```

回想一下，`dict.items()` 函数将 `dict` 转换为 `tuple`（键/值）对的 `list`，因此你可以将这些数据结构视为相当可互换的：

```
>>> rec.items()
dict_items([('exercise', 'Burpees'), ('reps', '20-50')])
```

我们可以通过用列表推导式替换 `for` 循环来大大缩短我们的代码：

```
with open('inputs/exercises.csv') as fh:
    headers = fh.readline().rstrip().split(',')                             ①
    records = [dict(zip(headers, line.rstrip().split(','))) for line in fh] ②
    pprint(records)
```

① 我们仍然需要通过读取第一行来单独提取标题。

② 这将 for 循环的三个行合并为一个列表推导式。

我们可以使用 `map()` 来编写等效的代码：

```
with open('inputs/exercises.csv') as fh:
    headers = fh.readline().rstrip().split(',')
    mk_rec = lambda line: dict(zip(headers, line.rstrip().split(',')))    ①
    records = map(mk_rec, fh)
    pprint(list(records))
```

① Flake8 会抱怨这个 lambda 表达式的赋值。我通常编写代码以产生无警告，但我确实不同意这个建议。我相当喜欢使用 lambda 赋值编写单行函数。

在下一节中，我将向您展示如何使用 `csv` 模块来处理大部分代码，这可能会让您想知道为什么我费心向您展示如何自己处理。不幸的是，我经常不得不处理格式极差的文件，以至于第一行不是标题，或者在标题行和实际数据之间有其他信息行。当你看到像我一样多的格式糟糕的 Excel 文件时，你会开始欣赏有时你别无选择，只能自己解析文件。

### 19.1.3 使用 csv 模块进行解析

以这种方式解析分隔文本文件非常常见，每次需要解析文件时都编写或复制此代码是没有意义的。幸运的是，`csv` 模块是 Python 预装的标准模块，并且可以非常优雅地处理所有这些。

让我们看看如果我们使用 `csv.DictReader()`（请参阅仓库中的 using_csv1.py）我们的代码会如何改变：

```
#!/usr/bin/env python3

import csv                                         ①
from pprint import pprint

with open('inputs/exercises.csv') as fh:
    reader = csv.DictReader(fh, delimiter=',')     ②
    records = []                                   ③
    for rec in reader:                             ④
        records.append(rec)                        ⑤

    pprint(records)
```

① 导入 csv 模块。

② 创建一个 `csv.DictReader()`，它将为文件中的每条记录创建一个字典。它将第一行的标题与随后的行中的数据值进行压缩。它使用分隔符来指示用于分割文本列的字符串值。

③ 初始化一个空列表来保存记录。

④ 使用 for 循环遍历由读取器返回的每条记录。

⑤ 记录将是一个字典，它将被添加到记录列表中。

以下代码创建了与之前相同的 `dict` 值的 `list`，但代码更少。注意，每个记录都显示为 `OrderedDict`，这是一种字典类型，其中键保持其插入顺序：

```
$ ./using_csv1.py
[OrderedDict([('exercise', 'Burpees'), ('reps', '20-50')]),
 OrderedDict([('exercise', 'Situps'), ('reps', '40-100')]),
 OrderedDict([('exercise', 'Pushups'), ('reps', '25-75')]),
 OrderedDict([('exercise', 'Squats'), ('reps', '20-50')]),
 OrderedDict([('exercise', 'Pullups'), ('reps', '10-30')]),
 OrderedDict([('exercise', 'Hand-stand pushups'), ('reps', '5-20')]),
 OrderedDict([('exercise', 'Lunges'), ('reps', '20-40')]),
 OrderedDict([('exercise', 'Plank'), ('reps', '30-60')]),
 OrderedDict([('exercise', 'Crunches'), ('reps', '20-30')])]
```

我们可以移除整个 `for` 循环，并使用 `list()` 函数强制 `reader` 给我们相同的列表。这段代码（在 `using_csv2.py` 中使用）将打印相同的输出：

```
with open('inputs/exercises.csv') as fh:           ①
    reader = csv.DictReader(fh, delimiter=',')     ②
    records = list(reader)                         ③
    pprint(records)                                ④
```

① 打开文件。

② 创建一个 `csv.DictReader()` 来读取 `fh`，使用逗号作为分隔符。

③ 使用 `list()` 函数强制转换读取器中的所有值。

④ 美化打印记录。

### 19.1.4 创建读取 CSV 文件的函数

让我们尝试想象如何编写和测试一个可能称为 `read_csv()` 的函数来读取我们的数据。让我们从函数的占位符和 `test_read_csv()` 定义开始：

```
def read_csv(fh):
    """Read the CSV input"""
    pass

def test_read_csv():
    """Test read_csv"""
    text = io.StringIO('exercise,reps\nBurpees,20-50\nSitups,40-100')      ①
    assert read_csv(text) == [('Burpees', 20, 50), ('Situps', 40, 100)]    ②
```

① 使用 `io.StringIO()` 创建一个模拟文件句柄来包装可能从文件中读取的有效文本。`\n` 代表输入数据中每行的换行符，并且每行使用逗号来分隔字段。我们之前在第五章低内存版本的程序中使用了 `io.StringIO()`。

② 确认我们的假想 `read_csv()` 文件会将此文本转换为包含练习名称和已拆分为低和高值的 `reps` 的元组值的列表。注意，这些值已被转换为整数。

嘿，我们刚刚做了所有这些工作来创建一个 `dict` 值的 `list`，所以我为什么建议我们现在创建一个 `tuple` 值的 `list` 呢？我在这里向前看，考虑我们如何使用 `tabulate` 模块来打印结果，所以请在这里相信我。这是一个很好的方法！

让我们回到使用 `csv.DictReader()` 解析我们的文件，并思考如何将 `reps` 值拆分为 `int` 类型的低和高值：

```
reader = csv.DictReader(fh, delimiter=',')
exercises = []
for rec in reader:
    name, reps = rec['exercise'], rec['reps']
    low, high = 0, 0 # what goes here?
    exercises.append((name, low, high))
```

你有几个工具可以使用。想象一下 `reps` 是这样的：

```
>>> reps = '20-50'
```

`str.split()` 函数可以将它拆分为两个字符串，“20”和“50”：

```
>>> reps.split('-')
['20', '50']
```

你如何将每个 `str` 值转换为整数？

另一种方法是使用正则表达式。记住，`\d` 匹配一个数字，所以 `\d+` 匹配一个或多个数字。（参考第十五章，以刷新你对 `\d` 作为数字字符类的快捷方式的记忆。）你可以将这个表达式包裹在括号中，以捕获“低”和“高”值：

```
>>> match = re.match('(\d+)-(\d+)', reps)
>>> match.groups()
('20', '50')
```

你能编写一个 `read_csv()` 函数，使其通过之前的 `test_read_csv()` 测试吗？

### 19.1.5 选择练习

到目前为止，我希望你已经完全理解了 `get_args()` 并使 `read_csv()` 通过了给定的测试。现在我们可以在 `main()` 中开始打印数据结构：

```
def main():
    args = get_args()               ①
    random.seed(args.seed)          ②
    pprint(read_csv(args.file))     ③
```

① 获取命令行参数。

② 使用 `args.seed` 值设置 `random.seed()`。

③ 使用 `read_csv()` 函数读取 `args.file`（它将是一个打开的文件句柄）并打印结果数据结构。注意，我为了演示目的导入了 `pprint()` 函数。

如果你运行前面的代码，你应该看到这个：

```
$ ./wod.py
[('Burpees', 20, 50),
 ('Situps', 40, 100),
 ('Pushups', 25, 75),
 ('Squats', 20, 50),
 ('Pullups', 10, 30),
 ('Hand-stand pushups', 5, 20),
 ('Lunges', 20, 40),
 ('Plank', 30, 60),
 ('Crunches', 20, 30)]
```

我们将使用 `random.sample()` 函数来选择用户指定的 `--num` 个练习。将 `import` `random` 添加到你的程序中，并修改你的 `main` 以匹配以下内容：

```
def main():
    args = get_args()
    random.seed(args.seed)                           ①
    exercises = read_csv(args.file)                  ②
    pprint(random.sample(exercises, k=args.num))     ③
```

① 在调用随机函数之前，始终设置随机种子。

② 读取输入文件。

③ 随机选择指定数量的练习。

现在它应该打印正确的练习数量的随机样本，而不是打印所有练习。此外，如果你的 `random.seed()` 值设置正确，你的采样应该与以下输出完全匹配：

```
$ ./wod.py -s 1
[('Pushups', 25, 75),
 ('Situps', 40, 100),
 ('Crunches', 20, 30),
 ('Burpees', 20, 50)]
```

我们需要遍历样本，并使用 `random.randint()` 函数选择一个单独的“reps”值。第一个练习是俯卧撑，范围是 25 到 75 次：

```
>>> import random
>>> random.seed(1)
>>> random.randint(25, 75)
33
```

如果 `args.easy` 是 `True`，你需要将这个值减半。不幸的是，我们不能有分数的俯卧撑：

```
>>> 33/2
16.5
```

你可以使用 `int()` 函数将数字截断到整数部分：

```
>>> int(33/2)
16
```

### 19.1.6 格式化输出

修改你的程序，直到它能够重现这个输出：

```
$ ./wod.py -s 1
[('Pushups', 56), ('Situps', 88), ('Crunches', 27), ('Burpees', 35)]
```

我们将使用 `tabulate()` 函数从 `tabulate` 模块中格式化这个 `tuple` 值列表为文本表：

```
>>> from tabulate import tabulate
>>> wod = [('Pushups', 56), ('Situps', 88), ('Crunches', 27), ('Burpees', 35)]
>>> print(tabulate(wod))
--------  --
Pushups   56
Situps    88
Crunches  27
Burpees   35
--------  --
```

如果你阅读 `help(tabulate)`，你会看到有一个 `headers` 选项，你可以指定用于标题的字符串列表：

```
>>> print(tabulate(wod, headers=('Exercise', 'Reps')))
Exercise      Reps
----------  ------
Pushups         56
Situps          88
Crunches        27
Burpees         35
```

如果你综合所有这些想法，你应该能够通过提供的测试。

### 19.1.7 处理坏数据

没有测试会给你的程序提供坏数据，但我已经在 19_wod/inputs 目录中提供了几个“坏”CSV 文件，你可能想找出如何处理这些文件：

+   bad-headers-only.csv 格式良好，但没有数据。它只有标题。

+   bad-empty.csv 是空的。也就是说，它是一个零长度的文件，我用 `touch` `bad-empty.csv` 创建的，而且没有任何数据。

+   bad-headers.csv 的标题是大写的，所以“Exercise”而不是“exercise”，“Reps”而不是“reps”。

+   bad-delimiter.tab 使用制表符（`\t`）而不是逗号（`,`）作为字段分隔符。

+   bad-reps.csv 包含不符合 `x-y` 格式或不是数字或整数值的 reps。

一旦你的程序通过了给定的测试，尝试在“坏”文件上运行它，看看你的程序是如何崩溃的。当没有可用的数据时，你的程序应该做什么？当程序遇到坏或缺失的值时，它应该打印错误消息，还是应该安静地忽略错误并只打印可用的数据？这些都是你将在现实生活中遇到的实际问题，由你决定你的程序将做什么。在解决方案之后，我将向你展示我可能处理这些文件的方法。

### 19.1.8 开始编写

好了，别磨蹭了。是时候写这个程序了。每次你发现一个错误时，你必须做 10 个俯卧撑！

这里有一些提示：

+   使用 `csv.DictReader()` 解析输入 CSV 文件。

+   在 `-` 字符上断开 `reps` 字段，将低/高值强制转换为 `int` 值，然后使用 `random.randint()` 在该范围内选择一个随机整数。

+   使用 `random.sample()` 来选择正确的练习数量。

+   使用 `tabulate` 模块将输出格式化为文本表。

## 19.2 解决方案

你感觉怎么样？你成功修改了程序，使其优雅地处理所有不良输入文件了吗？

```
#!/usr/bin/env python3
"""Create Workout Of (the) Day (WOD)"""

import argparse
import csv
import io
import random
from tabulate import tabulate                                            ①

# --------------------------------------------------
def get_args():
    """Get command-line arguments"""

    parser = argparse.ArgumentParser(
        description='Create Workout Of (the) Day (WOD)',
        formatter_class=argparse.ArgumentDefaultsHelpFormatter)

    parser.add_argument('-f',
                        '--file',
                        help='CSV input file of exercises',
                        metavar='FILE',
                        type=argparse.FileType('rt'),                    ②
                        default='exercises.csv')

    parser.add_argument('-s',
                        '--seed',
                        help='Random seed',
                        metavar='seed',
                        type=int,
                        default=None)

    parser.add_argument('-n',
                        '--num',
                        help='Number of exercises',
                        metavar='exercises',
                        type=int,
                        default=4)

    parser.add_argument('-e',
                        '--easy',
                        help='Halve the reps',
                        action='store_true')

    args = parser.parse_args()

    if args.num < 1:                                                     ③
        parser.error(f'--num "{args.num}" must be greater than 0')

    return args

# --------------------------------------------------
def main():
    """Make a jazz noise here"""

    args = get_args()
    random.seed(args.seed)
    wod = []                                                             ④
    exercises = read_csv(args.file)                                      ⑤

    for name, low, high in random.sample(exercises, k=args.num):         ⑥
        reps = random.randint(low, high)                                 ⑦
        if args.easy:                                                    ⑧
            reps = int(reps / 2)
        wod.append((name, reps))                                         ⑨

    print(tabulate(wod, headers=('Exercise', 'Reps')))                   ⑩

# --------------------------------------------------
def read_csv(fh):                                                        ⑪
    """Read the CSV input"""

    exercises = []                                                       ⑫
    for row in csv.DictReader(fh, delimiter=','):                        ⑬
        low, high = map(int, row['reps'].split('-'))                     ⑭
        exercises.append((row['exercise'], low, high))                   ⑮

    return exercises                                                     ⑯

# --------------------------------------------------
def test_read_csv():                                                     ⑰
    """Test read_csv"""

    text = io.StringIO('exercise,reps\nBurpees,20-50\nSitups,40-100')    ⑱
    assert read_csv(text) == [('Burpees', 20, 50), ('Situps', 40, 100)]  ⑲

# --------------------------------------------------
if __name__ == '__main__':
    main()
```

① 导入我们将用于格式化输出表的 tabulate 函数。

② 如果提供了 --file 选项，则必须是一个可读文本文件。

③ 确保 args.num 是一个正数。

④ 将 wod 初始化为空列表。

⑤ 将输入文件读取到练习列表中。

⑥ 随机抽取给定数量的练习。结果将是一个包含三个值的元组的列表，可以直接解包到变量 name 和 low 以及 high 值中。

⑦ 随机选择一个在提供的范围内的 reps 值。

⑧ 如果 args.easy 是 “truthy”，则将 reps 减半。

⑨ 将包含练习名称和 reps 的元组附加到 wod 上。

⑩ 使用 tabulate() 函数将 wod 格式化为一个使用适当标题的文本表。

⑪ 定义一个函数来读取一个打开的 CSV 文件句柄。

⑫ 将练习初始化为空列表。

⑬ 使用 csv.DictReader() 遍历文件句柄，创建一个将第一行的列名与文件其余部分中的字段值结合的字典。使用逗号作为字段分隔符。

⑭ 在 dash 上拆分 “reps” 列，将这些值转换为整数，并分配给 low 和 high 变量。

⑮ 将包含练习名称以及 low 和 high 值的元组附加到 wod 上。

⑯ 将练习列表返回给调用者。

⑰ 定义一个函数，Pytest 将使用它来测试 read_csv() 函数。

⑱ 创建一个包含有效样本数据的模拟文件句柄。

⑲ 验证 read_csv() 是否可以处理有效输入数据。

## 19.3 讨论

程序中近一半的行都在 `get_args()` 函数中！尽管没有什么新内容可以讨论，但我真的想指出，为了验证输入、提供默认值、创建用法说明等，做了多少工作。让我们深入程序，从 `read_csv()` 函数开始。

### 19.3.1 读取 CSV 文件

在本章的早期，我给你留下一行代码，需要拆分 reps 列并转换值为整数。这里有一种方法：

```
def read_csv(fh):
    exercises = []
    for row in csv.DictReader(fh, delimiter=','):
        low, high = map(int, row['reps'].split('-'))        ①
        exercises.append((row['exercise'], low, high))

    return exercises
```

① 在 dash 上拆分 reps 字段，通过 int() 函数映射值，并将它们分配给 low 和 high。

注释行的工作原理如下。假设有一个 reps 值如下：

```
>>> '20-50'.split('-')
['20', '50']
```

我们需要将每个值转换为 `int` 类型，这正是 `int()` 函数要做的。我们可以使用列表推导式：

```
>>> [int(x) for x in '20-50'.split('-')]
[20, 50]
```

但在我看来，`map()` 更短且更容易阅读：

```
>>> list(map(int, '20-50'.split('-')))
[20, 50]
```

由于这会产生正好两个值，我们可以将它们分配给两个变量：

```
>>> low, high = map(int, '20-50'.split('-'))
>>> low, high
(20, 50)
```

### 19.3.2 可能的运行时错误

这段代码做出了许多假设，当数据不符合预期时会导致它失败。例如，如果 reps 字段不包含 dash 会发生什么？它将产生一个值：

```
>>> list(map(int, '20'.split('-')))
[20]
```

当我们尝试将一个值分配给两个变量时，这将导致 *运行时* 异常：

```
>>> low, high = map(int, '20'.split('-'))
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ValueError: not enough values to unpack (expected 2, got 1)
```

如果一个或多个值不能被强制转换为`int`，它将引发异常，而且，同样，你只有在用坏数据运行程序时才会发现这一点：

```
>>> list(map(int, 'twenty-thirty'.split('-')))
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ValueError: invalid literal for int() with base 10: 'twenty'
```

如果记录中没有`reps`字段，比如字段名是大写的情况下，会发生什么？

```
>>> rec = {'Exercise': 'Pushups', 'Reps': '20-50'}
```

然后，字典访问`rec['reps']`将引发异常：

```
>>> list(map(int, rec['reps'].split('-')))
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError: 'reps'
```

只要我们传递格式良好的数据，`read_csv()`函数似乎就能正常工作，但现实世界并不总是给我们干净的数据集。实际上，我的工作中很大一部分是寻找和纠正这类错误。

在本章的早期，我建议你可能使用正则表达式从`reps`字段中提取低值和高值。正则表达式的优点是检查整个字段，确保它看起来是正确的。这里是一个更健壮的`read_csv()`实现方式：

```
def read_csv(fh):
    exercises = []                                           ①
    for row in csv.DictReader(fh, delimiter=','):            ②
        name, reps = row.get('exercise'), row.get('reps')    ③
        if name and reps:                                    ④
            match = re.match('(\d+)-(\d+)', reps)            ⑤
            if match:                                        ⑥
                low, high = map(int, match.groups())         ⑦
                exercises.append((name, low, high))          ⑧

    return exercises                                         ⑨
```

① 将练习初始化为一个空列表。

② 遍历数据的行。

③ 使用 dict.get()函数尝试检索“exercise”和“reps”的值。

④ 检查练习名称和重复次数是否有“真值”。

⑤ 使用正则表达式查找一个或多个数字，后面跟一个破折号，再跟一个或多个数字。使用捕获括号来提取数字。

⑥ 检查是否有匹配项。请记住，re.match()将返回 None 以指示匹配失败。

⑦ 从两个捕获组中提取低值和高值，并通过 int()函数将它们映射为整数，以强制转换字符串值。这是安全的，因为我们使用正则表达式来验证它们看起来像数字。

⑧ 将名称和低值和高值作为一个元组添加到练习中。

⑨ 将练习返回给调用者。如果没有找到有效数据，我们将返回一个空列表。

### 19.3.3 使用 pandas.read_csv()解析文件

许多熟悉统计学和数据科学的人可能会知道 Python 模块`pandas`，它模仿了许多 R 编程语言的思想。我特意选择了函数名`read_csv()`，因为这类似于 R 中内置的函数`read.csv`，而`read.csv`又反过来作为`pandas.read_csv()`函数的模型。R 和`pandas`都倾向于将分隔/CSV 文件中的数据视为“数据框”——一个二维对象，允许你处理数据的列和行。

要运行 using_pandas.py 版本，你需要像这样安装`pandas`：

```
$ python3 -m pip install pandas
```

现在你可以尝试运行这个程序：

```
import pandas as pd

df = pd.read_csv('inputs/exercises.csv')
print(df)
```

你将看到以下输出：

```
$ ./using_pandas.py
             exercise    reps
0             Burpees   20-50
1              Situps  40-100
2             Pushups   25-75
3              Squats   20-50
4             Pullups   10-30
5  Hand-stand pushups    5-20
6              Lunges   20-40
7               Plank   30-60
8            Crunches   20-30
```

学习如何使用`pandas`远远超出了本书的范围。我主要想让你知道，这是一种非常流行的解析分隔文本文件的方法，特别是如果你打算对数据的各个列进行统计分析的话。

### 19.3.4 格式化表格

让我们看看解决方案中包含的`main()`函数。你可能注意到一个运行时异常正在等待发生：

```
def main():
    args = get_args()
    random.seed(args.seed)
    wod = []
    exercises = read_csv(args.file)

    for name, low, high in random.sample(exercises, k=args.num):     ①
         reps = random.randint(low, high)
        if args.easy:
            reps = int(reps / 2)
        wod.append((name, reps))

    print(tabulate(wod, headers=('Exercise', 'Reps')))
```

① 如果 args.num 大于练习中的元素数量，例如 read_csv()返回 None 或空列表，则此行将失败。

如果你使用 bad-headers-only.csv 文件测试给定的解决方案，你会看到这个错误：

```
$ ./wod.py -f inputs/bad-headers-only.csv
Traceback (most recent call last):
  File "./wod.py", line 93, in <module>
    main()
  File "./wod.py", line 62, in main
    for name, low, high in random.sample(exercises, k=args.num):
  File "/Library/Frameworks/Python.framework/Versions/3.8/lib/python3.8/random.py", line 363, in sample
    raise ValueError("Sample larger than population or is negative")
ValueError: Sample larger than population or is negative
```

处理这个问题的一个更安全的方法是检查 `read_csv()` 是否返回足够的数据传递给 `random.sample()`。我们有一些可能的错误：

+   在输入文件中没有找到可用的数据。

+   我们正在尝试从文件中采样过多的记录。

这里是处理这些问题的可能方法。记住，使用字符串值调用 `sys.exit()` 将导致程序将消息打印到 `sys.stderr` 并以值 `1`（错误值）退出：

```
def main():
    """Make a jazz noise here"""

    args = get_args()
    random.seed(args.seed)
    exercises = read_csv(args.file)                               ①

    if not exercises:                                             ②
        sys.exit(f'No usable data in --file "{args.file.name}"')

    num_exercises = len(exercises)
    if args.num > num_exercises:                                  ③
        sys.exit(f'--num "{args.num}" > exercises "{num_exercises}"')

    wod = []                                                       ④
    for name, low, high in random.sample(exercises, k=args.num):
        reps = random.randint(low, high)
        if args.easy:
            reps = int(reps / 2)
        wod.append((name, reps))

    print(tabulate(wod, headers=('Exercise', 'Reps')))
```

① 将输入文件读入 exercises。该函数应仅返回一个列表，可能为空。

② 检查 exercises 是否为“假”，例如空列表。

③ 检查我们是否尝试采样过多的记录。

④ 在我们验证有足够有效数据后继续。

solution2.py 中的版本有这些更新的函数，并且优雅地处理了所有不良输入文件。注意，我将 `test_read_csv()` 函数移动到 unit.py 文件中，因为随着我用各种不良输入进行测试，它变得很长。

你可以运行 `pytest` `-xv` `unit.py` 来运行单元测试。让我们检查 unit.py 以查看更严格的测试方案：

```
import io
from wod import read_csv                                                        ①

def test_read_csv():
    """Test read_csv"""

    good = io.StringIO('exercise,reps\nBurpees,20-50\nSitups,40-100')           ②
    assert read_csv(good) == [('Burpees', 20, 50), ('Situps', 40, 100)]

    no_data = io.StringIO('')                                                   ③
    assert read_csv(no_data) == []

    headers_only = io.StringIO('exercise,reps\n')                               ④
    assert read_csv(headers_only) == []

    bad_headers = io.StringIO('Exercise,Reps\nBurpees,20-50\nSitups,40-100')    ⑤
    assert read_csv(bad_headers) == []

    bad_numbers = io.StringIO('exercise,reps\nBurpees,20-50\nSitups,forty-100') ⑥
    assert read_csv(bad_numbers) == [('Burpees', 20, 50)]

    no_dash = io.StringIO('exercise,reps\nBurpees,20\nSitups,40-100')           ⑦
    assert read_csv(no_dash) == [('Situps', 40, 100)]

    tabs = io.StringIO('exercise\treps\nBurpees\t20-40\nSitups\t40-100')        ⑧
    assert read_csv(tabs) == []
```

① 记住你可以从自己的模块中导入自己的函数到其他程序中。这里我们引入了我们的 read_csv() 函数。如果我们使用了 import wod，我们就可以调用 wod.read_csv()。

② 原始、有效的输入

③ 测试没有任何数据的情况

④ 文件格式正确（正确的头和分隔符），但没有数据

⑤ 标题是大写的，但只期望小写标题。

⑥ 一个无法通过 int() 强制转换为数值的字符串（“forty”）

⑦ 缺少连字符的 “reps” 值（“20”）

⑧ 格式正确且带有正确头部的数据，但使用制表符作为分隔符

## 19.4 进一步学习

|

+   添加一个选项来使用不同的分隔符，或者如果输入文件扩展名为 “.tab”，如 bad-delimiter.tab 文件，则猜测分隔符为制表符。

+   `tabulate` 模块支持许多表格格式，包括纯文本、简单、网格、管道、orgtbl、rst、mediawiki、latex、latex_raw 和 latex_booktabs。添加一个选项来选择不同的 `tabulate` 格式，使用这些作为有效选择。选择一个合理的默认值。

| ![图片](img/19-unnumb-5.png)  |
| --- |

## 摘要

+   `csv` 模块用于解析分隔文本数据，如 CSV 和制表符分隔的文件。

+   表示数字的文本值必须使用 `int()` 或 `float()` 转换为数值，才能在程序内部用作数字。

+   `tabulate` 模块可以用来创建文本表格，以格式化表格输出。

+   必须非常小心地预测和处理不良和缺失的数据值。测试可以帮助你想象出你的代码可能会失败的所有方式。

* * *

1 请参阅巴里·施瓦茨的《更多并不总是更好》（[`hbr.org/2006/06/more-isnt-always-better`](https://hbr.org/2006/06/more-isnt-always-better)）。他指出，给人们提供的选项数量增加实际上会带来更多的困扰和不满，无论做出何种选择。想象一下一家有三种口味的冰淇淋店：巧克力、香草和草莓。如果你选择了巧克力，你可能会对那个选择感到满意。现在想象一下，这家店有 60 种冰淇淋口味，包括 20 种不同的水果奶油和冰沙，以及从 Rocky Road 到 Fudgetastic Caramel Tiramisu Ripple 的 12 种不同的巧克力品种。现在当你选择“巧克力”口味时，你可能会因为错过了其他 11 种可以选择的口味而感到后悔。有时，没有选择本身就能带来一种平静感。称之为宿命论或其他什么都可以。
