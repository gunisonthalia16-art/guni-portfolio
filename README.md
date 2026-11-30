# Guni Sonthalia — Personal Portfolio Website

A modern, responsive, and elegant personal portfolio website designed for **Guni Sonthalia**, undergraduate Computer Science Engineering student at **Rishihood University, Sonipat**.

Built with semantic **HTML5**, modern **CSS3**, and lightweight vanilla **JavaScript**.

---

## 🌟 Key Highlights & Features

- **Modern Visual Identity:** Dark/Light theme mode switch with smooth transitions and persistent state via `localStorage`.
- **Aesthetic Glassmorphism:** Deep sleek palette with glowing ambient backdrop orbs, subtle borders, and interactive card elevations.
- **Interactive Terminal Hero:** Live code snippet showcasing programming fundamentals (`class ComputerScienceEngineer`).
- **Comprehensive Sections:**
  - **About Me:** Personal narrative, core engineering philosophy, and personal snapshot card.
  - **Education:** Timeline showing B.Tech in CSE at Rishihood University and CBSE Senior Secondary foundation.
  - **Skills & Toolkit:** Grouped badges covering Python, MySQL, Linux CLI, Git, VS Code, and Scratch game dev.
  - **Projects & Academic Work:** Highlight cards for Healthcare Database System, Python Logic Suite, Scratch Game Dev, and Innovation research.
  - **Strengths & Personal Qualities:** 6 core behavioral attributes (Curiosity, Adaptability, Empathy, Attention to Detail, Persistence, Reflection).
  - **Interests & Beyond Code:** Drawing, Music, Public Speaking, and Lifelong Learning.
  - **Philosophy & Vision:** Guiding personal quotes and long-term tech aspirations.
  - **Contact & Collaboration:** Direct reach-out channels, location details, and an interactive message form.
- **Mobile Responsive:** Adaptive grid and flex layouts, accessible touch targets, and a collapsible mobile navigation drawer.

---

## 📁 File Structure

```text
guni-portfolio/
├── index.html       # Main semantic markup with all resume & portfolio content
├── style.css        # Responsive CSS styling, custom properties & dark/light themes
├── script.js       # Theme toggle, mobile menu drawer, scroll spy & form handler
└── README.md        # Guide & documentation
```

---

## 🚀 How to View Locally

### Option 1: Direct File Open
Simply double-click `index.html` or open it in any web browser (Google Chrome, Safari, Firefox, Edge).

### Option 2: Local HTTP Server (Python)
If you prefer running a local server:
```bash
cd /Users/gunisonthalia/.gemini/antigravity/scratch/guni-portfolio
python3 -m http.server 8000
```
Then visit [`http://localhost:8000`](http://localhost:8000) in your browser.

---

## ✏️ Easy Customizations

1. **Social & Professional Links:**
   - In `index.html`, search for `https://linkedin.com` and `https://github.com` and replace them with your actual profile URLs.
2. **Profile Image:**
   - In the Hero section, you can optionally replace the `hero-code-card` or add an `<img>` tag with your headshot or avatar.
3. **Email Address:**
   - Update `guni.sonthalia@rishihood.edu.in` in `index.html` to your preferred personal or university email address.
4. **Resume Download:**
   - You can add your PDF resume (e.g., `resume.pdf`) into the folder and link it directly via `<a href="resume.pdf" download class="btn btn-primary">Download Resume</a>`.

---

## 🌐 Free Deployment Options

- **GitHub Pages:** Push this repository to GitHub and enable GitHub Pages in Settings -> Pages -> Deploy from branch (`main`).
- **Vercel / Netlify:** Drag-and-drop this folder for instant free SSL and a custom domain.
