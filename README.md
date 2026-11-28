# 教具脚本优化后的源码断点与续演

这里保存用于办公室和课堂联调的虚构数据。samples/lesson.txt 是源文本，samples/records.json 是配套输入，样本编号和所有动作均为模拟。

## 资料契约

源行号从 1 开始，call 在同一轮的调用次序内从 1 起。bookmarked 的阶段 pre_emit 和 post_emit 分别在一次提示之前、之后。回执记录中的 e 编号由模拟显示端发出。续演可以读冻结的回执与作品，不会通过本地检查工具发送提示。

## 读取资料

使用 Python 3.11 或更新版本，程序只使用标准库。在根目录运行 `python3 -m unittest -v` 检查交接工具和样本。运行 `python3 source_bundle.py` 可查看源行数与输入项，增加 --source 可原样查看源文本。第一个可选位置参数接受另一份具有同样结构的目录。bundle.json 记录源文本和数据文件的 SHA-256。
