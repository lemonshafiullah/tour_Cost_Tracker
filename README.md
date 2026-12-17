# 🏔️ NEPAL TOUR — Muktinath Expense Tracker

A lightweight, single-file web application for tracking group tour expenses, individual balances (`+` / `-`), and settlement plans with a Himalayan Muktinath theme.

## ✨ Features

- **Himalayan Visual Theme:** Animated aurora sky, swaying Tibetan prayer flags, layered mountain silhouettes, and adjustable snowfall (`Light`, `Heavy`, `Blizzard`, `Off`).
- **Role-Based Access (Client-Side):**
  - **Admin:** Add/delete expenses, manage tourmates, upload a custom logo photo, backup/restore JSON, and reset data.
  - **Member (View Only):** Monitor total cost, individual balances, charts, and settlement plans without edit permissions.
- **Smart Expense Splitting:** Supports single or multiple payers, equal splits among selected tourmates, or custom per-person amounts.
- **Automated Settlement Plan:** Calculates the minimum number of transfers needed to settle all balances (`Who Pays Whom`).
- **Charts & Sharing:** Interactive category doughnut and Paid-vs-Share bar charts, one-click WhatsApp summary copy, and Print/PDF layout.
- **Custom Logo Support:** Includes a built-in vector Himalayan emblem plus an Admin option to upload a custom logo image.

## 👥 Default Tourmates

- **LEMON**
- **TAJ**
- **SIAM**
- **MEHEDI**

## 🚀 Live Hosting (GitHub Pages)

1. Upload `index.html`, `README.md`, `LICENSE`, and `.gitignore` to the root of this repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment / Source**, select **Deploy from a branch** → `main` → `/ (root)` and click **Save**.
4. Open the generated `https://<your-username>.github.io/nepal-tour-expense-tracker/` link.

## 🔐 Access Note

Authentication and expense records run purely in the browser (`sessionStorage` and `localStorage`). For multi-device syncing, use the **Backup / Restore (JSON)** buttons in Admin mode.

## 📄 License

This project is open source under the [MIT License](LICENSE).
