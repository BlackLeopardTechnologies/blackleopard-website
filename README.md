# BlackLeopard Technologies — Website

## Deploy to Vercel in 3 Steps

### Step 1 — Upload to GitHub
1. Go to [github.com](https://github.com) and sign in (or create a free account)
2. Click **New repository**
3. Name it `blackleopard-website`, set it to **Private**, click **Create repository**
4. Upload all the files in this folder to that repository

### Step 2 — Connect to Vercel
1. Go to [vercel.com](https://vercel.com) and sign in with your GitHub account
2. Click **Add New Project**
3. Select your `blackleopard-website` repository
4. Leave all settings as default — Vercel detects Vite automatically
5. Click **Deploy**

Your site will be live in about 60 seconds at a `vercel.app` URL.

### Step 3 — Add Your Custom Domain
1. In your Vercel project, go to **Settings → Domains**
2. Add your domain (e.g. `blackleopardtech.com`)
3. Follow the DNS instructions Vercel provides

---

## Customise Your Contact Form
The contact form currently shows a success message without sending an email.  
To receive real enquiries by email, sign up free at [formspree.io](https://formspree.io):
1. Create a form and copy your form endpoint URL
2. Open `src/pages/Contact.jsx`
3. Replace the `submit` function with a fetch call to your Formspree URL

---

## Update Your Phone Number & Email
Search the project for `+233000000000` and `info@blackleopardtech.com` and replace with your real details.

---

## Pages
| URL | Page |
|-----|------|
| / | Home |
| /services | All Services |
| /isp-packages | Internet Packages |
| /training | Training Courses |
| /about | About Us |
| /contact | Contact Form |
