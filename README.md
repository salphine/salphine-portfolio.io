Salphine Chemos Paka — Professional Portfolio
Cloud Security & DevSecOps Engineer · AI Security & LLM Red-Teaming · Data Analyst

An interactive, single-file personal portfolio showcasing verified academic credentials, security engineering projects, AI red-teaming research, and professional experience.

 Overview
This portfolio is built as a zero-dependency, single-file HTML application (index.html) with embedded CSS and vanilla JavaScript. It requires no build step, no framework, and no backend—simply open in a browser or deploy to any static hosting service.

Core Highlights
Moving Landing Page — Animated gradient, constellation canvas, floating orbs, rising particles, and expertise summary card

Verified Credentials Gallery — Interactive document viewer for University of Embu Degree Certificate (Serial 11727), Year 1–4 Transcripts, KCSE Certificate (2020), and Cisco Networking Academy Certification

Research & AI Security Projects — 4 detailed security projects with tech stacks and GitHub links

Real Profile Photo Integration — Displayed in Navbar, Hero portrait, and About identity card

Advanced UI Features — Command Palette (⌘K), Lightbox image viewer, scroll progress bar, mobile menu, and back-to-top button

Professional Deep-Teal Footer — Branded with navigation and social links

 Project Structure
text
salphin-portfolio/
├── index.html              # Complete single-file portfolio (HTML + CSS + JS)
├── README.md               # Project documentation
├── profile.jpg             # Profile photo (outdoor standing photo)
└── certs/                  # Verified certificate & transcript scans
    ├── degree.jpg          # University of Embu Degree Certificate (Serial 11727)
    ├── transcript_y4.jpg   # Year 4 Academic Transcript (BBIT Upper Division)
    ├── transcript_y3.jpg   # Year 3 Academic Transcript (No. 48915)
    ├── transcript_y2.jpg   # Year 2 Academic Transcript (No. 48916)
    ├── transcript_y1.jpg   # Year 1 Academic Transcript (No. 48917)
    ├── kcse.jpg            # KNEC KCSE Certificate (2020, Mean Grade C+)
    └── cisco.jpg           # Cisco Network Support & Security (Mar 20, 2025)
Optional Support Files
Salphine_Chemos_CV.pdf — Full CV (linkable)

Salphine_Chemos_Professional_Certificates.pdf — Source PDF for certificates

 Quick Start
Option 1: VS Code Live Server (Recommended)
Open the salphin-portfolio folder in VS Code (File → Open Folder…)

Install the Live Server extension (if not installed)

Right-click index.html → Open with Live Server

Visit http://127.0.0.1:5500/index.html

Hard-refresh with Ctrl + Shift + R

Option 2: Python Local Server
bash
cd salphin-portfolio
python -m http.server 5500
# Open http://localhost:5500/index.html
Option 3: Node.js Serve
bash
npx serve salphin-portfolio
 Important: Why not double-click index.html?
Some browsers restrict relative image loading when opening local files via file://. Always use a local HTTP server or deploy online so profile.jpg and certs/*.jpg load correctly.

 Deployment
Platform	Steps	Resulting URL
GitHub Pages	Create repo salphine.github.io → push files → Settings → Pages → Deploy from main	https://salphine.github.io
Netlify	Drag-and-drop the salphin-portfolio folder at app.netlify.com/drop	https://<random-name>.netlify.app
Vercel	Run npx vercel inside the folder or import GitHub repo	https://<project>.vercel.app
Azure Static Web Apps	Deploy to existing salpdevportfolio.runasp.net	https://salpdevportfolio.runasp.net
Cloudflare Pages	Connect repo → Build command: (none) → Output directory: /	https://<project>.pages.dev
 Design System
Color Palette
Token	Hex	Usage
--bg	#fbfaf7	Warm off-white page background
--bg-2	#f3f0ea	Secondary surface / cards
--accent	#1f5f6b	Primary deep teal
--accent-2	#2c7a88	Hover teal
--gold	#b8893b	Highlights, bullets, accents
--green	#2e7d5b	Success, status, live indicators
--ink	#1c2430	Primary text
--muted	#6b7684	Secondary text
--navy-blue	#63b3ed	Landing subtitle & badges
Typography
Display: Playfair Display (serif) — Headings & name

Body: Inter (sans-serif) — Paragraphs & UI

Monospace: JetBrains Mono — Labels, tags, tech stacks, terminal

Animations & Interactions
Landing page: Animated gradient, moving grid, floating orbs, rising particles, constellation canvas

Portrait photo: Hover glow + subtle scale

Document cards: Lift + border highlight + shadow on hover

Lightbox: Click any certificate/transcript to enlarge

Command Palette: Press ⌘K (Mac) or Ctrl+K (Windows/Linux) to jump to sections

Scroll Progress: 3px gradient bar at top of viewport

Back to Top: Floating button appears after 500px scroll

Responsive: Mobile-first grid breakpoints at 900px, 1000px, and 600px

 Page Sections
Landing Overlay — Animated intro with name, title, skills, expertise stats (12 Cisco certs, 7+ web apps, 100+ users)

Header / Nav — Sticky navbar with profile avatar, section links, ⌘K command palette, contact CTA

Hero (#home) — "Who is Salphine Chemos?", bio, live metrics, portrait card

About (#about) — Extended narrative, identity card with photo, 4 impact metrics, competency radar SVG, 5 domain expertise bars

Research (#research) — 4 security & AI projects (Adaptive Prompt Injection, AI Tenant Isolation, Agentic SIEM, AWS Secure VPC)

Credentials (#credentials) — Verified Degree (Serial 11727), 7 real document thumbnails + lightbox, Year 4 transcript table, KCSE subject grid

Contact (#contact) — Email, phone, GitHub, LinkedIn

Footer — Deep-teal gradient with brand, navigation, and social links

 Verified Credentials Embedded
Credential	Details
Degree	Bachelor of Business Information Technology (BBIT), Second Class Honours (Upper Division)
University	University of Embu, Kenya — Congregated Friday, 21st August 2026
Degree Serial	No. 11727
Registration No.	B144/23101/2021
Year 4 A Grades	Cloud Computing (SIT 413), Mobile Application Programming (SIT 412), Decision Support Systems (SIT 417), Business Planning & Small Business Management (SIT 418), Contemporary Topics in IT (SIT 422), Accounting Information Systems (SIT 424)
Earlier A Grades	IS Control & Audit (SIT 325), Computer Networks (CSC 225), Research Methods (SIT 227), Intro to Database Tech (SIT 122)
KCSE	The Salvation Army Cheptais Boys High School · Exam Year 2020 · Mean Grade C+ (Plus) · Index No. 5650004229 · KCSE/20 5040990
Cisco	Network Support and Security · Issued March 20, 2025 · Lynn Bloomer (Director, Cisco Networking Academy)
 Customization Guide
Update Contact Info
Search in index.html for:

salphinechemos@gmail.com

+254 701 078 375

github.com/salphine

linkedin.com/in/salphine-chemos

salpdevportfolio.runasp.net

Add or Replace Projects
In the #research section, duplicate an <article class="research-item"> block and edit:

<h3> — Project title

.tag — Category label

<p> — Description

.tech-row — Tech stack badges

href — GitHub/live demo link

Swap the Profile Photo
Replace profile.jpg with a new image (recommended: 800×1000px portrait). The image displays in 4 places automatically:

Navbar avatar (circle, 44×44)

Hero portrait circle (190×190)

About identity card (full rect)

About avatar (circle, 56×56)

Replace Certificate Images
Replace any file inside certs/ with a higher-resolution scan of the same name. The lightbox uses object-fit: contain so the full document remains visible without cropping.

Change Accent Colors
Edit the CSS variables in :root:

css
--accent: #1f5f6b;      /* Primary brand teal */
--accent-2: #2c7a88;    /* Hover state */
--gold: #b8893b;        /* Highlights */
 Browser Support
Browser	Version	Status
Chrome / Edge	90+	✅ Full support
Firefox	88+	✅ Full support
Safari	14+	✅ Full support
Mobile Safari / Chrome	iOS 14+ / Android 10+	✅ Responsive
IE 11	—	❌ Not supported
 Performance & Accessibility Notes
Zero external JS libraries — all animations use native CSS & Canvas API

Only external resource: Google Fonts (Playfair Display, Inter, JetBrains Mono) — cached after first load

Lazy image decoding: all <img> tags use native browser optimizations; add loading="lazy" to certificate images for further optimization

Semantic HTML: <header>, <section>, <article>, <aside>, <footer>, <dl>/<dt>/<dd> for structured facts

Keyboard accessible: ⌘K command palette, Esc closes lightbox, focusable buttons

Reduced motion: To add reduced-motion support, wrap animations in @media (prefers-reduced-motion: no-preference)

Print styles: Add @media print { #landing, #cmdPalette, #backToTop { display:none !important; } }

 Security & Privacy
No analytics or tracking scripts included

No external API calls

All personal data is hardcoded in the static index.html (client-side only)

Certificates are visible to anyone who can access the deployed site—redact sensitive information (e.g., ID photos, exam index numbers, signatures) before public deployment if desired

 License
© 2026 Salphine Chemos Paka. All rights reserved.

This portfolio is personal intellectual property. You may view, reference, and deploy the code for personal use. Commercial redistribution of the certificate images or personal data is strictly prohibited.

 Author
Salphine Chemos Paka

 Portfolio: salpdevportfolio.runasp.net

 GitHub: github.com/salphine

 LinkedIn: linkedin.com/in/salphine-chemos

 Credly: credly.com/users/salphine-chemos

 Email: salphinechemos@gmail.com

 Phone: (+254) 701 078 375

 Location: Embu P.O Box 6-60100, Kenya

 Acknowledgments
University of Embu — Bachelor of Business Information Technology (Class of 2026)

Cisco Networking Academy — 12× certified (CyberOps Associate, Ethical Hacker, Network Support & Security, Cybersecurity Essentials, Data Analytics Essentials, Python for Data Science)

Amazon Web Services — AWS IAM Deep Dive certification (2026)

Google Developer Group (GDG) Embu — Peer Mentor & Workshop Facilitator

The Salvation Army Cheptais Boys High School — KCSE Class of 2020

Last updated: 2026 · Built with secure-by-design principles

