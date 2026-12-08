# Hi there, I'm Joel Gaspar 👋

Recent **Computer Engineering** graduate from **IPB (ESTiG)** 🎓 · Open to new opportunities in IT

🌐 [joelgaspar.dev](https://www.joelgaspar.dev) · 💼 [LinkedIn](https://www.linkedin.com/in/joel-gaspar-4952361b7/) · ✉️ joelfgaspar10@gmail.com

---

### 🛠️ Tech Stack & Skills

<p align="left">
  <!-- Languages & Frontend -->
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" />
  <br>
  <!-- Mobile Development -->
  <img src="https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Expo-000000?style=for-the-badge&logo=expo&logoColor=white" />
  <br>
  <!-- Backend, Database & Cloud -->
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white" />
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" />
  <br>
  <!-- Tools & Infra -->
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" />
  <img src="https://img.shields.io/badge/Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white" />
  <img src="https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white" />
</p>

---

### 🚀 Featured Projects

#### 🎬 VIEW – AI-Powered Movie & TV Series Tracker App
*Bachelor's Final Project | **Final Grade: 19 / 20** 🏆*
- Cross-platform mobile app (**Android & iOS**) built with **React Native**, **TypeScript** and **Expo**.
- Integrated AI chatbot (LLM) backed by **FastAPI** for real-time movie and series recommendations.
- Release calendar, advanced search (**TMDb API**), personal watchlists and push notifications via **Firebase (FCM)**.

#### ⛽ abastecer-mcp – AI Assistant for Portuguese Fuel Prices
*Personal Project | MCP Server*
- **MCP (Model Context Protocol)** server built with **Node.js** and **TypeScript** that connects AI assistants such as Claude to official fuel price data from **DGEG**.
- Lets the assistant query fuel stations and prices in natural language, using real public data instead of guessing.
- Runs locally; demo and project page available on [joelgaspar.dev](https://www.joelgaspar.dev).

#### 🤖 Local RAG Agent – Private Document Assistant
*Personal Project | 100% Local AI Pipeline*
- Full-stack RAG (Retrieval-Augmented Generation) system that runs entirely offline: no data or queries ever leave the local machine.
- Local LLM inference via **Ollama** (LLaMA 3.2) and **nomic-embed-text** embeddings, with **Qdrant** as the vector database.
- **FastAPI** backend for document upload (PDF/TXT/MD), chunking, semantic search and chat, plus document management.
- Every answer is grounded in the uploaded documents, with automatic source citation (document name + page).
- **Next.js** frontend with drag-and-drop upload, document sidebar, live service status and source highlighting.
- Fully containerised with **Docker Compose**.

#### 🥩 Bísaro do Planalto – E-commerce for a Traditional Sausage Brand 🚧 *(In Testing)*
*Client Project | Full-Stack Web*
- Custom online store built with **Next.js**, **React**, **TypeScript**, **Tailwind CSS** and **Supabase** (PostgreSQL, Auth).
- Product catalogue of traditional Bísaro pork products, with cart and checkout via **EuPago** (**MB WAY**, **Multibanco** and card), with payment data never handled by the store.
- Payment confirmation through webhooks, with order status updates and handling of failed or unpaid orders.
- Transactional order emails with **Resend**, deployed on **Netlify**.
- Security with **Row Level Security** and **Zod** validation.

#### 🕯️ Arômea – E-commerce for a Handmade Candle Brand 🚧 *(In Development)*
*Client Project | Full-Stack Web*
- Custom online store built with **Next.js**, **TypeScript**, **Tailwind CSS** and **Supabase** (PostgreSQL, Auth, Storage).
- Product catalogue with sizes, cart and checkout with **MB WAY** and bank transfer, with server-side price calculation.
- Admin dashboard for products, orders and customer reviews, with sales statistics and reports.
- Security with **Row Level Security** and **Zod** validation.

#### 🏗️ SV Smarter – Construction Management Platform (Web + Mobile) 🚧 *(In Client Testing)*
*Client Project | Team Project (Frontend)*
- Cross-platform app (**web, Android, iOS**) built with **Flutter**, **Dart** and **Firebase** (Firestore, Auth, Storage, Cloud Functions) with **Node.js**.
- Projects, contracts and progress billing with Excel import and PDF generation, plus a client portal.
- Finance workflow from supplier orders to invoices, validation and daily payment maps, with scheduled reports and per-user permissions.
- Critical business logic in Cloud Functions with transactions, protected by tested security rules.
- Automated tests with Firebase emulators and a custom design system.

#### 🏛️ Tó Parish Website 🚧 *(In Development)*
*Personal Project | Web Development*
- Multilingual portal (**PT, FR, ES, EN**) built with **Next.js**, **TypeScript**, **Tailwind CSS**, **Prisma** and **PostgreSQL**.
- Custom admin dashboard for notices, news, events, gallery and messages.
- Online document requests with email confirmation and status tracking.
- Built to **WCAG 2.1 AA** accessibility standards and GDPR-compliant, with no third-party cookies.

#### 💼 Personal Portfolio – [joelgaspar.dev](https://www.joelgaspar.dev)
*Personal Project*
- Built with **React**, **Vite**, **TypeScript** and **Tailwind CSS**, with light/dark mode and three languages (PT, EN, ES).

---

### 👥 Leadership & Associations

- **President / Magíster** — Real Tuna Universitária de Bragança (2023–2024)
- **Treasurer** — Computer Engineering Student Association, IPB (2021–2022)
- **President** — Student Association, EBS Mogadouro (2018–2019)

---

📍 **Location:** Bragança, Portugal · 🗣️ Portuguese · Spanish · English
