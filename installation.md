# 📦 Installation & Activation

## Installation Steps

1. **Download** the module package from Codecanyon (ZIP file)
2. **Extract** the ZIP file
3. **Upload** the `hrm` folder (or `human-resources-management-module-for-perfex-cr`) to your Perfex installation:
   ```
   /application/modules/hrm/
   ```
   > ⚠️ The folder must be named `hrm` when placed in the modules directory for Perfex to recognize it.

4. **Go to** Perfex Admin → **Setup** → **Modules**
5. **Find** "Human Resources Management" in the list
6. **Click** the **Activate** button

---

## 🔑 Activation & License

The HRM module requires a **valid purchase code** from Codecanyon to activate. During activation:

- Enter your **purchase code** (Envato license)
- The module will validate the license with the author's servers
- Upon success, the module activates and all features become available

> 💡 If activation fails, ensure your purchase code is correct and you have an active support period. Contact [Themesic support](https://themesic.com/clients) for assistance.

---

## 📂 Module Structure

After installation, the module creates:

| Path | Purpose |
|------|---------|
| `modules/hrm/` | Main module files |
| `modules/hrm/uploads/` | Uploaded files (documents, attachments) |
| `modules/hrm/migrations/` | Database migration files for upgrades |

---

## 🔄 Upgrading from a Previous Version

1. **Backup** your database and `modules/hrm/` folder
2. **Deactivate** the module (optional but recommended)
3. **Replace** the module files with the new version
4. **Reactivate** the module
5. When prompted, **click "Upgrade Database"** to run migrations
6. Migrations will add any new tables or columns required for the new version

> ✅ The module uses Perfex migrations. Each version change creates a migration file. When you upgrade, Perfex detects the version change and prompts you to upgrade the database.

---

## 🗑️ Uninstallation

To remove the module:

1. Go to **Setup** → **Modules**
2. **Deactivate** the HRM module
3. **Delete** the `modules/hrm/` folder from your server

> ⚠️ **Warning:** Uninstalling will not remove database tables. Tables created by the module (e.g. `tblhrm_*`, `tblstaff_contract`, etc.) will remain. Manual database cleanup may be required if you want to remove all traces.
