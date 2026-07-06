# Email Filter & Dedup Tool — Local Browser Version

## What this tool does

This tool does not rely on Excel or WPS macros. It treats Excel files as data files and processes them locally in your browser.

It can:

- Validate an email column using common email rules
- Remove invalid emails
- Deduplicate emails case-insensitively
- Keep the first occurrence of each email
- Keep the original file unchanged
- Generate a new Excel result file

Files are processed locally in the browser. They are not uploaded.

## Files

Keep this folder structure unchanged:

```text
excel_email_filter_web/
├── 邮箱筛选去重工具.html          Chinese version
├── Email_Filter_Dedup_Tool.html  English version
├── 使用说明.md                   Chinese instructions
├── README_EN.md                  English instructions
├── lib/
│   └── xlsx.full.min.js
└── samples/
    └── 测试数据.xlsx
```

Do not send only the HTML file. The `lib` folder is required.

## Supported file types

Recommended:

```text
.xlsx
.xlsm
.csv
```

Partially supported:

```text
.xls
```

If an old `.xls` file cannot be read correctly, save it as `.xlsx` first using Excel or WPS.

## How to use

1. Open `Email_Filter_Dedup_Tool.html` in a browser.
2. Click `Choose File` and select the Excel / CSV file.
3. Select the sheet.
4. Select the email column.
5. Keep `First row is header` checked if the first row contains column names.
6. Click `Process and Download Result`.
7. A new Excel result file will be downloaded.

Recommended browsers:

- Chrome
- Edge
- Safari

## Output sheets

The downloaded Excel file contains two sheets.

### 1. Original Data

This sheet contains the original rows, plus two additional columns:

```text
Email Status
Status Note
```

`Email Status` will be:

```text
Kept
Removed
```

If a row is removed, `Status Note` explains why, for example:

```text
Missing @
Duplicate email
Domain is missing a dot
Top-level domain is not in the built-in common list
```

### 2. Final Result

This sheet contains the final valid and deduplicated result.

- Cell `A2`: all valid unique emails joined by English commas
- Below the summary: the final kept rows
- Additional columns: `Normalized Email`, `Original Row Number`

Example of `A2`:

```text
a@example.com,b@example.com,c@example.com
```

## Validation rules

The tool uses local common email rules:

- Must contain exactly one `@`
- The parts before and after `@` cannot be empty
- Spaces, Chinese characters and obviously invalid characters are not allowed
- Domain must contain a dot
- Domain labels cannot start or end with a hyphen
- Top-level domain must be in the built-in common TLD list
- Duplicates are detected using lowercase emails; the first occurrence is kept

Because the tool is offline, it does not verify whether an email account actually exists and does not check MX records.

## How to share with others

Send the entire folder or the zip package:

```text
邮箱筛选去重工具_本地版.zip
```

The recipient should unzip it and open one of the following:

```text
邮箱筛选去重工具.html          Chinese version
Email_Filter_Dedup_Tool.html  English version
```
