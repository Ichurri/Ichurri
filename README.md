<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0F172A,60:0F766E,100:0EA5E9&height=170&section=header&text=Santiago%20Iturri&fontSize=46&fontColor=ffffff&fontAlignY=42&desc=Full-Stack%20Software%20Engineer&descSize=18&descAlignY=68&animation=fadeIn" alt="Santiago Iturri, Full-Stack Software Engineer" />
</p>

<p align="center">
  <a href="https://santiagoiturri.dev">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=2800&pause=900&color=0EA5E9&center=true&vCenter=true&width=620&lines=I+build+production+web+apps+end+to+end;TypeScript+%C2%B7+Next.js+%C2%B7+NestJS+%C2%B7+PostgreSQL;4+client+systems+shipped+to+production;Thesis%3A+risk-sensitive+RL+for+Bitcoin+trading;Open+to+remote+roles+worldwide+%F0%9F%8C%8E" alt="Typing intro" />
  </a>
</p>

<p align="center">
  <a href="https://santiagoiturri.dev"><img src="https://img.shields.io/badge/Portfolio-santiagoiturri.dev-0EA5E9?style=flat&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/santiago-iturri-36a7a0367"><img src="https://img.shields.io/badge/LinkedIn-Santiago%20Iturri-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <img src="https://img.shields.io/badge/Based%20in-Cochabamba%2C%20Bolivia%20(UTC−4)-0F766E?style=flat&logo=googlemaps&logoColor=white" alt="Location" />
  <img src="https://img.shields.io/badge/Status-Open%20to%20remote%20work-22C55E?style=flat" alt="Open to remote work" />
</p>

---

## 👋 About me

```ts
const santiago = {
  role: "Full-Stack Software Engineer",
  location: "Cochabamba, Bolivia · UTC−4",
  lookingFor: "Remote roles, worldwide",
  stack: {
    frontend: ["React", "Next.js", "Tailwind CSS"],
    backend: ["Node.js", "NestJS", "Express", "Spring Boot"],
    data: ["PostgreSQL", "Prisma", "TypeORM", "Supabase"],
  },
  shipped: ["e-commerce", "ticketing", "reservations", "bar operations"],
  education: "B.S. Systems Engineering, Universidad Católica Boliviana (2026)",
  thesis: "Risk-sensitive reinforcement learning for Bitcoin trading",
  languages: ["Spanish (native)", "English (advanced)"],
};
```

I own projects from scoping and data modeling through testing and deployment. Most recently I was a software engineering intern at [Awtu](https://awtu.io), building features for a no-code online-store builder in a three-person Scrum team.

---

## 🚀 Featured work

<p align="center">
  <a href="https://github.com/Ichurri/btc-risk-rl"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Ichurri&repo=btc-risk-rl&theme=transparent&title_color=0EA5E9&icon_color=0F766E&hide_border=true" alt="btc-risk-rl" /></a>
  <a href="https://github.com/Ichurri/uticket"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Ichurri&repo=uticket&theme=transparent&title_color=0EA5E9&icon_color=0F766E&hide_border=true" alt="uticket" /></a>
  <a href="https://github.com/Ichurri/BarFlow"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Ichurri&repo=BarFlow&theme=transparent&title_color=0EA5E9&icon_color=0F766E&hide_border=true" alt="BarFlow" /></a>
  <a href="https://github.com/Ichurri/peluditos-ya"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Ichurri&repo=peluditos-ya&theme=transparent&title_color=0EA5E9&icon_color=0F766E&hide_border=true" alt="peluditos-ya" /></a>
</p>

<p align="center"><sub>Click any project below to see what I built.</sub></p>

<details>
<summary><b>📈 Risk-Sensitive RL for Bitcoin Trading</b> · degree thesis · <code>Python</code> <code>PyTorch</code> <code>Gymnasium</code></summary>
<br />

- Compared standard PPO with CVaR-constrained variants in a BTC/USDT simulator that models fees and slippage.
- Evaluated 108 policies under a protocol fixed in advance, using Holm-corrected statistical tests.
- Code checked by pytest and ruff. [View repo →](https://github.com/Ichurri/btc-risk-rl)

</details>

<details>
<summary><b>🛒 Nextgen Labs</b> · client e-commerce store · <code>Next.js</code> <code>TypeScript</code> <code>Supabase</code></summary>
<br />

- Storefront with WhatsApp checkout, plus an admin panel for products, stock, PDF receipts and promoter-attributed discount codes.
- Orders go through a locked-down Postgres RPC, and the business logic is covered by Vitest tests.
- Client work, private repository.

</details>

<details>
<summary><b>🪩 Euphoria</b> · nightclub table reservations · <code>React</code> <code>Express</code> <code>SQLite</code></summary>
<br />

- Interactive floor map with five roles, invite-only onboarding, QR receipts scanned at the door and sales dashboards.
- Self-hosted on Google Cloud with Caddy HTTPS, systemd and daily backups.
- Client work, private repository.

</details>

<details>
<summary><b>🎟️ Üticket</b> · event ticketing platform · <code>Next.js</code> <code>Prisma</code> <code>PostgreSQL</code> <code>NextAuth</code></summary>
<br />

- Seat maps with serializable checkout transactions that prevent double-booking.
- 15-minute payment holds, QR tickets and an organizer/admin review flow.
- Deployed on Vercel and Neon. [View repo →](https://github.com/Ichurri/uticket)

</details>

<details>
<summary><b>🍸 BarFlow</b> · bar management system · <code>Next.js</code> <code>NestJS</code> <code>TypeORM</code> <code>PostgreSQL</code></summary>
<br />

- QR table ordering with live order tracking for bar staff and waiters.
- JWT role-based access across customers, waiters and bar staff. [View repo →](https://github.com/Ichurri/BarFlow)

</details>

<details>
<summary><b>🐾 PeluditosYa</b> · pet adoption platform · <code>Angular</code> <code>Spring Boot</code> <code>PostgreSQL</code></summary>
<br />

- Connects adopters with shelters through pet profiles, adoption requests and shelter verification.
- QR donation codes for shelters. [View repo →](https://github.com/Ichurri/peluditos-ya)

</details>

---

## 🧰 Tech stack

<table>
<tr>
<td valign="top" width="50%">

**Languages**<br />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
<img src="https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />

**Frontend**<br />
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" />
<img src="https://img.shields.io/badge/React_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white" />
<img src="https://img.shields.io/badge/Zustand-443E38?style=flat-square&logo=react&logoColor=white" />
<img src="https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white" />

**AI / ML**<br />
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
<img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" />
<img src="https://img.shields.io/badge/Gymnasium-0081A5?style=flat-square&logo=openaigym&logoColor=white" />

</td>
<td valign="top" width="50%">

**Backend & data**<br />
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" />
<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" />
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" />
<img src="https://img.shields.io/badge/TypeORM-FE0803?style=flat-square&logo=typeorm&logoColor=white" />
<img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" />

**Testing & DevOps**<br />
<img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white" />
<img src="https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white" />
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" />
<img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" />
<img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" />
<img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white" />

</td>
</tr>
</table>

---

## 📊 GitHub activity

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Ichurri&show_icons=true&include_all_commits=true&count_private=true&theme=transparent&title_color=0EA5E9&icon_color=0F766E&hide_border=true" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ichurri&layout=compact&langs_count=6&theme=transparent&title_color=0EA5E9&hide_border=true" alt="Top languages" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Ichurri&bg_color=00000000&color=0EA5E9&line=0F766E&point=0EA5E9&area=true&area_color=0EA5E9&hide_border=true" alt="Contribution graph" />
</p>

---

## 📬 Let's talk

<p align="center">
  I'm looking for remote full-stack roles. If you're hiring or want to build something together, reach out.
  <br /><br />
  <a href="https://santiagoiturri.dev"><img src="https://img.shields.io/badge/Visit_my_portfolio-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/santiago-iturri-36a7a0367"><img src="https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0F172A,60:0F766E,100:0EA5E9&height=6&section=footer" width="100%" alt="" />
