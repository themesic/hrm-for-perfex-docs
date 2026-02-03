# 🏆 Performance Management

Track performance reviews and goals (OKRs/KPIs) for your staff.

**Path:** `Admin` → **HRM** → **Performance Management**  
**URL:** `admin/hrm/performance`  
**Permission:** HRM View (Edit for add/edit/delete)

---

## 📋 Overview

The Performance Management module includes:
- **Performance Reviews** – Periodic reviews with ratings and notes
- **Performance Goals** – OKRs/KPIs with target dates and status

---

## 🔄 User Flow

### 1. Add Performance Review

1. Go to **HRM** → **Performance Management**
2. Click **Add Performance Review** button
3. Fill in:
   - **Staff** (required)
   - **Review period** (e.g. "Q1 2024")
   - **Review date**
   - **Rating** (numeric)
   - **Notes**
4. Click **Submit**

---

### 2. Edit Performance Review

1. Click the **pencil** icon next to a review
2. Modal opens with data loaded via `get_performance_review`
3. Update fields and **Submit**

---

### 3. Delete Performance Review

1. Click the **delete** icon next to a review
2. Confirm deletion

---

### 4. Add Performance Goal

1. Click **Add Performance Goal** button
2. Fill in:
   - **Staff** (required)
   - **Title** (required)
   - **Description**
   - **Target date**
   - **Status** (pending / in_progress / completed)
3. Click **Submit**

---

### 5. Edit Performance Goal

1. Click the **pencil** icon next to a goal
2. Modal opens with data loaded via `get_performance_goal`
3. Update fields (including status) and **Submit**

---

### 6. Delete Performance Goal

1. Click the **delete** icon next to a goal
2. Confirm deletion

---

## 📊 Reviews Table

| Column | Description |
|--------|-------------|
| Staff | Staff member name |
| Review Period | e.g. Q1 2024 |
| Review Date | Date of review |
| Rating | Numeric rating |
| Options | Edit, Delete |

---

## 📊 Goals Table

| Column | Description |
|--------|-------------|
| Staff | Staff member name |
| Title | Goal title |
| Target Date | Due date |
| Status | pending / in_progress / completed |
| Options | Edit, Delete |

---

## ⚙️ Technical Details

- **Controller:** `performance()`, `get_performance_review($id)`, `get_performance_goal($id)`, `performance_review_save()`, `performance_goal_save()`, `delete_performance_review($id)`, `delete_performance_goal($id)`, `performance_review_add()`
- **Tables:** `hrm_performance_reviews`, `hrm_performance_goals`
- Goals support status: **pending**, **in_progress**, **completed**

---

## 🔗 Related

- [Staff Management](staff-management.md)
- [HR Reports](hr-reports.md)
