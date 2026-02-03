# 👋 Layoff Management

Record staff layoffs and manage layoff checklists for offboarding.

**Path:** `Admin` → **HRM** → **Layoff Management**  
**URL:** `admin/hrm/layoff`  
**Permission:** HRM View (Edit for add)

---

## 📋 Overview

The Layoff Management module allows you to:
- **Record** staff layoffs with date and reason
- Use a **layoff checklist** (configured in Settings) for offboarding steps
- Generate **layoff reports** (via HR Reports)

---

## 🔄 User Flow

### 1. Configure Layoff Checklist

**Path:** `Settings` → **HRM** → **Layoff Checklist**  
**URL:** `admin/hrm/setting?group=layoff_checklist`

1. Add checklist items (e.g. Return laptop, Exit interview, Hand over keys)
2. Each item has **name**, **description**, **sort order**
3. These items guide the offboarding process

---

### 2. Add Layoff Record

1. Go to **HRM** → **Layoff Management**
2. Click **Add** button
3. Fill in:
   - **Staff** (required)
   - **Layoff date**
   - **Reason** (textarea)
4. Click **Submit**

---

## 📊 Layoff Records Table

| Column | Description |
|--------|-------------|
| Staff | Staff member name |
| Layoff Date | Date of layoff |
| Reason | Layoff reason (truncated) |

---

## 📈 Reports

The **Report Layoff Staff** report (HR Reports) shows layoff data for analysis.

**URL:** `admin/hrm/reports/layoff_staff`

---

## ⚙️ Technical Details

- **Controller:** `layoff()`, `layoff_add()`
- **Settings:** Layoff checklist items in `admin/hrm/setting?group=layoff_checklist`
- **Table:** `hrm_layoff_records`
- **Checklist:** `hrm_layoff_checklist`

---

## 🔗 Related

- [Settings](settings.md) – Layoff Checklist
- [HR Reports](hr-reports.md) – Report Layoff Staff
- [Onboarding](onboarding.md) – Reverse process for new hires
