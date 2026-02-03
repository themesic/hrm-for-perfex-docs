# ❓ Policies & Q&A

Store company policies and FAQ content for staff reference.

**Path:** `Admin` → **HRM** → **Policies & Q&A**  
**URL:** `admin/hrm/policies`  
**Permission:** HRM View (Edit for add/edit/delete)

---

## 📋 Overview

The Policies & Q&A module allows you to:
- Create **policies** with title, category, and content
- Mark items as **FAQ** (frequently asked questions)
- **View** policy content in a modal
- **Edit** and **delete** policies

---

## 🔄 User Flow

### 1. Add Policy

1. Go to **HRM** → **Policies & Q&A**
2. Click **Add** button
3. Fill in:
   - **Title**
   - **Category** (e.g. Leave, Benefits, Code of Conduct)
   - **Is FAQ** – Yes/No (for FAQ section)
   - **Content** – Full policy/answer text (supports multiple lines)
4. Click **Submit**

---

### 2. Edit Policy

1. Click the **pencil** icon next to a policy
2. Modal opens with data loaded via `get_policy`
3. Update fields and **Submit**

---

### 3. View Policy

1. Click the **eye** icon next to a policy
2. **Policy View Modal** opens with full content
3. Read and close

---

### 4. Delete Policy

1. Click the **delete** icon next to a policy
2. Confirm deletion

---

## 📊 Policy List

| Column | Description |
|--------|-------------|
| ID | Policy ID |
| Title | Policy title |
| Category | Policy category |
| Is FAQ | Yes/No |
| Options | View, Edit, Delete |

---

## 📌 Use Cases

- **Company policies** – Leave policy, remote work policy, etc.
- **FAQ** – Common questions (e.g. "How do I request leave?")
- **HR Helpdesk** – Staff may reference policies when submitting tickets

---

## ⚙️ Technical Details

- **Controller:** `policies()`, `policy()`, `delete_policy($id)`, `get_policy($id)`
- **Table:** `hrm_policies`
- **Content** is stored as text; rich text/HTML may be supported depending on implementation

---

## 🔗 Related

- [HR Helpdesk](hr-helpdesk.md) – Staff may ask about policies
- [HR Documents](hr-documents.md) – For file-based policy documents
