# Smart SQL for SSMS

<p align="center">
  <img src="images/SQLToExcelIcon_128.png" alt="Smart SQL icon" width="96">
</p>

<p align="center">
  <strong>Export SQL query results beautifully — or edit data inline like Excel — directly inside SQL Server Management Studio.</strong>
</p>

<p align="center">
  <a href="http://smartsql.comtools.cn/">Official Website</a> ·
  <a href="index.html">Landing Page</a> ·
  <a href="#download">Download</a> ·
  <a href="http://smartsql.comtools.cn/#pricing">Pricing</a>
</p>

---

## Overview

**Smart SQL for SSMS** (Smart Export + Smart Update) is a lightweight plugin for SQL Server Management Studio. It helps database developers and DBAs:

- **Export** query results to polished **Excel**, **HTML**, **CSV**, and **image** files — with style templates, data masking, and a rich preview grid.
- **Edit** query results **like Excel** — filter, sort, add/delete rows, and write **INSERT / UPDATE / DELETE** changes back to SQL Server without leaving SSMS.

No context switching. No subscription required to try the full feature set. Works **offline** — your data stays on your machine.

> **Official site:** [smartsql.comtools.cn](http://smartsql.comtools.cn/) — documentation, pricing, and support.

---

## Smart Export

One-click, presentation-ready exports from any SQL query result.

| Feature | Description |
|---------|-------------|
| **Excel Export** | Formatted spreadsheets with zebra stripes, filters, and templates |
| **HTML Export** | Shareable HTML reports — double-click to open in a browser |
| **Image Export** | High-quality grid snapshots for documentation and sharing |
| **Style Templates** | Seven built-in themes with live preview |
| **Data Masking** | Mask sensitive columns before export |
| **SSMS Integration** | Right-click any result grid to export instantly |

<p align="center">
  <img src="images/main/export-main.png" alt="Export to Excel, HTML, and image" width="720">
</p>

---

## Smart Update

Excel-like inline editing with write-back to SQL Server.

| Feature | Description |
|---------|-------------|
| **Grid Editing** | Modify cells, add rows, delete records in the result grid |
| **Write Back** | Auto-generate and execute INSERT, UPDATE, DELETE statements |
| **Object Explorer** | Right-click any table to open with SQL pre-filled |
| **Change Tracking** | Modified, new, and saved rows are color-coded |
| **Filters & Sort** | Filter and sort columns without leaving the grid |
| **Script Generation** | Generate WHERE, IN, and DML scripts from selections |

<p align="center">
  <img src="images/main/update.png" alt="Smart Update inline editing" width="720">
</p>

---

## Screenshots

<details>
<summary><strong>Smart Export</strong></summary>

| | |
|---|---|
| Export editor | <img src="images/smart-export/editor.png" width="400"> |
| Excel export | <img src="images/smart-export/Export_excel.png" width="400"> |
| Style presets | <img src="images/smart-export/Style_Preview.png" width="400"> |
| Data masking | <img src="images/smart-export/Data_Masking.png" width="400"> |
| Header filters | <img src="images/smart-export/Header_filter.png" width="400"> |
| Right-click export | <img src="images/main/export-right-click.png" width="400"> |

</details>

<details>
<summary><strong>Smart Update</strong></summary>

| | |
|---|---|
| Add rows | <img src="images/smart-update/add.png" width="400"> |
| Edit cells | <img src="images/smart-update/update-some.png" width="400"> |
| Delete rows | <img src="images/smart-update/delete_rows.png" width="400"> |
| Column filters | <img src="images/smart-update/filter.png" width="400"> |
| SSMS table context menu | <img src="images/smart-update/Right click ssms table name.png" width="400"> |

</details>

---

## Download

| Package | File | Description |
|---------|------|-------------|
| **Windows Installer** (recommended) | [SQLToExcelSetup.exe](Release/SQLToExcelSetup.exe) | Guided setup with dependencies |
| **VSIX Extension** | [SQLToExcel.vsix](Release/SQLToExcel.vsix) | Install via SSMS Extension Manager |

### Installation

1. Download **SQLToExcelSetup.exe** from the [Release](Release/) folder.
2. Run the installer **as Administrator**.
3. Restart **SQL Server Management Studio**.
4. Open **Smart Export** from the SSMS menu, or right-click a result grid / table in Object Explorer.

**Requirements:** SQL Server Management Studio 18+ (SSMS 19 / 20 recommended).

---

## Quick Start

### Smart Export

1. Write or select SQL in a query window.
2. Open **Smart Export** from the SSMS menu.
3. Execute the query, preview results, and export to Excel, HTML, CSV, or image.

### Smart Update

1. Right-click a table in **Object Explorer** → **Smart Update**, or open Smart Update and enter SQL.
2. Edit cells, add rows, or delete records in the grid.
3. Save changes — INSERT / UPDATE / DELETE scripts are generated and executed automatically.

---

## Pricing

| Plan | Price | Highlights |
|------|-------|------------|
| **Free** | $0 | Full functionality, 15-day trial, all export formats |
| **Pro** | $9.90/year | Continued updates and support |
| **Lifetime** | $19.90 one-time | All future updates, priority support |

Purchase and license management: **[smartsql.comtools.cn](http://smartsql.comtools.cn/#pricing)**

---

## FAQ

**Do I need internet access?**  
No. Smart SQL works fully offline.

**Can I use it commercially?**  
Yes. See the [official site](http://smartsql.comtools.cn/) for license terms.

**What SSMS versions are supported?**  
SSMS 18 and later (19 / 20 recommended).

---

## About ComTools

ComTools develops productivity tools for SQL Server developers and database professionals. Our mission is to simplify data export, editing, and management workflows inside SQL Server Management Studio.

- **Website:** [smartsql.comtools.cn](http://smartsql.comtools.cn/)
- **Chinese site:** [comtools.cn/SmartSql](https://comtools.cn/SmartSql)

---

## License

This repository hosts the public release builds and promotional materials. Software licensing is managed through the [official website](http://smartsql.comtools.cn/).
