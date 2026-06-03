# WH William Henry — Premium Summer Tees 2026

> **Wear the Hustle. Own the Summer. 🔥**

A full-stack e-commerce storefront + admin dashboard for **WH William Henry**, a Pakistani clothing brand selling premium dry-fit summer tees nationwide with Cash on Delivery.

---

## 🌐 Live Demo

| Page | URL |
|------|-----|
| Storefront | *(your GitHub Pages link)* |
| Admin Dashboard | *(your GitHub Pages link)*/WH_Connected_Dashboard/ |

---

## 📁 Project Structure

```
WH_Projects_Connected/
│
├── WH_Connected/               # Main storefront
│   ├── index.html              # Landing page
│   ├── CSS/
│   │   └── style.css           # Storefront styles
│   ├── JS/
│   │   └── script.js           # Product rendering, order logic
│   └── Images/
│       ├── WH.png              # Brand logo
│       └── circle-logo.png     # Favicon
│
└── WH_Connected_Dashboard/     # Admin dashboard (protected)
    ├── index.html              # Dashboard UI
    ├── style.css               # Dashboard styles
    ├── script.js               # Charts, tables, UI interactions
    └── Images/
        ├── Desktop View.mp4
        └── Mobile Responsive.jpeg
```

---

## ✨ Features

### 🛍️ Storefront (`WH_Connected`)
- **Hero Section** — Animated summer collection banner with stats (9 styles, COD, PKR 250 delivery)
- **Product Grid** — 9 premium tee styles with filter tabs (All / Dry-Fit / Graphic / Colorblock)
- **Quick Order Modal** — Per-product popup with size & city selection, sends order via WhatsApp
- **Order Form** — Full order form (name, phone, address, style, size, qty, payment method)
- **Payment Options** — COD, EasyPaisa, JazzCash, MCB Bank Transfer
- **Wholesale / Bulk Section** — Dedicated section for resellers with WhatsApp CTA
- **FAQ & Contact** — Accordion FAQ + contact form
- **Marquee Banner** — Scrolling availability notice
- **Admin Login Modal** — Secure login gateway to the dashboard

### 📊 Admin Dashboard (`WH_Connected_Dashboard`)
- **Protected Route** — Requires login via `admin@wh.com` / password; redirects unauthorized users
- **Sidebar Navigation** — Dashboard, Customers, Analytics, Messages, Products, Reports, Settings
- **KPI Cards** — Total sales, revenue, orders, and growth metrics with progress rings
- **Revenue Chart** — Chart.js powered revenue graph
- **Orders Table** — Searchable, filterable orders table with status badges
- **Notifications Dropdown** — Real-time notification panel with mark-all-read
- **Theme Toggle** — Light / Dark mode with localStorage persistence
- **Mobile Responsive** — Collapsible sidebar for mobile screens

---

## 🚀 Getting Started

### Option 1 — Open Locally
Just open `WH_Connected/index.html` directly in your browser — no build tools needed.

### Option 2 — Live Server (Recommended for Dev)
1. Install the **Live Server** extension in VS Code
2. Right-click `WH_Connected/index.html` → **Open with Live Server**
3. The admin login will auto-redirect to the dashboard via relative path

### Option 3 — GitHub Pages
1. Push this repo to GitHub
2. Go to **Settings → Pages → Source → main branch**
3. Your storefront will be live at:  
   `https://<your-username>.github.io/<repo-name>/WH_Connected/`

> **Note:** The login modal auto-detects whether it's running on `localhost` or GitHub Pages and sets the dashboard redirect path accordingly.

---

## 🔐 Admin Credentials

| Field | Value |
|-------|-------|
| Email | `admin@wh.com` |
| Password | `asif@admin` |

> ⚠️ These credentials are stored in the frontend JavaScript. For production use, move authentication to a secure backend.

---

## 💳 Payment Details (Displayed on Site)

| Method | Details |
|--------|---------|
| EasyPaisa | 0335-3397964 |
| JazzCash | 0300-5460346 |
| MCB Bank | Asif Nawaz — 1683873021010052 |
| COD | Pay on delivery (all Pakistan) |

---

## 📦 Tech Stack

| Technology | Usage |
|-----------|-------|
| HTML5 | Structure |
| CSS3 | Styling, animations, responsive layout |
| Vanilla JavaScript | Product logic, order forms, WhatsApp integration |
| Chart.js | Revenue charts in dashboard |
| Google Fonts | Bebas Neue, Barlow, Plus Jakarta Sans |
| Material Symbols | Dashboard icons |
| WhatsApp API | Order submission via `wa.me` links |

---

## 📱 WhatsApp Integration

Orders placed via the storefront (both the quick modal and the full order form) are sent directly to WhatsApp using pre-filled `wa.me` links:

```
https://wa.me/923353397964?text=<pre-filled order details>
```

---

## 📸 Screenshots

| View | Preview |
|------|---------|
| Mobile Responsive | `WH_Connected_Dashboard/Images/Mobile Responsive.jpeg` |
| Desktop View | `WH_Connected_Dashboard/Images/Desktop View.mp4` |

---

## 🤝 Contact

| Channel | Details |
|---------|---------|
| WhatsApp | [0335-3397964](https://wa.me/923353397964) |
| Email | asifn0093@gmail.com |
| Brand Slogan | *Wear the Hustle. Own the Summer.* |

---

## 📄 License

© 2026 **WH William Henry**. All rights reserved.
