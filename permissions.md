# 🔐 Permissions

The HRM module uses Perfex CRM's built-in permission system. Permissions are registered under the **HRM** capability group.

---

## Permission Types

| Permission | Description | Typical Use |
|------------|-------------|-------------|
| **View** | View HRM data (global) | Read-only access to staff, contracts, reports, etc. |
| **Create** | Create new records | Add staff, contracts, training, etc. |
| **Edit** | Edit existing records | Modify staff profiles, update contracts, edit settings |
| **Delete** | Delete records | Remove staff, contracts, training records, etc. |

---

## How to Assign Permissions

1. Go to **Setup** → **Staff** → **Roles** (or edit a staff member)
2. Find the **HRM** section in the permissions list
3. Check the boxes for **View**, **Create**, **Edit**, and/or **Delete** as needed
4. **Save** the role or staff member

---

## Permission Behavior in the Module

- **View only:** Staff can see HRM menus and data but cannot add, edit, or delete
- **Edit:** Required to add/edit/delete most items (performance reviews, goals, surveys, documents, etc.)
- **Admin:** Full access; some features (Payroll, Timekeeping, Settings) are admin-only

---

## Admin-Only Features

The following require **Administrator** role:

- ⚙️ **Settings** – Contract types, allowances, job positions, workplaces, etc.
- 💰 **Payroll** – Payroll types, payslip management
- ⏰ **Timekeeping** – Shift allocation, day-off management

---

## Staff Self-Service

Staff members can access their **own profile** (via **Profile** or **Staff** → member) to:

- View and edit their own dependants (if permitted)
- View their payslips, trainings, assets, courses, onboarding
- Add training from their profile (if HR has edit permission)
- Respond to engagement surveys
- Submit HR Helpdesk tickets
