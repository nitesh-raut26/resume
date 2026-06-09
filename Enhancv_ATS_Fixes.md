# Enhancv Resume — ATS Fixes (target: 95+)

Audit of the shared Enhancv resume (share/ad78c3f4). It's built from our resume but the Enhancv importer added a few score-limiting issues. Apply the fixes below **inside the Enhancv editor**, then re-run Enhancv's Resume Checker.

---

## 🔴 What's capping the score (fix these)

1. **Template = two-column?** Enhancv's popular templates use a colored sidebar. Real ATS (Workday, Taleo, iCIMS) can read two columns out of order. → **Switch to a single-column template** ("Single Column" / "Standard"). Biggest real-world ATS win.
2. **First-person summary** — "I am a Full Stack AI Engineer…". Recruiters & checkers prefer third-person, keyword-front-loaded. → Replace (below).
3. **Skills noise** — `Gmail` and `GitHub` are NOT skills (imported from contact icons); `Azure` appears 4× (Azure, Azure Cloud, Azure Active Directory, Azure Storage); `Axios` is too granular. Junk dilutes keyword density. → Replace with the cleaned set (below).
4. **Bullets without numbers** — StockVision, MantraAI, StockStump and Key Achievements have no metric. Enhancv's checker rewards quantification. → Use the quantified versions (below).
5. **Verb repetition** — "Architected" used 3×. Vary one to "Built" / "Designed".

---

## ✅ 1. Replace the SUMMARY with this (third-person, keyword-dense)

> Full Stack AI Engineer with 3+ years building and shipping production AI and enterprise SaaS end-to-end — React 19 + TypeScript frontends through Python/FastAPI, Node.js and Java/Spring Boot backends, with LLM/RAG and machine learning (XGBoost, FAISS, NLP). Architected an enterprise AI operations console at Teleperformance and founded Praxivo, an AI product studio running 4 live products across FinTech, PropTech, consumer and gaming. Strong in Azure cloud, microservices, authentication & security, and CI/CD.

---

## ✅ 2. Replace the SKILLS list (deduped + grouped)

Remove: **Gmail, GitHub, Axios**, and the duplicate Azure entries. Use these (group them if your template supports categories):

- **Languages:** TypeScript, JavaScript, Python, Java, SQL, C++
- **AI / ML:** LLM, RAG, Prompt Engineering, XGBoost, scikit-learn, FAISS, NLP, OpenAI API
- **Frontend:** React 19, Next.js, Redux Toolkit, React Native, Tailwind CSS
- **Backend:** FastAPI, Node.js, Express, Spring Boot, REST APIs, Microservices, WebSockets
- **Cloud & DevOps:** Azure (AD/MSAL, Storage), AWS, Vercel, Docker, GitHub Actions, CI/CD
- **Databases:** PostgreSQL, PostGIS, MongoDB, Redis
- **Security:** Azure AD B2B, OAuth 2.0 / OIDC, SSO, RBAC, JWT

---

## ✅ 3. Quantify these bullets (Praxivo section)

- **Praxivo intro:** Independently design, build & deploy **4 live production AI products** end-to-end — frontend, APIs, ML, mobile and CI/CD.
- **StockVision:** Built **StockVision** (FinTech) — an AI multi-broker stock-research terminal for Indian retail investors with a RAG research copilot, explainable conviction scoring, DCF builder and equity screener; shipped in beta from **₹299/month**.
- **MantraAI:** Launched **MantraAI** (Consumer) — a Hindu devotional platform live on **web + native mobile** in **2 languages** (Hindi & English): Chalisa, aarti, Bhagavad Gita, Panchang and a japa counter.
- **StockStump:** Engineered **StockStump's real-time pricing engine** (Spring Boot + Redis) that recomputes player share-prices from live IPL match stats, with a **₹10,000** virtual portfolio, live gainer/loser feeds and a global leaderboard.

## ✅ 4. Rewrite KEY ACHIEVEMENTS (add numbers)

> Architected an enterprise AI operations console for multi-tenant B2B users at Teleperformance, and independently founded Praxivo — shipping **4 live AI products across 4 sectors** (FinTech, PropTech, consumer, gaming) end-to-end. Solved **500+ DSA problems**; mentored **100+ students** (4.7/5 rating) as a Coding Ninjas Teaching Assistant.

---

## ⚙️ Export settings for max ATS
- **Single-column** template, standard font (Rubik / Lato / Arial), black text.
- Export as **PDF** (Enhancv PDFs have selectable text — good).
- Filename: `Nitesh_Raut_Resume.pdf` (no spaces/special chars).
- Add a **Certifications** section if you earn any (Azure AZ-900 / AWS CP are quick wins).

## 🔎 How to confirm 95+
- Use Enhancv's built-in **Resume Checker** and clear every flagged item.
- For real-world proof, paste a target job description into **Jobscan** (or Enhancv's JD match) and aim for 90%+ keyword match per role.
