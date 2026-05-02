# 🏦 Vishnukant Phafat School of Trading
### Official Website — VPSchoolOfTrading.in

A premium, fully responsive dark-themed website for a stock market training institute.
Built with HTML/CSS/JavaScript (frontend) + Node.js + Express (backend).

---

## 📁 Project Structure

```
vpschooloftrading/
├── 📂 public/                    # Frontend (served as static files)
│   ├── 📂 css/
│   │   ├── style.css             # Global styles, variables, components
│   │   ├── home.css              # Home page specific styles
│   │   ├── courses.css           # Courses page specific styles
│   │   └── animations.css        # Animations, transitions, polish
│   ├── 📂 js/
│   │   ├── components.js         # Navbar & Footer (injected dynamically)
│   │   ├── main.js               # Global JS (scroll, toast, observers)
│   │   ├── home.js               # Home page scripts
│   │   └── utils.js              # Back-to-top, ticker bg, utilities
│   ├── 📂 images/
│   │   ├── logo.png              # VPSchoolOfTrading Logo ✅
│   │   ├── founder.png           # Vishnukant Phafat Photo ✅
│   │   └── banner.png            # LinkedIn banner image ✅
│   ├── 📂 pages/
│   │   ├── courses.html          # Our Courses page
│   │   ├── testimonials.html     # Student Testimonials page
│   │   ├── updates.html          # Updates & Announcements page
│   │   ├── contact.html          # Contact Now page
│   │   ├── admin.html            # 🔐 Admin Panel (CRUD dashboard)
│   │   └── 404.html              # 404 Not Found page
│   └── index.html                # Home Page (main entry)
│
├── 📂 server/
│   ├── server.js                 # Express backend + API routes
│   └── data.json                 # Auto-generated JSON data store
│
├── package.json                  # NPM dependencies
├── .gitignore
└── README.md
```

---

## 🚀 How to Run Locally

### Prerequisites
- **Node.js** v16 or higher → [Download](https://nodejs.org)
- **npm** (comes with Node.js)

### Step-by-Step Setup

```bash
# 1. Navigate to the project folder
cd vpschooloftrading

# 2. Install dependencies
npm install

# 3. Start the server
npm start

# 4. Open your browser
# Website: http://localhost:3000
# Admin:   http://localhost:3000/admin
```

### Development Mode (auto-restart on changes)
```bash
npm run dev
```

---

## 🔐 Admin Panel

**URL:** `http://localhost:3000/admin`

| Field    | Value          |
|----------|----------------|
| Username | `admin`        |
| Password | `vpschool2025` |

> ⚠️ **Important:** Change these credentials in `server/server.js` before deploying to production.

### Admin Features:
- ✅ **Updates Manager** — Add/Edit/Delete announcements
  - Toggle "Show in Bar" to display in scrolling announcement bar
  - Toggle "Active" to show/hide on updates page
- ✅ **Testimonials Manager** — Add YouTube video links
  - Videos auto-embed on the testimonials page
  - Add student name + description for each video

---

## 📄 Pages Overview

| Page | URL | Description |
|------|-----|-------------|
| Home | `/` | Hero, About, Courses Preview, Telegram CTA, Contact |
| Courses | `/courses` | Detailed course cards + comparison table |
| Testimonials | `/testimonials` | YouTube video grid (admin-managed) |
| Updates | `/updates` | Announcements list (admin-managed) |
| Contact | `/contact` | Form + call/WhatsApp buttons + social links |
| Admin | `/admin` | CRUD dashboard with login |

---

## 🎨 Design System

| Token | Value |
|-------|-------|
| Background | `#0a0a0a` (near black) |
| Primary Orange | `#e85d04` |
| Gold Accent | `#ffd000` |
| Text | `#e8e8e8` |
| Fonts | Rajdhani (headings) + DM Sans (body) |
| Border Radius | 12px / 20px |

---

## 📱 Responsive Breakpoints

| Breakpoint | Behavior |
|------------|----------|
| Desktop (>1024px) | Full 3-column grids, hero with image |
| Tablet (768–1024px) | 2-column grids, hero text only |
| Mobile (<768px) | Single column, hamburger nav |
| Small (<480px) | Compact padding, stacked footer |

---

## 🔌 API Endpoints

### Public APIs
```
GET  /api/updates          → All active updates
GET  /api/updates/bar      → Updates shown in announcement bar
GET  /api/testimonials     → All testimonials
```

### Admin APIs (require Bearer token)
```
GET    /api/admin/updates
POST   /api/admin/updates
PUT    /api/admin/updates/:id
DELETE /api/admin/updates/:id

GET    /api/admin/testimonials
POST   /api/admin/testimonials
PUT    /api/admin/testimonials/:id
DELETE /api/admin/testimonials/:id

POST   /api/auth/login     → Returns bearer token
```

---

## 📦 Dependencies

```json
{
  "express": "^4.18.2",   // Web server
  "cors": "^2.8.5"        // Cross-origin requests
}
```

No database needed — uses a local `server/data.json` file for storage.

---

## 🌐 Deploying to Production

### Option A: Railway / Render / Heroku
1. Push project to GitHub
2. Connect to Railway/Render
3. Set start command: `node server/server.js`
4. Set PORT environment variable if needed

### Option B: VPS (Ubuntu)
```bash
# Install PM2 for process management
npm install -g pm2

# Start with PM2
pm2 start server/server.js --name vpschooloftrading
pm2 startup
pm2 save
```

### Option C: Shared Hosting (cPanel with Node.js)
- Upload all files via FTP
- Set up Node.js app from cPanel → Node.js Apps
- Point document root to project folder
- Set startup file: `server/server.js`

---

## 🔧 Customization Guide

### Change Admin Password
In `server/server.js`, find:
```js
const ADMIN_CREDENTIALS = {
  username: 'admin',
  password: 'vpschool2025'
};
```
Update with your new credentials.

### Change Phone Number
Search for `9175701111` across all files and replace with your number.

### Change Telegram Link
Search for `t.me/vpschooloftrading` and update to your channel link.

### Change Colors
In `public/css/style.css`, update the `:root` CSS variables:
```css
:root {
  --orange: #e85d04;  /* Change primary color */
  --gold:   #ffd000;  /* Change accent color */
}
```

### Replace Images
Drop your files into `public/images/`:
- `logo.png` — Your institute logo
- `founder.png` — Founder/owner photo
- `banner.png` — Banner/promotional image

---

## 📞 Contact Info in Website

| Detail | Value |
|--------|-------|
| Phone | 9175701111 |
| WhatsApp | wa.me/919175701111 |
| Telegram | t.me/vpschooloftrading |
| Instagram | @vpschooloftrading |
| Website | vpschooloftrading.in |

---

## ✨ Features Summary

- 🌙 **Dark Premium Theme** — Black + Deep Orange + Gold
- 📱 **Fully Responsive** — Mobile, Tablet, Desktop
- 🎞️ **Smooth Animations** — Fade-in, hover zoom, counter animation
- 📢 **Scrolling Announcement Bar** — Admin-controlled
- 🎥 **YouTube Testimonials** — Auto-embed from admin panel
- 🔐 **Secure Admin Panel** — JWT-style bearer token auth
- 💬 **WhatsApp Integration** — Auto-message with pre-filled text
- 📊 **Stock Ticker Background** — Animated in hero section
- 🔼 **Back to Top Button** — Appears on scroll
- 🌐 **SEO-Friendly** — Meta tags, semantic HTML
- 🚫 **Custom 404 Page** — Branded error page

---

*Built for Vishnukant Phafat School of Trading — The Journey Towards Financial Independence* 🏆
