# 👤 Staff Member Profile

The staff member profile is the central hub for all HR data about an employee.

**Path:** `Admin` → **Staff** → Select a staff member, or `Admin` → **HRM** → **Staff** → Click staff  
**URL:** `admin/hrm/member/{staff_id}`  
**Permission:** HRM View (Edit for most edits; some tabs allow staff to edit their own data)

---

## 📋 Overview

The staff profile contains **multiple tabs** with different HR information. Each tab is described below.

---

## 📑 Profile Tabs

### 1. 👤 Staff Profile

**Purpose:** Core staff information (from Perfex + HRM extensions).

**Fields include:**
- HR Code, Full name, Sex, Birthday, Birthplace, Home town
- Marital status, Nation, Religion
- Identification, Days for identity, Place of issue
- Resident, Current address, Literacy
- **Status work** – working / maternity_leave / inactivity
- **Job position** – from Settings
- **Workplace** – from Settings
- Account number, Email, Phone, etc.
- Departments (from Perfex)
- Custom fields
- Administrator, Password, etc.

**Actions:** Submit to save changes

---

### 2. 🔐 Staff Permissions

**Purpose:** Perfex role and permissions (admin only).

**Visibility:** Admin only

---

### 3. 📄 Staff Contract

**Purpose:** Contract history for this staff member.

**Content:**
- DataTable with contracts (ID, code, name, dates, status)
- Add/edit contracts from contract management

---

### 4. 💰 My Payslips

**Purpose:** Payslips available for this staff member.

**Content:**
- Table: Month, Payroll type, Options
- **View** – Opens payroll table view
- **Download** – Download payslip
- **View / PDF** – View or print as PDF

---

### 5. 🏥 Insurance

**Purpose:** Insurance information.

**Content:**
- Insurance book number
- Health insurance number
- Province/city ID
- Registration medical care

---

### 6. 👥 My Dependants

**Purpose:** Dependants (family members) for insurance/benefits.

**Content:**
- Table: Name, Relationship, Date of birth, Options
- **Add Dependants** – Opens modal
- **Edit** / **Delete** per dependant

**Who can edit:** Admin, HR Edit, or the staff member themselves

---

### 7. 🎓 My Trainings

**Purpose:** Training records (completed trainings).

**Content:**
- Table: Training type, Completed date, Certificate number, Options
- **Add Training** – Opens `member_training_modal`
- **Delete** per record (HR Edit)

---

### 8. 💻 My Assets

**Purpose:** Assets assigned to this staff member.

**Content:**
- Table: Name, Category, Condition
- **Assign Asset** – Opens `member_asset_modal` to assign an asset

---

### 9. 💼 My Projects

**Purpose:** Perfex projects this staff is assigned to.

**Content:**
- Table: Project (link), Status
- Links to project view

---

### 10. 📚 My Courses

**Purpose:** Learning courses this staff is enrolled in.

**Content:**
- Table: Course, Status (enrolled/completed), Completed date
- Data from `get_staff_courses($staff_id)`
- Courses are enrolled via **Learning Paths** → Enroll Staff

---

### 11. 🎯 Onboarding

**Purpose:** Onboarding records for this staff member.

**Content:**
- Table: Template, Status, Started date, Options
- **View** – Opens onboarding record (checklist, per-item toggle, mark completed)

---

### 12. 📎 Attachments

**Purpose:** File attachments for this staff member.

**Content:**
- Dropzone for upload
- List of attachments with preview/download/delete
- Stored in `modules/hrm/uploads/{staff_id}/`

---

## 🔄 Key User Flows

### Add Training from Member Profile
1. Open staff profile → **My Trainings** tab
2. Click **Add Training**
3. Modal: select training type, completed date, certificate number
4. Submit

### Assign Asset from Member Profile
1. Open staff profile → **My Assets** tab
2. Click **Assign Asset**
3. Modal: select asset (or create new) and assign to this staff
4. Submit

### View/Download Payslip
1. Open staff profile → **My Payslips** tab
2. Click **View**, **Download**, or **View / PDF** for a payslip

### Toggle Onboarding Checklist Item
1. Open staff profile → **Onboarding** tab → **View** on a record
2. On onboarding record page, click checkbox next to a checklist item
3. AJAX saves the toggle immediately

---

## ⚙️ Technical Details

- **Controller:** `member($id)`
- **View:** `member.php`
- **Model methods:** `get_dependants`, `get_staff_trainings`, `get_assets_by_staff`, `get_staff_projects`, `get_staff_courses`, `get_onboarding_records`, `get_payslip_list_for_staff`

---

## 🔗 Related

- [Staff Management](staff-management.md)
- [Contracts](contracts.md)
- [Payroll & Payslips](payroll-payslips.md)
- [Insurance](insurance.md)
- [Training](training.md)
- [Learning Paths](learning-paths.md)
- [Assets](assets.md)
- [Onboarding](onboarding.md)
