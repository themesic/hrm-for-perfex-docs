# 📋 Job Descriptions

Manage job description groups and link them to job positions.

**Path:** `Admin` → **HRM** → **Job Descriptions**  
**URL:** `admin/hrm/job_descriptions`  
**Permission:** HRM View (Edit for add/edit/delete)

---

## 📋 Overview

The Job Descriptions module allows you to:
- Create **job description groups** with duties and responsibilities
- Link **job positions** (from Settings) to job description groups
- Use job descriptions when creating **contracts** or defining roles

---

## 🔄 User Flow

### 1. Create Job Description Group

1. Go to **HRM** → **Job Descriptions**
2. Click **Add** (or similar)
3. Fill in:
   - **Group name**
   - **Duties & responsibilities** (text)
   - **Job position** (link to Settings → Job Position)
4. Submit

---

### 2. Edit / Delete

- Click **Edit** to update a job description
- Click **Delete** to remove (ensure no staff/contracts reference it)

---

## 📊 Integration

- **Settings** → **Job Position** – Job positions can be linked to job description groups
- **Contracts** – Contract templates may reference job descriptions
- **Staff profile** – Job position is shown; full description can be viewed from job descriptions

---

## 🗂️ Organizational Chart

**URL:** `admin/hrm/organizational_chart`

The organizational chart visualizes the company structure (departments, staff, reporting lines). Job descriptions complement this by defining role expectations.

---

## ⚙️ Technical Details

- **Controller:** `job_descriptions()`, `organizational_chart()`
- **Table:** `hrm_job_description_groups`
- **Settings:** Job positions in `admin/hrm/setting?group=job_position`

---

## 🔗 Related

- [Settings](settings.md) – Job Position
- [Contracts](contracts.md) – Contract templates
- [Staff Management](staff-management.md)
