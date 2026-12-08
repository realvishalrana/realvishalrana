<h1 align="center">Hi, I'm Vishal Rana 👋</h1>
<h3 align="center">Full Stack Developer, backend-first · Node.js · NestJS · TypeScript · PostgreSQL · Redis · AWS SQS</h3>

<p align="center"><i>Backend-leaning full stack dev. Mostly thinking about row locks, idempotency keys and making sure nothing gets paid out twice.</i></p>

<p><img align="right" src="https://github.com/Adam-pw/Adam-pw/blob/main/animation_500_kxa883sd.gif" alt="coding animation" width="320" /></p>

#### 😇 About me

- 👨‍💻 4 years building web apps. These days I mostly work on the backend: rewards, in-app currency and notification services in **Node.js, Express and PostgreSQL**
- 🔒 I like code that stays correct under concurrent traffic: row locks, `FOR UPDATE SKIP LOCKED`, advisory locks, idempotency keys and `ON CONFLICT` upserts
- 🧩 I also build with **TypeScript** and **NestJS** on the backend, and **React** and **Next.js** on the frontend
- 📨 Queue-based fan-out with **AWS SQS**, plus distributed locks and caching with **Redis**
- 🌱 Currently learning: how to test concurrent code properly
- 📫 How to reach me: **isvishalrana@gmail.com**

#### 🛠️ Things I've built recently

- 🎁 **A giveaway platform, built from scratch.** Its winner draw is weighted and reproducible from a seed (Efraimidis–Spirakis sampling with HMAC-seeded randoms). It streams entrants in 5,000-row keyset pages and runs in one row-locked transaction, so admin, timer and cron triggers can fire at the same time safely.
- 🎰 **Spin-to-win reward issuance.** Advisory locks, guarded quota decrements and `SKIP LOCKED` voucher reservation mean a code is never issued twice, even when users spin in parallel.
- 🛡️ **Risk controls for a redeemable in-app currency.** One high-risk policy is enforced across 11 debit and withdrawal paths. There's also an external fraud-check integration, referral burst limits and daily credit caps.
- 📣 **A notification pipeline.** It has a Draft → Scheduled → Sent lifecycle shared by 5 product areas. A shared SQS batching utility, used by 8 features, packs up to 1,000 jobs into each message and stays under the 256 KiB limit.
- ⚡ **Query batching.** I replaced one-query-per-KPI with grouped family queries that cover 16 metrics in 6 families.

#### 🎯 Goals for 2027

- Write automated tests for race conditions and concurrent flows
- Go deeper on PostgreSQL internals and distributed-systems design
- Open-source a small Node.js utility
- Collaborate with like-minded developers

<h3 align="left">Connect with me:</h3>
<p align="left">
<a href="https://linkedin.com/in/isvishalrana" target="blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/linked-in-alt.svg" alt="isvishalrana" height="30" width="40" /></a>
<a href="https://stackoverflow.com/users/13879080" target="blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/stack-overflow.svg" alt="13879080" height="30" width="40" /></a>
<a href="https://auth.geeksforgeeks.org/user/vrana14693" target="blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/geeks-for-geeks.svg" alt="vrana14693" height="30" width="40" /></a>
<a href="https://codepen.io/isvishalrana" target="blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/codepen.svg" alt="isvishalrana" height="30" width="40" /></a>
<a href="https://twitter.com/isvishalrana" target="blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/twitter.svg" alt="isvishalrana" height="30" width="40" /></a>
</p>

<br>

[![An image of @realvishalrana's Holopin badges, which is a link to view their full Holopin profile](https://holopin.me/realvishalrana)](https://holopin.io/@realvishalrana)

<h3 align="left">Languages and Tools:</h3>

**Backend**
<p align="left">
<a href="https://nodejs.org" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nodejs/nodejs-original-wordmark.svg" alt="Node.js" width="40" height="40"/></a>
<a href="https://expressjs.com" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/express/express-original-wordmark.svg" alt="Express" width="40" height="40"/></a>
<a href="https://nestjs.com" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nestjs/nestjs-original.svg" alt="NestJS" width="40" height="40"/></a>
<a href="https://www.typescriptlang.org" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" alt="TypeScript" width="40" height="40"/></a>
<a href="https://www.postgresql.org" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original-wordmark.svg" alt="PostgreSQL" width="40" height="40"/></a>
<a href="https://redis.io" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/redis/redis-original-wordmark.svg" alt="Redis" width="40" height="40"/></a>
<a href="https://aws.amazon.com/sqs/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/amazonwebservices/amazonwebservices-original.svg" alt="AWS SQS" width="40" height="40"/></a>
<a href="https://www.docker.com" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original-wordmark.svg" alt="Docker" width="40" height="40"/></a>
<a href="https://git-scm.com/" target="_blank" rel="noreferrer"><img src="https://www.vectorlogo.zone/logos/git-scm/git-scm-icon.svg" alt="Git" width="40" height="40"/></a>
</p>

**Frontend**
<p align="left">
<a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" alt="JavaScript" width="40" height="40"/></a>
<a href="https://react.dev" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original-wordmark.svg" alt="React" width="40" height="40"/></a>
<a href="https://nextjs.org" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nextjs/nextjs-original.svg" alt="Next.js" width="40" height="40"/></a>
<a href="https://www.w3.org/html/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/html5/html5-original-wordmark.svg" alt="HTML5" width="40" height="40"/></a>
<a href="https://www.w3schools.com/css/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/css3/css3-original-wordmark.svg" alt="CSS3" width="40" height="40"/></a>
<a href="https://sass-lang.com" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/sass/sass-original.svg" alt="Sass" width="40" height="40"/></a>
<a href="https://getbootstrap.com" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/bootstrap/bootstrap-plain-wordmark.svg" alt="Bootstrap" width="40" height="40"/></a>
</p>
