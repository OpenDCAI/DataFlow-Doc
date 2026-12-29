---
title: RemoveImageRefsRefiner
createTime: 2025/10/09 17:09:04
permalink: /zh/api/operators/general_text/refine/removeimagerefsrefiner/
---

## 概述

`RemoveImageRefsRefiner` 清理提取文本中的本地 Markdown 图片占位符和部分被截断的图片引用，保留图注和正文中的图号。它逐行处理指定列，将结果写回同名列，保留所有行和其他列。图片标记周围的空格和换行保持不变。

## 用法

初始化无需参数。`run(storage, input_key)` 接收一个 `DataFlowStorage` 实例和一个字符串列的列名，返回 `[input_key]`。请先处理缺失值和非字符串单元格，否则该步骤可能抛出 `TypeError`。

将以下内容保存为 `input.jsonl`，每行一条记录。

```json
{"text":"Normal text without references"}
{"text":"See figure ![](images/abc123.jpg) for details"}
{"text":"图 1-2：示例图片说明"}
{"text":"![](images/model.png) 图 2-3：模型 A 与模型 B"}
{"text":"订单号一二三四五六七，见图 1-2：系统架构。"}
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
{"text":"图 1-2：示例图片说明"}
{"text":" 图 2-3：模型 A 与模型 B"}
{"text":"订单号一二三四五六七，见图 1-2：系统架构。"}
{"text":"See  and [data](0123456789abcdef.json)."}
{"text":"(See ![](images/a.png and [docs](guide.md) for details)"}
```

最后一条记录里的图片引用缺少右括号。算子保留了后面的链接和正文。

## 匹配范围与限制

- 主要匹配 `![](images/...)` 形式的本地图片，要求替代文本为空且路径以常见图片扩展名结尾。支持 `cat(1).png` 这样的单层括号和转义括号。带替代文本的图片、远程 URL、含未转义空格的路径及 HTML 图片标签不在此规则的匹配范围内。
- 为兼容被切分的文本，算子还会删除文本末尾的 `![](images/` 加十六进制字符，以及文本开头形如 `0123456789abcdef.jpg)` 的残片。后一种要求至少 16 个十六进制字符和受支持的图片扩展名。
- 无论图注独占一行，还是与图片标记在同一行，算子都会保留图注文字。以图号开头的题干也会保留。
- 规则仍会匹配代码示例中的图片标记。普通中文数字、`□`、`&#247;` 和 Unicode 码点名称本身不会触发清理。
