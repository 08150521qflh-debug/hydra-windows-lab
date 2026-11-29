Hydra 本地运行环境 · Windows x64

先将整个 ZIP 解压到可写文件夹，再打开其中的 Hydra 文件夹。程序通过随包提供的 QEMU、Ubuntu、OpenSSH 和已编译的 Hydra 离线运行。首次启动虚拟机需要稍等片刻。

一、运行单个演示
双击 Hydra 文件夹内的 Run-Hydra.cmd。默认输入 multoshl.opt 将 8 位整数乘 2 改为左移 1 位。终端出现 Generalized (profit=1) 和 Hydra exit code: 0 表示本例成功输出规则。输出显示乘数可推广为 2 的幂 C1，对应的移位量为 log₂(C1)。完整输出保存在 Hydra 文件夹的 run-日期时间.log 中。

二、批量运行论文表 2 的 40 个样例
打开 Hydra 下的“表2实验”，双击 Run-40.cmd。启动器只开启一次虚拟机，依次读取 cases 中按 LLVM issue 编号命名的 40 个 .opt 文件。双击时每例最多运行 10 秒，与随包结果的设置相同。机器负载等因素可能影响超时数。
若需放宽到每例 600 秒，在“表2实验”文件夹打开 PowerShell 并执行
    .\Run-40.cmd 600
批量命令为 hydra -souper-debug-level=2，使用默认位宽检查。限时按虚拟机内经过的时间计算。每次运行都会在“表2实验”中新建 results-日期时间 文件夹。

三、查看结果
随包保留的本地实测结果位于 Hydra\表2实验\results-20261129-095554。打开 summary.csv 可查看每个样例的编号、状态、退出码、规则输出标记、耗时和限时。同名 .log 对应单个样例的运行输出；超时前没有输出时，日志可能为空。
每例限时 10 秒的这轮实验共 40 例：20 例正常退出且输出泛化规则（50%），11 例超时，9 例出错（8 例断言中止，1 例输入解析错误）。
printed_rule 表示正常退出并打印 Generalized 规则，timeout 表示达到时限，error 表示其他非零退出，no_rule_header 表示正常退出但未发现规则标题。50% 是这次快速运行的规则输出率。原论文的 30/40 衡量完整泛化，两项指标口径不同。

四、版本与输入来源
Hydra 源码提交 1813fd35db23e68cb32cb6d5b528594c49e5343c
https://github.com/manasij7479/hydra/tree/1813fd35db23e68cb32cb6d5b528594c49e5343c
样例来自作者的 LLVM issue 集合，按论文表 2 选取相应输入，并移除附带的示例输出。
https://github.com/manasij7479/generalization-examples-llvm-issues
https://users.cs.utah.edu/~regehr/generalization-oopsla24.pdf
