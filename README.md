# Jonathan Mangiring Panggabean - Data Science Portfolio

**🔗 Live site: [jonathanmangiring.vercel.app](https://jonathanmangiring.vercel.app)**

[![Live on Vercel](https://img.shields.io/badge/Live-jonathanmangiring.vercel.app-000000?style=flat-square&logo=vercel&logoColor=white)](https://jonathanmangiring.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-jonathannmangiring-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jonathannmangiring/)
[![Tableau Public](https://img.shields.io/badge/Tableau-Public%20profile-E97627?style=flat-square&logo=tableau&logoColor=white)](https://public.tableau.com/app/profile/jonathan.panggabean/vizzes)

This repository holds the source of my personal portfolio website. I'm a **Data Science undergraduate at Telkom University Surabaya (GPA 3.57/4.00)**, a **Research Intern at CIRCLEST**, and an **ICDSG 2026 international conference presenter**. I'm open to **data science and data analyst internships**.

The site is bilingual (**English / Bahasa Indonesia**, switchable in the top-right corner) and designed to be easy for recruiters to scan: key facts first, then projects with clear results.

---

## What's on the site

| Section | Contents |
|---|---|
| **Hero** | Animated network graph of skill clusters, typewriter headline, CV download (EN / ID) |
| **About** | Who I am, GPA, current roles, contact details |
| **Experience** | CIRCLEST research internship, BPS Statistical Agent, Pawly Glitch (student business, CEO) |
| **Projects** | 7 featured data science projects with the problem, what I did, and the key results |
| **Dashboards** | 6 interactive Tableau Public dashboards |
| **Skills** | Programming, machine learning, deep learning, NLP & network analysis, statistics, visualization |
| **Leadership** | Organizational experience: budgets, teams, sponsors and fundraising |
| **Recognition** | ICDSG 2026 author and presenter, national competition finalist certificates, mentoring |
| **Contact** | Email, LinkedIn, GitHub, Tableau, CV download |

## Featured projects

| Project | Highlights | Code |
|---|---|---|
| **Scabies Classification using Two-Stage Fine-Tuning** | ResNet50 and MobileNetV2 on 1,725 skin images; MCC 0.7875, recall 0.9020; manuscript for JIKI | - |
| **Preloved Fashion: Network & Sentiment Research** | Scraped 8.5K+ products and reviews; Louvain found 507 communities and 236 KOLs; compared 4 classifiers | [repo](https://github.com/JonathanMangiring/preloved-sna-absa) |
| **Tokopedia Aspect Co-occurrence Network** | IndoBERT ABSA on ~40.6K reviews; delivery and service are the main complaint hotspots | [repo](https://github.com/JonathanMangiring/aspect-cooccurrence-network) |
| **E-Commerce Satisfaction & Sales Dashboard** | Tableau story with 9 visualizations; **finalist, SSDC 2025** (national) | [viz](https://public.tableau.com/app/profile/jonathan.panggabean/viz/SSDCWorkbook_17530292297530/Story1) |
| **House Price Prediction (Multiple Linear Regression)** | R² = 0.876 with statsmodels; **finalist, PIMTUS 2024** | - |
| **S&P 500 Momentum & Low-Volatility Factor Research** | 503 stocks over 2015–2026; IC analysis, robustness checks, transaction costs | [repo](https://github.com/JonathanMangiring/sp500-factor-research) |
| **Erigo Store Pricing & Discount Pipeline** | Scraper, ETL and SQLite; 95.5% of products on discount, 43.2% average discount | [repo](https://github.com/JonathanMangiring/erigo-data-pipeline) |

## How it's built

- **Plain HTML, CSS and JavaScript** in a single `index.html` file, with no framework and no build step.
- **Bilingual content:** every text appears in both languages (`lang="en"` / `lang="id"`), and a toggle shows one of them. The visitor's choice is remembered.
- **Dark, graph-inspired design:** the hero is a `<canvas>` network of skill clusters that drifts and reacts to the cursor, and pauses when it is off screen.
- **Responsive** for desktop, tablet and mobile, with a lightbox for certificates and charts.
- **Hosted on [Vercel](https://vercel.com).** Every push to `main` deploys the site automatically.

```
.
├── index.html            # the whole website
├── assets/
│   ├── cv/               # downloadable CV, English and Indonesian (PDF)
│   ├── img/              # certificates, activity photos, infographic
│   ├── projects/         # project charts
│   └── tableau/          # Tableau dashboard thumbnails
├── .gitignore            # keeps Vercel's local config and tokens out of git
├── .vercelignore         # files excluded from the deployment
└── README.md
```

## Run locally

No installation is needed. Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Contact

- 📧 [jojomangiring@gmail.com](mailto:jojomangiring@gmail.com)
- 💼 [linkedin.com/in/jonathannmangiring](https://www.linkedin.com/in/jonathannmangiring/)
- 📊 [Tableau Public](https://public.tableau.com/app/profile/jonathan.panggabean/vizzes)

---

<sub>🇮🇩 **Ringkasan:** Repository ini berisi kode website portofolio data science saya, yang tayang di [jonathanmangiring.vercel.app](https://jonathanmangiring.vercel.app). Website tersedia dalam Bahasa Inggris dan Bahasa Indonesia, berisi proyek, dashboard Tableau, pengalaman, sertifikat, serta CV yang bisa diunduh. Setiap perubahan yang di-push ke branch `main` otomatis ter-deploy ke Vercel.</sub>
