<h1 align="center">Anshika Khare</h1>
<p align="center"><strong>Full-stack developer</strong> &nbsp; / &nbsp; B.Tech CSE at AKTU</p>

## About Me

I build storefronts, APIs and real-time dashboards with TypeScript and Python. I’m especially interested in how web apps handle concurrent requests and stream results to users.

## Tech Stack

<img src="https://skillicons.dev/icons?i=java,py,js,ts,react,nextjs,tailwind,fastapi&amp;theme=dark" width="432" alt="Java, Python, JavaScript, TypeScript, React, Next.js, Tailwind CSS and FastAPI" />
<br/>
<img src="https://skillicons.dev/icons?i=postgres,supabase,git,github,docker,vercel&amp;theme=dark" width="322" alt="PostgreSQL, Supabase, Git, GitHub, Docker and Vercel" />

## Projects

### [AaaS Atelier](https://github.com/AnshikaKhare031/AaaS) · Crochet storefront

I built [AasCreation](https://aaas-vert.vercel.app/) for a handmade crochet business. Customers browse made-to-order bags and accessories. Behind the storefront, staff use seven admin pages to manage stock, prices, orders and sales.

Two checkout requests can reach the server before either finishes. I added a 30-second PostgreSQL lock per order so only one request can [create a Razorpay order](https://github.com/AnshikaKhare031/AaaS/blob/main/lib/payment/create-order.ts) at a time. I wrote 25 tests covering concurrent requests, ownership checks, invalid amounts and gateway failures.

![Next.js](https://img.shields.io/badge/Next.js-334155?style=flat) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-334155?style=flat) ![Razorpay](https://img.shields.io/badge/Razorpay-334155?style=flat)

### [SETU](https://github.com/Hack-Quest/Setu) · Disaster relief coordination

Our Google Solution Challenge team built a disaster relief prototype that matches incident reports with volunteers by location, skills and availability. A coordinator can review a match and a volunteer can follow the assignment through to completion.

I built four FastAPI endpoints and integrated our team’s classifier to turn free-text reports into structured records. I [connected two dashboards](https://github.com/Hack-Quest/Setu/commit/40b28f34) and built a Leaflet map that refreshes every 10 seconds, grouping nearby incidents while keeping urgent reports visible.

![Python](https://img.shields.io/badge/Python-334155?style=flat) ![FastAPI](https://img.shields.io/badge/FastAPI-334155?style=flat) ![Leaflet](https://img.shields.io/badge/Leaflet-334155?style=flat)

### [Rezolve](https://github.com/Hack-Quest/Rezolve) · Real-time security analysis

Our team built a system that turns a security alert into a brief for an analyst. Four AI agents check simulated company records and response playbooks to identify affected systems, explain the risk and suggest next steps.

I built a [FastAPI event stream](https://github.com/Hack-Quest/Rezolve/commit/768cba06) and a [React hook](https://github.com/Hack-Quest/Rezolve/commit/446d3771) so analysts can see each agent’s findings as they arrive. An [in-memory store](https://github.com/Hack-Quest/Rezolve/commit/58038036) lets the dashboard retrieve completed results during the session.

![React](https://img.shields.io/badge/React-334155?style=flat) ![FastAPI](https://img.shields.io/badge/FastAPI-334155?style=flat) ![SSE](https://img.shields.io/badge/SSE-334155?style=flat)

### [AI Social Post Generator](https://github.com/AnshikaKhare031/ai-social-post-generator) · Posts and reel scripts

A creator writing a caption can start with product details, a platform and a tone. For a reel, they can start with a topic and get a short script. I designed separate prompts for those two writing tasks.

I connected the [React editor](https://github.com/AnshikaKhare031/ai-social-post-generator/blob/main/client/src/pages/CreatePost.jsx) to the [Groq API](https://github.com/AnshikaKhare031/ai-social-post-generator/blob/main/server/services/ai_service.py) through FastAPI. Creators can copy a draft or sign back in to find earlier posts. I used JWT authentication for generation and history requests.

![React](https://img.shields.io/badge/React-334155?style=flat) ![FastAPI](https://img.shields.io/badge/FastAPI-334155?style=flat) ![Groq](https://img.shields.io/badge/Groq-334155?style=flat)

## GitHub Stats

<p align="center">
  <img height="155" src="https://github-stats-extended.vercel.app/api?username=AnshikaKhare031&amp;show_icons=true&amp;theme=github_dark&amp;hide_border=true&amp;hide_rank=true&amp;hide=stars,issues" alt="Anshika’s commits, pull requests and repository contributions" />
  <img height="155" src="https://github-stats-extended.vercel.app/api/top-langs/?username=AnshikaKhare031&amp;layout=compact&amp;theme=github_dark&amp;hide_border=true" alt="Most used languages in my public repositories" />
  <br/>
  <img width="440" src="https://streak-stats.demolab.com/?user=AnshikaKhare031&amp;theme=github-dark&amp;hide_border=true" alt="GitHub contributions and coding streaks" />
</p>
