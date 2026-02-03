# 🎫 HR Helpdesk

Staff can submit HR-related tickets; HR staff can manage and update status.

**Path:** `Admin` → **HRM** → **HR Helpdesk**  
**URL:** `admin/hrm/helpdesk`  
**Permission:** All staff can submit; HR Edit can view and update status

---

## 📋 Overview

The HR Helpdesk allows:
- **Staff** – Submit tickets for HR questions (policy, benefits, leave, etc.)
- **HR** – View tickets and update status (Open, In Progress, Closed)

---

## 🔄 User Flow

### 1. Submit a Ticket (Staff)

1. Go to **HRM** → **HR Helpdesk**
2. Click **Submit Ticket** button
3. Fill in:
   - **Title** (required)
   - **Category** (e.g. Policy, Benefits, Leave)
   - **Message** (required)
4. Click **Submit**

Ticket is created with status **open**.

---

### 2. View Ticket (HR with Edit Permission)

1. Click the **eye** icon next to a ticket
2. Modal opens with:
   - **Subject**
   - **Message** (full content)
   - **Status dropdown** (Open, In Progress, Closed)
   - **Update Status** button
3. Change status and click **Update Status**
4. Status is saved via `helpdesk_update_status($id)`

---

## 📊 Ticket List

| Column | Description |
|--------|-------------|
| ID | Ticket ID |
| Staff | Submitter |
| Title | Subject |
| Category | Ticket category |
| Status | open / in_progress / closed |
| Date Create | When submitted |
| Options | View (for HR Edit) |

---

## 📌 Status Options

| Status | Description |
|--------|-------------|
| **Open** | New or not yet started |
| **In Progress** | Being worked on |
| **Closed** | Resolved |

---

## ⚙️ Technical Details

- **Controller:** `helpdesk()`, `helpdesk_add()`, `get_helpdesk_ticket($id)`, `helpdesk_update_status($id)`
- **Table:** `hrm_helpdesk_tickets`
- **AJAX:** Status update uses POST to `helpdesk_update_status/{id}`

---

## 🔗 Related

- [Policies & Q&A](policies-qa.md) – For policy content staff may ask about
- [Employee Engagement](employee-engagement.md)
