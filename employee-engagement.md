# 💬 Employee Engagement

Run engagement surveys and record 1:1 meeting notes.

**Path:** `Admin` → **HRM** → **Employee Engagement**  
**URL:** `admin/hrm/engagement`  
**Permission:** HRM View (Edit for add/edit/delete; staff can respond to surveys)

---

## 📋 Overview

The Employee Engagement module has two sub-features:

1. **Surveys** – Create surveys with date ranges; staff can respond during the active period
2. **1:1 Meeting Notes** – Record notes from one-on-one meetings with staff

---

## 📑 Tabs

### 1. Surveys Tab

**Purpose:** Create and manage engagement surveys. Staff can **respond** when the survey is active.

**User Flow (HR):**
1. Click **Add Survey**
2. Enter **title**, **date_from**, **date_to**
3. Submit
4. Survey appears in the list
5. **Respond to Survey** button is shown when today is within date range
6. Edit or delete surveys as needed

**User Flow (Staff – Respond to Survey):**
1. When survey is **active** (today between date_from and date_to), staff see **Respond to Survey** button
2. Click the button
3. Modal opens with `get_engagement_survey` data
4. Enter feedback in the form
5. Submit via `survey_response_submit`
6. Response is saved

**Survey List:**
| Column | Description |
|--------|-------------|
| Title | Survey title |
| Date From | Start date |
| Date To | End date |
| Options | Respond (if active), Edit, Delete |

---

### 2. 1:1 Meeting Notes Tab

**Purpose:** Record notes from one-on-one meetings with staff.

**User Flow:**
1. Click **Add 1:1 Note**
2. Select **staff**
3. Enter **meeting date**
4. Enter **notes**
5. Submit

**Edit/Delete:**
- Click **pencil** to edit (loads via `get_oneonone`)
- Click **delete** to remove

**1:1 List:**
| Column | Description |
|--------|-------------|
| Staff | Staff member name |
| Meeting Date | Date of meeting |
| Notes | Truncated notes preview |
| Options | Edit, Delete |

---

## ⚙️ Technical Details

- **Controller:** `engagement()`, `engagement_survey_add()`, `engagement_survey_save()`, `delete_engagement_survey($id)`, `get_engagement_survey($id)`, `survey_response_submit()`, `oneonone_add()`, `oneonone_save()`, `delete_oneonone($id)`, `get_oneonone($id)`
- **Survey active check:** `(date_from empty or today >= date_from) AND (date_to empty or today <= date_to)`
- **Tables:** `hrm_engagement_surveys`, `hrm_engagement_survey_responses`, `hrm_oneonone_notes`

---

## 🔗 Related

- [Staff Management](staff-management.md)
- [Performance Management](performance-management.md)
