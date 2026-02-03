# 📊 Custom Reports

Build and generate custom HR reports with flexible filters and formats.

**Path:** `Admin` → **HRM** → **Custom Reports**  
**URL:** `admin/hrm/custom_reports`  
**Permission:** HRM View

---

## 📋 Overview

The Custom Reports module allows you to:
- Select a **report type**
- Choose **output format** (HTML or CSV)
- **Generate** the report on demand
- View results inline (HTML) or download (CSV)

---

## 🔄 User Flow

1. Go to **HRM** → **Custom Reports**
2. Select **Report Type** from dropdown:
   - **Staff List** – All staff
   - **Staff by Department** – Staff grouped by department
   - **Staff by Position** – Staff grouped by job position
   - **Contracts Summary** – Contract overview
   - **Training Summary** – Training records summary
3. Select **Format**:
   - **HTML** – Display in page
   - **CSV** – Download as CSV file
4. Click **Generate**
5. For HTML: results appear in `#custom_report_output`
6. For CSV: new tab opens with file download

---

## 📊 Report Types

| Report Type | Description |
|-------------|-------------|
| Staff List | Full list of staff with key fields |
| Staff by Department | Staff grouped by department |
| Staff by Position | Staff grouped by job position |
| Contracts Summary | Contract counts, types, status |
| Training Summary | Training records by staff/type |

---

## ⚙️ Technical Details

- **Controller:** `custom_reports()`, `custom_report_generate()`
- **Form:** POST to `hrm/custom_report_generate`
- **AJAX:** For HTML format, form is submitted via AJAX; result is injected into `#custom_report_output`
- **CSV:** Form submits with `target="_blank"` for download

---

## 🔗 Related

- [HR Reports](hr-reports.md) – Built-in reports
- [Staff Management](staff-management.md)
- [Contracts](contracts.md)
- [Training](training.md)
