# 💻 Assets

Track company assets (laptops, equipment) and assign them to staff.

**Path:** `Admin` → **HRM** → **My Assets** (or **Assets**)  
**URL:** `admin/hrm/assets`  
**Permission:** HRM View (Edit for add/edit/delete/assign)

---

## 📋 Overview

The Assets module allows you to:
- Register **assets** (laptops, phones, equipment)
- **Assign** assets to staff members
- Track **condition** and **notes**
- View assigned assets in the **My Assets** tab of staff profiles

---

## 🔄 User Flow

### 1. Add Asset

1. Go to **HRM** → **My Assets** (or **Assets**)
2. Click **Add** button
3. Fill in:
   - **Name** (required)
   - **Asset code** (e.g. LAP-001)
   - **Category** (e.g. Laptop, Phone)
   - **Staff** – Assign to a staff member (optional)
   - **Assigned date**
   - **Condition** (e.g. Good, Fair, Needs repair)
   - **Notes**
4. Click **Submit**

---

### 2. Edit Asset

1. Click the **pencil** icon next to an asset
2. Modal opens with data loaded via `get_asset`
3. Update any fields (including reassignment)
4. Submit

---

### 3. Delete Asset

1. Click the **delete** icon next to an asset
2. Confirm deletion

---

### 4. Assign Asset from Member Profile

**Path:** Staff profile → **My Assets** tab

1. Open a staff member's profile
2. Go to **My Assets** tab
3. Click **Assign Asset** button
4. Modal **member_asset_modal** opens
5. Select an **unassigned asset** (or create new) and assign to this staff member
6. Submit

---

## 📊 Asset List

| Column | Description |
|--------|-------------|
| Name | Asset name |
| Asset Code | Unique code |
| Category | Asset type |
| Staff | Assigned to (or -) |
| Status | Condition |
| Options | Edit, Delete |

---

## 👤 Staff Member Profile: My Assets Tab

Each staff member has a **My Assets** tab showing:
- Table of assets assigned to them
- Name, category, condition
- **Assign Asset** button (for HR with edit permission)

---

## ⚙️ Technical Details

- **Controller:** `assets()`, `asset()`, `get_asset($id)`, `delete_asset($id)`, `asset_assign_to_member()`
- **Model:** `get_assets_by_staff($staff_id)`
- **Table:** `hrm_assets`

---

## 🔗 Related

- [Staff Member Profile](staff-member-profile.md) – My Assets tab
- [Onboarding](onboarding.md) – Asset handover can be part of onboarding checklist
