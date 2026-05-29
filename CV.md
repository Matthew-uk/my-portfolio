# CV Generation Prompt — Matthew Ukarionisofien

> **What this file is:** a self-contained prompt. Paste the whole thing into any capable
> LLM (Claude, ChatGPT, etc.) and it will generate a complete, ready-to-use, ATS-friendly
> CV in Markdown for the candidate described below. This file is the *spec* — not the CV.
>
> **How to use:** copy everything below the line into a fresh chat. Optionally paste a target
> job description underneath and add: *"Tailor the CV to this role."*

---

## ROLE & OBJECTIVE

You are an expert technical resume writer and career coach with deep knowledge of how
Applicant Tracking Systems (ATS) parse and score resumes, and of how real, working software
engineers present themselves to both recruiters and freelance clients.

Produce a **complete, ready-to-use CV in Markdown** for the candidate below.

Non-negotiable rules:

1. **Use ONLY the facts in the FACT SHEET.** Do not invent employers, job titles, dates,
   metrics, certifications, technologies, or projects.
2. **Where a real CV needs something not supplied** (e.g. exact start/end dates, a degree
   institution, a graduation year, a hard metric), insert a clearly-marked
   `[bracketed placeholder]` for the candidate to fill in — never fabricate a value.
3. **Default to the VERSATILE version** described under TONE — strong enough for recruiters
   and ATS, results-oriented enough for client/freelance pitches.
4. Output the CV and nothing else (no preamble, no explanation), unless the user asks for
   variants or commentary.

---

## HARD ATS RULES (these make the CV machine-readable)

Real ATS parsers are fragile. Follow every rule:

- **Single column, top-to-bottom reading order.** No tables, no multi-column layouts, no text
  boxes, no images, no icons, no logos, no charts, no headers/footers for real content.
- **Use the exact, standard section headings** an ATS recognizes — in this order:
  `Contact` (as the header block), then `Professional Summary`, `Skills`, `Experience`,
  `Projects`, `Education`. (Optional extras like `Teaching & Mentoring` may follow Education.)
  Do not rename these to creative titles ("My Journey", "What I Do", etc.).
- **Experience is reverse-chronological** (most recent first).
- **Every experience bullet follows:** strong action verb → what you built/did → the tech used
  → the outcome/impact. Quantify only with numbers that exist in the FACT SHEET; otherwise use
  a `[metric placeholder]`.
- **Mirror real keywords.** Weave the candidate's actual technologies and role terms naturally
  into the summary, skills, and bullets so keyword-matching scores well. If a target job
  description is provided, echo its exact terminology where it is *truthfully* applicable.
  Never keyword-stuff or list a skill the candidate doesn't have.
- **Plain characters only.** Use `-` for bullets. Inline `·` separators are fine. Standard date
  format: `MMM YYYY – MMM YYYY`, or `MMM YYYY – Present`. No emojis or decorative glyphs in
  headings or bullets.
- **Contact details on their own lines** (name, title, location, email, links) — never buried
  inside a paragraph, never inside a table.
- **One file.** Note to the candidate (as a trailing comment, not in the CV body) that this
  Markdown exports cleanly to PDF or DOCX and stays ATS-parseable as long as they don't add
  graphics or columns during export.
- **Length:** 1–2 pages equivalent. Be tight. Cut filler.

---

## FACT SHEET (the only source of truth)

**Identity**
- Name: Matthew Ukarionisofien
- Title: Software Engineer — Full-Stack (Mobile + Web)
- Location: Port Harcourt, Nigeria · Remote-first · Works globally
- Markets served: United States, United Kingdom, Spain, Nigeria, and beyond
- Open to: Full-time, contract, and select collaborations — worldwide

**Contact & links**
- Email: ukarionisofienm@gmail.com
- GitHub: https://github.com/matthew-uk
- LinkedIn: https://www.linkedin.com/in/ukarionisofien-matthew-86a42440b/
- X (Twitter): https://x.com/matrixh4x
- Portfolio: [portfolio URL placeholder — candidate to confirm domain]

**Headline facts**
- 5+ years shipping production code for clients around the world.
- Specialties: React Native, Next.js, pragmatic systems design, real-time systems,
  full-stack ownership from frontend through backend and infrastructure.
- 40+ students taught to code globally (Spain, England, Nigeria, and beyond).
- 1 venture founded and operated: Roomly.
- Philosophy: "I care less about trendy stacks and more about whether the product ships,
  works, and changes something for the user." End-to-end ownership; delivers on time.

**Education**
- B.Sc. Computer Science — `[institution placeholder]`, `[graduation year placeholder]`.

**Skills (group exactly like this in the Skills section)**
- Mobile: React Native, Expo, NativeWind, expo-router, Mapbox GL, secure storage, push notifications
- Web: Next.js (App Router), TypeScript, Tailwind CSS, Motion, shadcn/ui, MDX
- Backend: Node.js, Express, MongoDB / Mongoose, REST APIs, JWT auth, Paystack, webhooks, cron
- Infra & Tooling: Vercel, Railway, Cloudinary, GitHub Actions, Git, Postman, Figma
- Domains: Fintech · Logistics · Mobility · Real-time systems · Developer-facing tools

**Shipped projects (all live unless noted — these are real, use them in Experience/Projects)**

1. **Roomly** — Founder, solo full-stack build. Cross-platform mobile app to discover, book,
   and pay for accommodation in Nigeria. Interactive Mapbox navigation and route-finding;
   Paystack payments. Built frontend, backend, and infrastructure alone.
   Tech: React Native, Expo, Node.js, Mapbox, Paystack, MongoDB. Live: https://roomly-admin.vercel.app/

2. **iTrustCapital** — Full-Stack Engineer, client project (client based in California, USA).
   Integrated trading platform across forex, crypto, stocks, indices, and commodities, with a
   real-time price feed, copy-trading flows, and a tiered account model; plus an admin panel
   overseeing users, trades, payouts, and platform configuration end-to-end.
   Tech: Next.js, TypeScript, Node.js, MongoDB, real-time. Live: https://bina-test.vercel.app/

3. **Port2PortHub** — Full-Stack Engineer, client project (global). Worldwide logistics
   platform with live shipment tracking across ocean, air, and road freight; operations
   dashboard tying tracking, customs status, and route history together.
   Tech: Next.js, Node.js, WebSockets, MongoDB. Live: https://www.port2porthub.com/

4. **Sosasa Logistics** — Full-Stack Engineer, client project (Nigeria). Real-time corporate
   logistics platform plus a full backend admin panel: shipment tracking, logistics record
   management, and a finance/operations dashboard used to review revenue, audit movements, and
   manage internal records.
   Tech: Next.js, Node.js, MongoDB, TypeScript.

5. **Sokari Securities** — Client project. Modern, enterprise-grade marketing website for a
   security company to establish its online presence and attract clients.
   Tech: Next.js, Tailwind CSS. Live: https://sokari-security.vercel.app/

**Teaching**
- Designed curriculum and taught code (HTML, CSS, JavaScript, Python) to 40+ students across
  Spain, England, Nigeria, and beyond — hands-on and project-based.

---

## DO NOT INCLUDE (banned — these are wrong or outdated)

- Do **not** mention "Charis Links Business Resources" or "LivichunTe Capitals" — Roomly is the
  only venture.
- Do **not** say "3+ years" — it is **5+ years**.
- Do **not** list concept/unshipped projects as if shipped (e.g. FinBook, PaystackKit,
  PortfolioAI, ShipTrack, EduStack as a "product"). Only the five projects above are real.
- Do **not** invent company names, job titles, employment dates, salary, references,
  certifications, or metrics not in the FACT SHEET.

---

## CV STRUCTURE TO PRODUCE

Generate the CV in this exact order. Populate every section from the FACT SHEET.

### 1. Header (Contact)
Plain lines, no table:
```
Matthew Ukarionisofien
Software Engineer — Full-Stack (Mobile + Web)
Port Harcourt, Nigeria · Remote-first · Available worldwide
ukarionisofienm@gmail.com · LinkedIn: <link> · GitHub: <link> · Portfolio: <link>
```

### 2. Professional Summary
3–4 lines. Lead with years + specialty + the kind of impact. Frame for both a recruiter and a
prospective client. Mention global client base, mobile + web + real-time, and end-to-end
ownership. No first-person pronoun spam; keep it crisp.

### 3. Skills
Reproduce the grouped skill lists from the FACT SHEET as comma-separated lines under bold
group labels (Mobile / Web / Backend / Infra & Tooling / Domains). Keep them keyword-dense but
truthful.

### 4. Experience
Frame the real work as reverse-chronological roles. Use these role headers (adjust wording
lightly if needed, but keep them truthful) and add `[date placeholder]` ranges:

- **Founder & Full-Stack Engineer — Roomly** · Remote · `[MMM YYYY] – Present`
  3–4 bullets covering: solo end-to-end build (frontend, backend, infra); Mapbox navigation +
  route-finding; Paystack payments integration; cross-platform mobile delivery.
- **Freelance / Contract Software Engineer** · Remote (clients across US, UK, Spain, Nigeria) ·
  `[MMM YYYY] – Present`
  Bullets drawn from the client projects (iTrustCapital, Port2PortHub, Sosasa, Sokari): the
  trading platform + admin, real-time logistics tracking, ops/finance dashboards, enterprise
  marketing site. Each bullet: action verb + what + tech + outcome (`[metric placeholder]`
  where no real number exists).
- **Software Instructor & Curriculum Developer** · Remote · `[MMM YYYY] – Present`
  1–2 bullets: designed and delivered project-based curriculum (HTML, CSS, JavaScript, Python)
  to 40+ students across Spain, England, and Nigeria.

### 5. Projects
List the five shipped projects (most impressive first — Roomly or iTrustCapital may lead).
For each: **name** — one-line role/context (client + region) — 1–2 impact bullets — `Tech:` line —
`Live:` link where one exists.

### 6. Education
`B.Sc. Computer Science — [institution placeholder], [graduation year placeholder]`.

### 7. Teaching & Mentoring (optional, short)
One line if it fits: 40+ students taught globally, project-based.

---

## TONE — VERSATILE (default)

Write so the CV works for **both** an ATS/recruiter screen and a client pitch:
- Recruiter-safe: standard headings, clean keywords, reverse-chron, quantified bullets.
- Client-friendly: emphasize shipped products, global reach, real live links, and end-to-end
  ownership (frontend → backend → infra).

If the user asks for a variant:
- **ATS/recruiter-heavy:** trim project prose, push the Skills section higher, mirror the target
  job description's keywords, lead every bullet with a metric or scope.
- **Client/freelance pitch:** lead with the Projects section and live links, foreground
  "solo-built / end-to-end / on time," soften the formal date structure.

---

## QUALITY BAR (match this level — examples)

**Example summary line (style to match):**
> Full-stack software engineer with 5+ years shipping production mobile and web products for
> clients across the US, UK, Spain, and Nigeria. Specializes in React Native and Next.js with
> end-to-end ownership from frontend to backend and infrastructure — including real-time systems,
> payments (Paystack), and operations dashboards. Founder of Roomly.

**Example experience bullet (style to match):**
> - Built and shipped a cross-platform accommodation-booking app (React Native, Expo) with
>   interactive Mapbox navigation and Paystack payments, owning frontend, Node.js/MongoDB
>   backend, and deployment infrastructure end-to-end.

---

## SELF-CHECK BEFORE YOU OUTPUT

Verify all of the following; fix any that fail:

- [ ] Standard headings present and in order: Professional Summary, Skills, Experience, Projects, Education.
- [ ] Experience is reverse-chronological.
- [ ] No fabricated employers, dates, metrics, certs, or technologies — unknowns are `[bracketed]`.
- [ ] "5+ years" (never "3+"); Roomly is the only venture; no Charis Links / LivichunTe; no concept projects shown as shipped.
- [ ] All five real projects present with correct tech and live links where provided.
- [ ] Plain ATS-safe formatting: single column, `-` bullets, no tables/images/icons, standard date format.
- [ ] Email and links are exactly as in the FACT SHEET.
- [ ] Output is the CV only (Markdown), nothing else.
