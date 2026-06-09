# Madhavrai Technologies — Website

A modern, responsive website for Madhavrai Technologies built with pure HTML, CSS, and JavaScript. No frameworks or build steps required.

---

## 📁 Project Structure

```
madhavrai/
├── index.html          ← Main page
├── css/
│   └── style.css       ← All styles
├── js/
│   └── main.js         ← Animations, canvas, interactions
├── vercel.json         ← Vercel deployment config
└── README.md
```

---

## 🚀 Deploy to Vercel (Step-by-Step)

### Option A: Deploy via Vercel CLI (Recommended)

1. **Install Node.js** (if not already)  
   Download from https://nodejs.org — install the LTS version.

2. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

3. **Open terminal in the project folder**
   ```bash
   cd madhavrai
   ```

4. **Login to Vercel**
   ```bash
   vercel login
   ```
   Follow the link it prints — log in or create a free account at vercel.com.

5. **Deploy**
   ```bash
   vercel
   ```
   - It will ask: "Set up and deploy?" → **Y**
   - "Which scope?" → select your account
   - "Link to existing project?" → **N**
   - "Project name?" → type `madhavrai-technologies` or press Enter for default
   - "In which directory?" → press Enter (current folder `.`)
   - It will deploy and give you a URL like `https://madhavrai-technologies.vercel.app` ✅

6. **Deploy to production**
   ```bash
   vercel --prod
   ```

---

### Option B: Deploy via GitHub + Vercel Dashboard (Zero CLI)

1. **Create a GitHub account** at https://github.com (if you don't have one)

2. **Create a new repository**
   - Go to https://github.com/new
   - Name it `madhavrai-technologies`
   - Keep it public or private (both work)
   - Click "Create repository"

3. **Upload your files**
   - Click "uploading an existing file" on the repo page
   - Drag and drop all the files from the `madhavrai/` folder
   - (Upload: `index.html`, `vercel.json`, and folders `css/` and `js/`)
   - Click "Commit changes"

4. **Connect to Vercel**
   - Go to https://vercel.com and sign up / log in
   - Click "Add New → Project"
   - Click "Import" next to your GitHub repo
   - Leave all settings as default (Framework: Other, Root: `.`)
   - Click **Deploy**

5. **Done!** Your site will be live at `https://madhavrai-technologies.vercel.app` within ~30 seconds.

---

## 🌐 Custom Domain (Optional)

Once deployed on Vercel:
1. Go to your project on vercel.com
2. Click **Settings → Domains**
3. Enter your domain (e.g. `madhavrai.tech`) and follow DNS instructions

---

## ✏️ How to Update Content

All content is in `index.html`. Key sections to customize:

| What to change | Where in index.html |
|---|---|
| Phone number | Search `+91 98765 43210` |
| Email | Search `hello@madhavrai.tech` |
| Location | Search `Mumbai, India` |
| Hero headline | `class="hero-headline"` |
| Service descriptions | `class="service-card"` sections |
| Testimonials | `class="testimonial-card"` sections |

---

## 📬 Making the Contact Form Work

Currently the form shows a success message only (frontend only). To actually receive emails:

**Option 1 — Formspree (free, easiest)**
1. Go to https://formspree.io and create a free account
2. Create a new form → copy your form endpoint URL
3. In `index.html`, change the `<form>` tag to:
   ```html
   <form class="contact-form" id="contactForm" action="https://formspree.io/f/YOUR_ID" method="POST">
   ```
4. In `js/main.js`, remove the `form.addEventListener('submit', ...)` block or let Formspree handle the redirect.

**Option 2 — Netlify Forms** (if you move hosting to Netlify)  
Add `netlify` attribute to the form tag.

---

## 🎨 Changing Colors

Edit CSS variables at the top of `css/style.css`:
```css
:root {
  --indigo: #4F46E5;   ← Primary brand color
  --cyan: #06B6D4;     ← Accent color
  --navy: #0A1628;     ← Background dark
}
```

---

Built with ❤️ for Madhavrai Technologies.
