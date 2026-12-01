<p align="center">
  <img src="./assets/hero.svg" width="100%" alt="Pankaj Vashisht — AI / LLM Engineer" />
</p>

<p align="center">
  <a href="https://www.pankajvashisht.in/">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2800&pause=700&color=A78BFA&center=true&vCenter=true&width=720&lines=Founding+Engineer+%40+Questera;Built+the+agent+loop+behind+Greta+(%24400K+in+4+weeks);I+ship+SaaS+products+end+to+end%2C+solo;Every+product+I+build+has+an+MCP+server" alt="Typing intro" />
  </a>
</p>

<p align="center">
  <a href="https://www.pankajvashisht.in/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/pankaj1998/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://x.com/pnkjvshsht1"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" /></a>
  <a href="mailto:pnkjvshsht1@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <img src="https://komarev.com/ghpvc/?username=Pankaj-bit361&style=for-the-badge&color=7c3aed&label=PROFILE+VIEWS" />
</p>

---

## ⚡ About me

```ts
const pankaj = {
  role:      "Founding Engineer @ Questera",
  building:  ["Greta", "Zealoop", "Volanea", "Velos", "Seovyn"],
  focus:     ["agent systems", "multi-model routing", "RAG", "LLM infra"],
  ships:     "end to end: architecture → cloud → production → users",
  openTo:    ["AI Engineer", "LLM Engineer", "Full-Stack"],
  basedIn:   "Delhi NCR, India",
};
```

## 🏗️ Greta at Questera

> **[greta.sh](https://www.greta.sh/)**: an AI app builder that went from launch to **$400K revenue in 4 weeks**. I lead its development.

- 🧠 **Agentic execution loop** with multi-model routing: a fast default tier that escalates to stronger models when a task gets hard, which cuts inference cost without hurting quality
- 📦 **Sandboxed code execution** for AI-generated apps: warm Kubernetes pod pools, shared pnpm stores, health-check plugins
- 🚀 **GKE → Azure AKS migration**, ~45× faster time-to-first-byte; **zero-downtime Firestore → MongoDB Atlas** migration
- 🤖 **Multi-agent pipeline** that generates and deploys SEO sites for users (Next.js static export, Cloudflare Pages)

## 🚀 What I've shipped

<table>
<tr>
<td width="50%" valign="top">

### 🎧 [Zealoop](https://www.zealoop.com/)
**AI support agent for SaaS teams**

6-stage turn pipeline: intent gate → query rewrite → hybrid retrieval → cross-encoder rerank → generate → validate. Says "I don't know" and hands off to a human instead of guessing.

`~$0.02 / resolution` · `<2s first reply` · `HMAC-signed write path`

<a href="https://github.com/Pankaj-bit361/zealoop-mcp"><img src="https://img.shields.io/badge/MCP_Server-1f2937?style=flat-square" /></a>
<a href="https://github.com/Pankaj-bit361/zealoop-js"><img src="https://img.shields.io/badge/JS_SDK-1f2937?style=flat-square" /></a>

</td>
<td width="50%" valign="top">

### ✉️ [Volanea](https://www.volanea.com/)
**Email API + agentic inboxes on AWS SES**

Multi-tenant delivery with layered validation (syntax, DNS/MX, disposable detection, SMTP probing, suppression) and a 4-phase bounce classifier.

`AWS SES` · `distributed prober` · `bounce analytics`

<a href="https://github.com/Pankaj-bit361/volanea-mcp"><img src="https://img.shields.io/badge/MCP_Server-1f2937?style=flat-square" /></a>
<a href="https://github.com/Pankaj-bit361/volanea-send-email"><img src="https://img.shields.io/badge/GitHub_Action-1f2937?style=flat-square" /></a>
<a href="https://github.com/Pankaj-bit361/volanea-integrations"><img src="https://img.shields.io/badge/Integrations-1f2937?style=flat-square" /></a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎬 [Velos](https://velosapps.com/)
**AI content generation & auto-publishing**

Text-to-image, reference conditioning and video generation, plus a scheduler that publishes for creators. Cleared Meta App Review for advanced Instagram Graph API permissions.

`image + video gen` · `Instagram Graph API` · `scheduling`

<a href="https://github.com/Pankaj-bit361/velos-mcp"><img src="https://img.shields.io/badge/MCP_Server-1f2937?style=flat-square" /></a>
<a href="https://github.com/Pankaj-bit361/velos-sdk"><img src="https://img.shields.io/badge/SDK-1f2937?style=flat-square" /></a>

</td>
<td width="50%" valign="top">

### 📈 [Seovyn](https://seovyn.com/)
**SEO articles that publish themselves**

Researches, writes, quality-scores and auto-publishes articles to any framework: Astro, Nuxt, SvelteKit, Remix, Eleventy or plain HTML.

`content agents` · `auto-publish` · `multi-framework`

<a href="https://github.com/Pankaj-bit361/seovyn-mcp"><img src="https://img.shields.io/badge/MCP_Server-1f2937?style=flat-square" /></a>
<a href="https://github.com/Pankaj-bit361/seovyn-sdk"><img src="https://img.shields.io/badge/SDK-1f2937?style=flat-square" /></a>

</td>
</tr>
</table>

## 🌱 Open source & recognition

- 🔧 **[n8n-io/nod#1476](https://github.com/n8n-io/nod/pull/1476)** (merged): found and fixed an MCP bug where `structuredContent` never reached the model when the text block was only a summary
- 🏆 **Top 2% national finalist** (team), India AI Impact Buildathon by HCL GUVI, 2026

## 🛠️ Tech I use

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,js,python,nodejs,express,nextjs,react,tailwind,mongodb,postgres,redis,firebase&theme=dark" /><br/>
  <img src="https://skillicons.dev/icons?i=aws,azure,gcp,kubernetes,docker,cloudflare,vercel,githubactions,git,linux&theme=dark" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/Anthropic-D97757?style=for-the-badge&logo=anthropic&logoColor=white" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/MCP-111827?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" />
  <img src="https://img.shields.io/badge/RAG-7C3AED?style=for-the-badge" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
</p>

## 📊 GitHub activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Pankaj-bit361&theme=tokyonight&hide_border=true&background=0D1117&ring=A78BFA&fire=A78BFA&currStreakLabel=A78BFA" height="170" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Pankaj-bit361&theme=tokyo-night&hide_border=true&bg_color=0D1117&color=A78BFA&line=7C3AED&point=FFFFFF&area=true" width="100%" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Pankaj-bit361/Pankaj-bit361/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Pankaj-bit361/Pankaj-bit361/output/github-snake.svg" />
    <img alt="contribution snake" src="https://raw.githubusercontent.com/Pankaj-bit361/Pankaj-bit361/output/github-snake-dark.svg" />
  </picture>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:24243e,50:302b63,100:0f0c29&height=120&section=footer" width="100%" />
</p>
