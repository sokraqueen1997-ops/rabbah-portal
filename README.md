# 🟢 Rabbah Merchant Onboarding Portal
### بوابة تفعيل التاجر — رباح

A bilingual (Arabic/English) self-serve merchant activation portal for the Rabbah payments team.

---

## 📋 Overview

This portal allows merchants to submit their onboarding documents after a sales deal is closed — with **zero data entry required from the sales team**.

The sales rep simply shares the link with the merchant, who fills in their details and uploads the required documents directly.

---

## ✨ Features

- **3-step flow**: Merchant Info → Location Details → Document Upload
- **Bilingual**: Full Arabic (RTL) and English (LTR) support
- **Validation**: All required fields validated before proceeding
- **Document upload**: 5 required + 1 optional document slots
- **Progress tracking**: Upload progress bar
- **Reference number**: Auto-generated per submission
- **Mobile-friendly**: Fully responsive design

---

## 📄 Required Documents

| # | Document | المستند |
|---|----------|---------|
| 1 | Commercial Register | السجل التجاري |
| 2 | National ID | الهوية الوطنية |
| 3 | Lease Contract | عقد الإيجار |
| 4 | Location Photo | صورة الموقع |
| 5 | Machine Photo | صورة المكينة |
| 6 | Additional Document *(optional)* | مستند إضافي |

---

## 🚀 Deployment

### GitHub Pages (Recommended)

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch → `/ (root)`
4. Your portal will be live at:
   ```
   https://YOUR_USERNAME.github.io/rabbah-portal/
   ```

### Local Preview
Just open `index.html` in any browser — no server needed.

---

## 🔧 Planned: Notion Integration

The next phase will connect form submissions directly to a Notion database, so the Onboarding team receives all merchant data automatically without any manual entry.

---

## 📁 Project Structure

```
rabbah-portal/
├── index.html      # Main portal (single-file app)
└── README.md       # This file
```

---

*Built for Rabbah Payments — Internal Use*
