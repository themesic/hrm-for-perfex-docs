# 🎯 Onboarding

Streamline new hire onboarding with customizable templates and per-item checklists.

**Path:** `Admin` → **HRM** → **Onboarding**  
**URL:** `admin/hrm/onboarding`  
**Permission:** HRM View (Edit for assign/delete)

---

## 📋 Overview

The Onboarding module helps you:
- Create **onboarding templates** with checklist items
- **Assign** templates to new hires
- Track **progress** with per-item checkboxes
- Mark onboarding as **completed** when all items are done

---

## 🔄 User Flow

### 1. Create Onboarding Templates

**Path:** `Settings` → **HRM** → **Onboarding Templates**  
**URL:** `admin/hrm/setting?group=onboarding_templates`

1. Click **Add Onboarding Templates**
2. Enter **template name** and **description**
3. Add **checklist items** (one per line or structured list)
4. Save template

**Example checklist items:**
- Sign employment contract
- Complete tax forms
- Receive laptop and credentials
- Attend orientation session
- Meet with manager

---

### 2. Assign Onboarding to Staff

**Path:** `HRM` → **Onboarding**  
**URL:** `admin/hrm/onboarding`

1. Click **Assign Onboarding** button
2. Select **staff** from dropdown
3. Select **template** from dropdown
4. Click **Submit**

A new **onboarding record** is created for the staff member.

---

### 3. Track Progress (Onboarding Record)

**URL:** `admin/hrm/onboarding_record/{record_id}`

When you click **View** (eye icon) on an onboarding record:

**Displayed:**
- Staff name
- Template name
- Status (in_progress / completed)
- Started date
- Completed date (if completed)
- **Checklist** with individual items

**Per-Item Checkable:**
- Each checklist item has a **checkbox**
- HR staff (with edit permission) can **toggle** items on/off
- Changes are saved via AJAX (`onboarding_checklist_item_toggle`)
- When status is **in_progress**, checkboxes are enabled
- When **completed**, checkboxes are disabled

**Mark as Completed:**
- Check the **"Mark as completed"** checkbox
- Click **Submit** to set the record status to completed
- This locks the checklist

---

## 📊 Onboarding List

The main onboarding page shows a table with:

| Column | Description |
|--------|-------------|
| Staff | Staff member name |
| Template | Assigned template |
| Status | in_progress or completed |
| Started Date | When onboarding began |
| Options | View, Delete |

---

## 👤 Staff Member Profile: Onboarding Tab

Each staff member has an **Onboarding** tab showing:
- List of their onboarding records
- Template, status, started date
- **View** button to open the record and manage checklist

---

## ⚙️ Technical Details

- **Controller:** `onboarding()`, `onboarding_assign()`, `onboarding_record($id)`, `onboarding_update_checklist($id)`, `onboarding_checklist_item_toggle($record_id)`, `delete_onboarding_record($id)`
- **Checklist data** is stored as JSON in `checklist_data`
- **Toggle** uses AJAX POST to update without page reload

---

## 🔗 Related

- [Settings](settings.md) – Onboarding Templates
- [Staff Member Profile](staff-member-profile.md) – Onboarding tab
