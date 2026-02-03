# 📚 Learning Paths

Manage learning courses and enroll staff in professional development programs.

**Path:** `Admin` → **HRM** → **Learning Paths**  
**URL:** `admin/hrm/learning`  
**Permission:** HRM View (Edit for add/edit/delete/enroll)

---

## 📋 Overview

The Learning Paths module allows you to:
- Create **courses** with name, category, duration, description
- **Enroll** staff in courses
- Track **enrollment status** (enrolled, completed)
- View enrolled courses in the **My Courses** tab of staff profiles

---

## 🔄 User Flow

### 1. Add a Course

1. Go to **HRM** → **Learning Paths**
2. Click **Add Course** button
3. Fill in:
   - **Name** (required)
   - **Category** (e.g. Technical, Soft Skills)
   - **Duration (hours)**
   - **Description**
4. Click **Submit**

---

### 2. Edit a Course

1. Click the **pencil** icon next to a course
2. Modal opens with pre-filled data (via `get_learning_course`)
3. Update fields and **Submit**

---

### 3. Delete a Course

1. Click the **delete** (trash) icon next to a course
2. Confirm deletion
3. Course is removed (enrollments may be affected)

---

### 4. Enroll Staff in a Course

1. Click **Enroll Staff** button
2. Select **staff** from dropdown
3. Select **course** from dropdown
4. Click **Submit**

The staff member is now enrolled and the course appears in their **My Courses** tab.

---

## 📊 Course List

| Column | Description |
|--------|-------------|
| Name | Course name |
| Category | Course category |
| Duration (hours) | Length of course |
| Options | Edit, Delete |

---

## 👤 Staff Member Profile: My Courses Tab

Each staff member has a **My Courses** tab showing:
- **Course** name
- **Status** (enrolled / completed)
- **Completed date** (if completed)

Courses are displayed from `get_staff_courses($staff_id)`.

---

## ⚙️ Technical Details

- **Controller:** `learning()`, `learning_course_add()`, `learning_course_save()`, `delete_learning_course($id)`, `get_learning_course($id)`, `learning_enroll()`
- **Model:** `get_staff_courses($staff_id)` – Returns enrolled courses for a staff member
- Courses stored in `hrm_learning_courses`
- Enrollments in `hrm_learning_enrollments` (or similar)

---

## 🔗 Related

- [Staff Member Profile](staff-member-profile.md) – My Courses tab
- [Training](training.md) – For completed training records (different from course enrollments)
