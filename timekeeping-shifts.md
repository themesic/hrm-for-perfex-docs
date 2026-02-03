# ⏰ Timekeeping & Shifts

Manage work shifts, day-off allocations, and timekeeping data for staff.

**Path:** `Admin` → **HRM** → **Timekeeping**  
**URL:** `admin/hrm/timekeeping`  
**Permission:** Administrator only

---

## 📋 Overview

The Timekeeping module includes:

1. **Manage Timekeeping** – View and edit timekeeping records
2. **Allocate Shiftwork** – Assign shifts to staff
3. **Table Shiftwork** – View shift schedule
4. **Manage Day Off** – Configure public holidays and day-off types

---

## 📑 Timekeeping Tabs

### 1. Manage Timekeeping

**URL:** `admin/hrm/timekeeping` (default)

**Purpose:** View and manage daily timekeeping records (check-in/check-out, hours worked).

**User Flow:**
1. Select **month** and **year**
2. View timekeeping grid (Handsontable) with staff and dates
3. Edit values directly (if permitted)
4. Data can feed into **Payroll** for salary calculation

---

### 2. Allocate Shiftwork

**URL:** `admin/hrm/timekeeping?group=allocate_shiftwork`

**Purpose:** Assign shift schedules to staff.

**User Flow:**
1. Select staff and shift
2. Set date range for the allocation
3. Save allocation
4. Staff see their assigned shifts in the schedule

---

### 3. Table Shiftwork

**URL:** `admin/hrm/timekeeping?group=table_shiftwork`

**Purpose:** View the shift schedule in a table/grid format.

**Features:**
- See who is working which shift on which date
- Filter by date range, staff, or shift type

---

### 4. Manage Day Off

**URL:** `admin/hrm/timekeeping?group=manage_dayoff`

**Purpose:** Define public holidays and day-off types.

**User Flow:**
1. Add **day off** records (e.g. public holidays)
2. Set **date** and **description**
3. These days are excluded from working days in calculations
4. Delete or edit day-off records as needed

**Actions:**
- ➕ Add day off
- ✏️ Edit day off
- 🗑️ Delete day off

---

## 🔧 Shifts Management

**URL:** `admin/hrm/shifts`

**Purpose:** Create and manage shift types (e.g. Morning, Evening, Night).

**User Flow:**
1. Add shift with **name** and **time range**
2. Shifts can be assigned to staff via **Allocate Shiftwork**
3. Edit or delete shifts as needed

**Controller methods:**
- `get_data_edit_shift($id)` – Load shift for editing
- `delete_shift($id)` – Remove shift

---

## 📊 Integration with Payroll

Timekeeping data (hours worked, overtime, etc.) can be used in:
- **Payroll** – For calculating salary based on attendance
- **Reports** – For attendance and overtime reports

---

## 🔗 Related

- [Payroll & Payslips](payroll-payslips.md)
- [Settings](settings.md)
