<h1 align="center">Hi, I'm Saranya Kamaraj 👋</h1>

<p align="center">
  <b>Backend &amp; Full-Stack Developer · B.Tech CSE @ IIIT Kottayam · Research Intern @ IIIT Nagpur</b><br/>
  I build secure REST APIs and full-stack apps, and turn AI/ML models into products people can actually use.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/saranya-kamaraj/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:kamarajsaranya3@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://trouble-trackers-final.vercel.app"><img src="https://img.shields.io/badge/Live%20project-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Live project"/></a>
</p>

---

## 🙋‍♀️ About me

- 🎓 B.Tech in Computer Science and Engineering at **IIIT Kottayam** (2023 – 2027)
- 🔬 Research Intern at **IIIT Nagpur** (2026): deep learning for fine-grained image classification
- 💻 I like taking a project all the way: data model, API, UI, tests, CI and a live deployment
- 🔐 I care about security by design: JWT and role-based access, encryption, safe secret handling
- 🎯 Looking for **Software Engineer roles and internships in backend, full-stack and applied AI**
- ⚡ Interests: backend systems, application security, computer vision and NLP
- 🗣️ English, Tamil, Hindi, Malayalam

---

## 🛠️ Tech stack

<p>
  <b>Languages</b><br/>
  <img src="https://skillicons.dev/icons?i=py,java,cpp,js,ts,r&theme=dark" alt="Python, Java, C++, JavaScript, TypeScript, R"/>
</p>
<p>
  <b>Backend and APIs</b><br/>
  <img src="https://skillicons.dev/icons?i=nodejs,express,django,flask&theme=dark" alt="Node.js, Express, Django, Flask"/><br/>
  <img src="https://img.shields.io/badge/Django%20REST%20Framework-A30000?style=for-the-badge&logo=django&logoColor=white" alt="Django REST Framework"/>
  <img src="https://img.shields.io/badge/JWT%20%2B%20RBAC-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT and RBAC"/>
</p>
<p>
  <b>Frontend</b><br/>
  <img src="https://skillicons.dev/icons?i=react,vite,tailwind,bootstrap,html,css&theme=dark" alt="React, Vite, Tailwind CSS, Bootstrap, HTML, CSS"/>
</p>
<p>
  <b>Databases</b><br/>
  <img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,sqlite,prisma&theme=dark" alt="PostgreSQL, MySQL, MongoDB, SQLite, Prisma"/>
</p>
<p>
  <b>DevOps and tools</b><br/>
  <img src="https://skillicons.dev/icons?i=linux,docker,kubernetes,terraform,githubactions,git,postman,firebase,vercel,jest&theme=dark" alt="Linux, Docker, Kubernetes, Terraform, GitHub Actions, Git, Postman, Firebase, Vercel, Jest"/>
</p>
<p>
  <b>AI / ML</b><br/>
  <img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn,opencv&theme=dark" alt="PyTorch, TensorFlow, scikit-learn, OpenCV"/><br/>
  <img src="https://img.shields.io/badge/Hugging%20Face%20Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face Transformers"/>
  <img src="https://img.shields.io/badge/Gemini%20API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini API"/>
  <img src="https://img.shields.io/badge/Ray-028CF0?style=for-the-badge&logo=ray&logoColor=white" alt="Ray"/>
</p>

---

## 🚀 Featured projects

### 🏠 [Trouble Trackers](https://github.com/saran-2004/Trouble-Trackers-Final): Hostel Complaint Management System
**[Live demo](https://trouble-trackers-final.vercel.app)** · MERN · Team project

Students raise hostel complaints with photos, and admins track, resolve and analyze them across the hostel.
- 🤖 **AI auto-categorization** with the Gemini API, plus a keyword fallback so it never blocks a complaint
- 🔐 JWT auth with refresh tokens and roles (student, admin, superadmin); students only see their own complaints
- 📊 Analytics dashboards, email notifications on register and resolve, ImageKit image uploads
- ✅ Jest tests in CI, deployed on Vercel (frontend), Render (API) and MongoDB Atlas

`React` `TypeScript` `Tailwind` `Node.js` `Express` `MongoDB` `Gemini API` `Jest`

### ⚽ [TurfSpot](https://github.com/saran-2004/turfspot): Sports turf booking platform
**[Live demo](https://turfspot-steel.vercel.app)**

Players book sports courts by the hour, venue owners manage courts and earnings, admins approve venues.
- 🚫 No double bookings: a database `UNIQUE` constraint per court and hour, so simultaneous bookings can't both win
- ⏳ 10-minute slot holds with a live countdown, released by a background job
- 💳 Razorpay payments with HMAC signature checks and automatic refunds; Google sign-in
- 🧪 Unit, API and browser tests in GitHub Actions CI

`React 19` `TanStack Query` `Express 5` `PostgreSQL` `Prisma` `zod` `Razorpay` `Neon`

### 🎋 BamboTAP: Explainable bamboo species classification · *Research, IIIT Nagpur*
Fine-grained plant classification from real field photos, where species look almost identical.
- 🧠 Attention-based CNN and Transformer models with domain-adaptive prompt learning and transfer learning, in PyTorch
- 🧹 Data pipeline for messy field images: cleaning, deduplication, class balancing, segmentation and augmentation
- 💡 LLM-generated rationales that explain each prediction (explainable AI), plus baseline comparisons and failure analysis

`Python` `PyTorch` `Transformers` `Computer Vision`

### 🔐 [Secure Exam Question Paper Access System](https://github.com/saran-2004/Secure-Exam-Question-Paper-Access-System) · *Team project with [Hima Prasobh](https://github.com/clearlynew) and [Rinu Ann](https://github.com/rinuannvarghese05-bit)*
Keeps exam papers locked until the right people unlock them together, at the right time. · 🌐 **[Live demo](https://exammmiiitkottayam.vercel.app)**
- 🔑 Papers encrypted with **AES-256-GCM**; the key is split with **Shamir's Secret Sharing** (k-of-n, over GF(256)), so no single authority can open a paper alone
- ⏰ Time-locked decryption and an HMAC-chained, tamper-evident audit log; failed unlocks reveal nothing about why they failed
- 🔄 Rotating refresh tokens with reuse detection, rate limiting, and a CSP-hardened web frontend
- 🛡️ **My part:** authentication and role-based authorization: signup and login with bcrypt password hashing, JWT verification middleware, and role guards for paper setters, approvers and invigilators

`Node.js` `Express` `MongoDB` `JWT` `AES-256-GCM`

---

## 🧪 More projects

| Project | What it does | Stack |
|---|---|---|
| [AI-Powered Review Analytics](https://github.com/saran-2004/ai-powered-review-system) | Serves a RoBERTa model through Django for sentiment analysis, fake-review detection and rating prediction, in multiple languages | Django, Hugging Face, PyTorch |
| [MACSEA](https://github.com/saran-2004/macsea) | 5 cooperating agents on Ray schedule ML jobs for cleaner power; about 18% less carbon and 30% less energy than HEFT in a 100-job simulation | Python, Ray, Flask |
| EcoRoute India | Compares travel routes by estimated CO₂, with OSRM routing, geocoding, a Leaflet map and a Random Forest emissions model | R Shiny, Leaflet, OSRM |
| [openfaas-cicd](https://github.com/saran-2004/openfaas-cicd) | Serverless functions on OpenFaaS, provisioned with Terraform and deployed by GitHub Actions | OpenFaaS, Terraform |
| [gps-microservice](https://github.com/saran-2004/gps-microservice) | Containerized Flask microservice with Kubernetes manifests | Flask, Docker, Kubernetes |

---

## 📊 GitHub stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=saran-2004&show_icons=true&hide_border=true&theme=tokyonight&count_private=true" height="165" alt="GitHub stats"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=saran-2004&layout=compact&hide_border=true&theme=tokyonight&langs_count=8" height="165" alt="Top languages"/>
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=saran-2004&hide_border=true&theme=tokyonight" alt="GitHub streak"/>
</p>

---

<p align="center">
  📫 Open to internships, full-time roles and collaborations. The fastest way to reach me is <a href="https://www.linkedin.com/in/saranya-kamaraj/">LinkedIn</a>.
</p>
