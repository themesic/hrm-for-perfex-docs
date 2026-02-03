# 📁 HR Documents

Central library for HR documents, policies, and files.

**Path:** `Admin` → **HRM** → **HR Documents**  
**URL:** `admin/hrm/documents`  
**Permission:** HRM View (Edit for add/edit/delete)

---

## 📋 Overview

The HR Documents module provides a central repository for:
- Company policies
- HR forms and templates
- Training materials
- Any HR-related files

---

## 🔄 User Flow

### 1. Add Document

1. Go to **HRM** → **HR Documents**
2. Click **Add** button
3. Fill in:
   - **Title** (required)
   - **Category** (e.g. Policies, Forms, Training)
   - **Description**
   - **File** – Upload a file (optional on edit; leave blank to keep current)
4. Click **Submit**

---

### 2. Edit Document

1. Click the **pencil** icon next to a document
2. Modal opens with data loaded via `get_hr_document`
3. Update title, category, description
4. Optionally upload a **new file** (replaces existing)
5. Leave file blank to keep current file
6. Submit

---

### 3. Delete Document

1. Click the **delete** icon next to a document
2. Confirm deletion
3. Document and file are removed

---

### 4. Download Document

1. Click the **download** icon next to a document
2. File opens/downloads in a new tab

---

## 📊 Document List

| Column | Description |
|--------|-------------|
| Title | Document title |
| Category | Document category |
| Date Create | When added |
| Options | Download, Edit, Delete |

---

## ⚙️ Technical Details

- **Controller:** `documents()`, `document_add()`, `document_save()`, `delete_hr_document($id)`, `get_hr_document($id)`
- **File storage:** Files are stored in the module uploads folder
- **Table:** `hrm_documents`

---

## 🔗 Related

- [Policies & Q&A](policies-qa.md) – For policy content and FAQ
- [Settings](settings.md)
