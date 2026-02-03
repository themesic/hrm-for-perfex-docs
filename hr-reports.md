# 📈 HR Reports

Built-in HR reports for layoff, salary changes, seniority, and more.

**Path:** `Admin` → **HRM** → **HR Reports**  
**URL:** `admin/hrm/reports`  
**Permission:** HRM View

---

## 📋 Overview

The HR Reports module provides quick access to predefined reports:

| Report | Description | URL |
|--------|-------------|-----|
| **Report Layoff Staff** | Staff who have been laid off | `admin/hrm/reports/layoff_staff` |
| **Report Salary Changes** | Salary change history | `admin/hrm/reports/salary_changes` |
| **Report Seniority Changes** | Seniority/tenure analysis | `admin/hrm/reports/seniority_changes` |
| **Report Monthly Changes** | Monthly headcount changes | `admin/hrm/reports/monthly_changes` |
| **Report Qualifications** | Staff qualifications/training summary | `admin/hrm/reports/qualifications` |

---

## 🔄 User Flow

1. Go to **HRM** → **HR Reports**
2. Click one of the report buttons
3. Report page opens with filters (if any) and data table
4. Export or print as needed (depends on implementation)

---

## 📊 Report Details

### Report Layoff Staff
- Lists staff with layoff records
- Layoff date, reason
- Useful for turnover analysis

### Report Salary Changes
- Tracks salary changes over time
- Useful for compensation analysis

### Report Seniority Changes
- Staff tenure/seniority bands
- Hired vs. left by seniority (also shown on Dashboard chart)

### Report Monthly Changes
- Monthly headcount (hired, left)
- Workforce trends

### Report Qualifications
- Staff training and qualifications
- Compliance and skills overview

---

## ⚙️ Technical Details

- **Controller:** `reports($type)` – Type can be `layoff_staff`, `salary_changes`, `seniority_changes`, `monthly_changes`, `qualifications`
- Reports use HRM model methods to fetch data
- Output is typically HTML table; some may support CSV/PDF export

---

## 🔗 Related

- [Custom Reports](custom-reports.md) – Build custom reports
- [Dashboard](dashboard.md) – Charts (seniority, etc.)
- [Layoff Management](layoff-management.md)
