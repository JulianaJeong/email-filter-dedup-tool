# Email Filter & Dedup Tool / 邮箱筛选去重工具

A local browser-based tool for validating, filtering and deduplicating email addresses in Excel / CSV files.

一个本地浏览器版邮箱筛选去重工具，用于处理 Excel / CSV 文件中的邮箱字段。

## Features / 功能

- Runs locally in the browser; files are not uploaded
- No Excel / WPS macro required
- Supports `.xlsx`, `.xlsm`, `.csv`, and partially supports `.xls`
- Validates emails using common local rules
- Deduplicates emails case-insensitively
- Keeps the first occurrence of duplicated emails
- Keeps the original file unchanged
- Exports a new Excel result file
- Provides Chinese and English interfaces

---

- 本地浏览器执行，文件不会上传
- 不依赖 Excel / WPS 宏
- 支持 `.xlsx`、`.xlsm`、`.csv`，部分支持 `.xls`
- 按常用本地规则校验邮箱
- 按小写邮箱去重
- 重复邮箱保留第一次出现的记录
- 不修改原始文件
- 导出新的 Excel 结果文件
- 提供中文和英文界面

## How to use / 如何使用

Open:

```text
Start_Here.html
```

Then choose Chinese or English.

也可以直接打开：

```text
Start_Here.html
```

然后选择中文或英文。

Direct links / 直接入口：

```text
邮箱筛选去重工具.html          中文版
Email_Filter_Dedup_Tool.html  English version
```

## Output / 输出结果

The generated Excel file contains two sheets:

```text
Original Data / 原始数据
Final Result / 最终结果
```

### Original Data / 原始数据

Keeps all original rows and adds:

```text
Email Status / 邮箱处理结果
Status Note / 处理备注
```

### Final Result / 最终结果

Contains valid and deduplicated rows.

Cell `A2` contains all valid unique emails joined by English commas.

`A2` 单元格会生成所有有效去重邮箱，邮箱之间只用英文逗号分隔。

## Folder structure / 目录结构

```text
excel_email_filter_web/
├── Start_Here.html
├── 邮箱筛选去重工具.html
├── Email_Filter_Dedup_Tool.html
├── 使用说明.md
├── README_EN.md
├── README.md
├── 第三方库说明.md
├── lib/
│   └── xlsx.full.min.js
└── samples/
    └── 测试数据.xlsx
```

## Third-party library / 第三方库

This tool uses SheetJS Community Edition to read and write Excel files locally in the browser.

本工具使用 SheetJS Community Edition 在浏览器本地读取和生成 Excel 文件。

See:

```text
第三方库说明.md
```

## Notes / 注意事项

Because this tool runs offline, it does not verify whether an email account actually exists and does not check MX records.

因为工具不联网，所以不会验证邮箱账号是否真实存在，也不会查询域名 MX 记录。
