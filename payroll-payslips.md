# 💰 Payroll & Payslips

Manage payroll types, generate payslips, and handle salary calculations for your staff.

**Path:** `Admin` → **HRM** → **Payroll**  
**URL:** `admin/hrm/payroll`  
**Permission:** Administrator only

---

## 📋 Overview

The Payroll module provides two main areas:

1. **Payslip** – View and manage payroll tables (monthly payslips)
2. **Payroll Type** – Define salary structures with customizable columns (earnings, deductions, etc.)

---

## 📑 Payroll Tabs

### 1. Payslip Tab

**URL:** `admin/hrm/payroll` or `admin/hrm/payroll?group=payslip`

**Purpose:** View and manage payroll tables (monthly payslip runs).

**User Flow:**
1. Select a **payroll table** (month + payroll type)
2. View the **Handsontable** grid with staff rows and salary columns
3. Edit values directly in the grid (if permitted)
4. **Latch** the payslip to lock it (prevents further edits)
5. Staff can **download** or **view** their payslips from their profile

**Actions:**
- ➕ Create new payroll table
- ✏️ Edit values in the grid
- 🔒 Latch payslip (lock for finalization)
- 🗑️ Delete payroll table

---

### 2. Payroll Type Tab

**URL:** `admin/hrm/payroll?group=payroll_type`

**Purpose:** Define payroll types with custom columns (salary components).

**User Flow:**
1. Click **Add** to create a new payroll type
2. Configure the **template** with columns:
   - **Column title** – Display name (e.g. "Basic Salary", "Transport Allowance")
   - **Column key** – Internal identifier
   - **Type** – Income or deduction
   - **Calculation** – How the value is computed (manual, formula, etc.)
   - **Value total** – Default or formula
3. Save and use this type when creating payroll tables

**Fields (per column):**
- Column value
- Column title
- Column key
- Type (income/deduction)
- Calculation method
- Value total
- Description

---

## 📄 Payslip Features

### For HR/Admin
- Create payroll tables by **month** and **payroll type**
- Edit salary data in a **spreadsheet-like grid** (Handsontable)
- **Latch** payslips to prevent changes
- Delete payroll tables if needed

### For Staff
- **My Payslips** tab in staff profile shows available payslips
- **View** – Opens payslip in new tab
- **Download** – Download payslip file
- **View / PDF** – View or print as PDF

---

## ⚙️ Settings Integration

Payroll uses data from **Settings** → **HRM**:
- **Allowance types** – For salary components
- **Salary forms** – Base salary structure
- **Job positions** – For role-based calculations

---

## 🔗 Related

- [Settings](settings.md) – Allowance types, payroll configuration
- [Staff Member Profile](staff-member-profile.md) – My Payslips tab
