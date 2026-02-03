# 👥 Staff Management

Staff Management is the central hub for viewing and managing your workforce. It integrates with Perfex CRM's staff system and adds HR-specific fields.

**Path:** `Admin` → **HRM** → **Staff** → **Staff Information**  
**URL:** `admin/hrm/staff_infor`

---

## 📋 Staff List View

The staff list displays all active staff members with:

- Department tree (hierarchical view)
- Staff roles
- Quick stats

### User Flow

1. Go to **HRM** → **Staff**
2. Staff are listed in a table (DataTables)
3. Filter or search as needed
4. Click a staff member to open their **Member Profile**

---

## 🔗 Accessing Member Profile

**Ways to open a staff member's profile:**

- **From Staff list:** Click staff name or row
- **Direct URL:** `admin/hrm/member/{staff_id}`
- **Profile:** If viewing your own profile, `admin/hrm/profile` or `admin/hrm/profile/{id}`

---

## 📝 Staff Profile Fields (HR Tab)

The staff profile includes **extended HR fields** beyond standard Perfex staff data:

### Personal Information
- HR Code
- Full name, Sex, Birthday
- Birthplace, Home town
- Marital status
- Nation, Religion

### Identification
- Identification number
- Days for identity (expiry)
- Place of issue

### Address
- Resident
- Current address

### Work
- Status (working, maternity leave, inactivity)
- Job position
- Workplace
- Literacy

### Banking
- Account number
- Name of account
- Issue bank

### Tax
- Personal tax code

### Compensation
- Hourly rate

### Contact
- Phone number
- Email
- Facebook, LinkedIn, Skype

### Other
- Email signature
- Other information
- Departments (multi-select)
- Custom fields

---

## ✏️ Editing Staff

1. Open the staff member's profile
2. Ensure you have **Edit** permission for HRM
3. Update fields in the **Staff Profile** tab
4. Click **Submit** to save

---

## 🗑️ Deleting Staff

- **Permission:** Requires `staff` → **Delete** (Perfex core permission)
- **Location:** Staff list or profile
- **Action:** Delete option with data transfer option (e.g. transfer projects to another staff)

---

## 📌 Related Tabs

The member profile includes multiple tabs. See [Staff Member Profile](staff-member-profile.md) for details on:

- Contracts
- Payslips
- Insurance
- Dependants
- Trainings
- Assets
- Projects
- Onboarding
- Courses
- Attachments
