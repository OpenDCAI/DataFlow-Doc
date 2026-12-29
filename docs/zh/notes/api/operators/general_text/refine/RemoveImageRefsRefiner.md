---
title: RemoveImageRefsRefiner
createTime: 2025/10/09 17:09:04
permalink: /zh/api/operators/general_text/refine/removeimagerefsrefiner/
---

## 概述

`RemoveImageRefsRefiner` 清理提取文本中的本地图片占位符及部分中文图注。它逐行处理指定列，保留行和其他列，将结果写回输出数据的同名列。删除标记后，周围的空格和换行保留。

## 用法

初始化无需参数。`run(storage, input_key)` 接收一个 `DataFlowStorage` 实例和一个字符串列的列名，返回 `[input_key]`。请先处理缺失值和非字符串单元格，否则该步骤可能抛出 `TypeError`。

将以下内容保存为 `input.jsonl`，每行一条记录。

```json
{"text":"Normal text without references"}
{"text":"See figure ![](images/abc123.jpg) for details"}
{"text":"图 1-2：示例图片说明"}
{"text":"See ![](images/cat(1).png) and [data](0123456789abcdef.json)."}
{"text":"(See ![](images/a.png and [docs](guide.md) for details)"}
```

```python
from dataflow.operators.general_text import RemoveImageRefsRefiner
from dataflow.utils.storage import FileStorage

storage = FileStorage(first_entry_file_name="input.jsonl", file_name_prefix="images")
keys = RemoveImageRefsRefiner().run(storage=storage.step(), input_key="text")
result = storage.step().read("dataframe")
```

## 输出

示例中 `keys` 为 `["text"]`，`result` 中的记录如下。

```json
{"text":"Normal text without references"}
{"text":"See figure  for details"}
{"text":""}
{"text":"See  and [data](0123456789abcdef.json)."}
{"text":"(See ![](images/a.png and [docs](guide.md) for details)"}
```

最后一条记录里的图片引用缺少右括号。算子保留了后面的链接和正文。

## 匹配范围与限制

- 主要匹配 `![](images/...)` 形式的本地图片，要求替代文本为空且路径以常见图片扩展名结尾。支持 `cat(1).png` 这样的单层括号和转义括号。带替代文本的图片、远程 URL、含未转义空格的路径及 HTML 图片标签不在此规则的匹配范围内。
- 为兼容被切分的文本，算子还会删除文本末尾的 `![](images/` 加十六进制字符，以及文本开头形如 `0123456789abcdef.jpg)` 的残片。后一种要求至少 16 个十六进制字符和受支持的图片扩展名。
- 算子使用正则表达式，不区分正文和代码示例。已有规则还会删除形如 `图 1-2：示例图片说明` 的片段、连续五个及以上的部分中文数字字符，以及 `□`、`&#247;` 等特殊标记。处理含图注、数学表达式或代码的文本前，请先抽样检查。
