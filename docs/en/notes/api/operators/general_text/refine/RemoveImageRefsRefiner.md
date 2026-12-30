---
title: RemoveImageRefsRefiner
createTime: 2025/10/09 16:52:48
permalink: /en/api/operators/general_text/refine/removeimagerefsrefiner/
---

## Overview

`RemoveImageRefsRefiner` removes local Markdown image placeholders and certain truncated image references from extracted text. It preserves captions and figure numbers in the text. It processes one column, writes the result under the same column name, and keeps all rows and other columns. Spaces and line breaks around a removed image stay in place.

## Usage

The constructor takes no arguments. `run(storage, input_key)` takes a `DataFlowStorage` instance and the name of a string column. It returns `[input_key]`. Handle missing and non-string values first, as they can raise a `TypeError`.

Save the following records as `input.jsonl`, one per line.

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

## Output

In this example, `keys` is `["text"]` and `result` contains the following records.

```json
{"text":"Normal text without references"}
{"text":"See figure  for details"}
{"text":"图 1-2：示例图片说明"}
{"text":" 图 2-3：模型 A 与模型 B"}
{"text":"订单号一二三四五六七，见图 1-2：系统架构。"}
{"text":"See  and [data](0123456789abcdef.json)."}
{"text":"(See ![](images/a.png and [docs](guide.md) for details)"}
```

The last image reference lacks a closing parenthesis. The following link and prose stay intact.

## Scope and limitations

- The main rule matches local images of the form `![](images/...)` with empty alt text and a common image extension. It supports one level of parentheses, as in `cat(1).png`, and escaped parentheses. This rule excludes images with alt text, remote URLs, paths with unescaped spaces, and HTML image tags.
- For text split across records, the operator also removes `![](images/` followed by hex digits at the end of a record. At the start of a record it removes fragments such as `0123456789abcdef.jpg)` with at least 16 hex digits and a supported image extension.
- Captions stay intact whether they appear on their own line or alongside an image placeholder. Questions that start with a figure number are also preserved.
- Image patterns can still match inside code examples. Chinese numerals, `□`, `&#247;` and Unicode code point labels alone do not trigger removal.
