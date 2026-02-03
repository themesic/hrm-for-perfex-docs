# 📊 Dashboard

The HRM Dashboard provides an at-a-glance overview of your workforce and key metrics.

**Path:** `Admin` → **HRM** → **Dashboard** (or `admin/hrm`)

---

## 📈 Dashboard Widgets

### Quick Stats (Top Row)

| Widget | Description |
|--------|-------------|
| **Total Staff** | Total number of active staff members |
| **New Staff for Month** | Staff hired in the current month |
| **Working** | Count of staff with "working" status |
| **Overdue Contract** | Contracts that have passed their end date |
| **Expiring Contract** | Contracts nearing expiration |
| **Birthday This Month** | Staff with birthdays in the current month |

---

## 📉 Charts

The dashboard displays several **Highcharts** visualizations:

### 1. Staff Chart by Age
- **Type:** Variable pie chart
- **Data:** Distribution of staff by age groups
- **Use:** Understand workforce demographics

### 2. Contract Type Chart
- **Type:** Variable pie chart
- **Data:** Staff count per contract type
- **Use:** See contract type distribution

### 3. Staff Chart by Department
- **Type:** Variable pie chart
- **Data:** Staff count per department
- **Use:** Department size overview

### 4. Staff Chart by Jobs
- **Type:** Variable pie chart
- **Data:** Staff count per job position
- **Use:** Job position distribution

### 5. Staff Status by Months
- **Type:** Line/area chart
- **Data:** Staff status changes over months (hired, left, etc.)
- **Use:** Track workforce trends over time

### 6. Staff Changes by Seniority
- **Type:** Column chart
- **Data:** Hired vs. left staff by tenure/seniority band
- **Use:** Analyze turnover by seniority

---

## 🔗 Clickable Charts

Some chart segments are **clickable** and link to filtered staff lists (e.g. by department or status) for quick navigation.

---

## 📱 Access

- **Permission required:** `hrm` → **View**
- **URL:** `admin/hrm`
