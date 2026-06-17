# 🧾 Invoice Generator

A clean, fully client-side invoice generator that lets you fill out a form and instantly preview a professional, print-ready invoice — no backend, no sign-up, no data leaving your browser.

**Live Demo:** [invoice-generator-eight-lyart.vercel.app](https://invoice-generator-eight-lyart.vercel.app/)

---

## 📋 Overview

Invoice Generator is a single-page tool for quickly creating professional invoices. Enter your company details, customer info, and line items, and the app generates a polished, ready-to-print invoice with automatic subtotal, tax, and shipping calculations — all running entirely in the browser.

---

## ✨ Features

- **Live two-panel layout** — edit the form on one side, preview the generated invoice on the other
- **Custom branding** — upload a header logo to appear on the invoice
- **Full seller & customer details** — company name, address, contact info, and billing info
- **Dynamic line items** — add or remove product/service rows, each with quantity, unit price, and auto-calculated extended price
- **Automatic totals** — subtotal, configurable tax rate, and shipping cost roll up into a final total
- **Invoice metadata** — invoice number, date, customer PO number, payment terms, sales rep, ship date/method, and status (Pending / Paid / Cancelled) with color-coded badges
- **Print / PDF export** — generates a clean, print-formatted invoice document ready to save as a PDF or print directly
- **No backend required** — entirely client-side; nothing is stored or transmitted anywhere

---

## 🛠️ Tech Stack

- **HTML5, CSS3, Vanilla JavaScript** — no frameworks, no build step
- **Browser Print API** — used to generate the print-ready/PDF invoice view
- **Deployment:** Vercel

---

## 🚀 Getting Started

No installation or build tools required — it's a single static HTML file.

```bash
git clone https://github.com/snowwhi/Invoice_Generator.git
cd Invoice_Generator
open index.html
```

Or simply visit the [live demo](https://invoice-generator-eight-lyart.vercel.app/).

---

## 💡 Why This Project

Built to practice core JavaScript fundamentals — DOM manipulation, real-time form-to-preview syncing, and dynamic calculation logic — without relying on a framework, while shipping something genuinely usable for freelancers or small businesses who need a quick invoice without signing up for software.

---

## 📄 License

Free to use and adapt.
