<!-- ══════════════════ HEADER ══════════════════ -->
<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:6366F1,50:8B5CF6,100:EC4899&height=200&section=header&text=Vineet%20Bhatti&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=Full%20Stack%20Developer%20%C2%B7%20AI%20Products%20%C2%B7%20SaaS&descAlignY=55&descSize=18" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&height=40&duration=3000&pause=800&color=FFFFFF&center=true&vCenter=true&width=650&lines=6%2B+years+building+production+web+apps;Shipping+AI+products+solo+%F0%9F%A4%96;Real-time+systems+%C2%B7+payments+%C2%B7+scale;Turning+ideas+into+real+products+%E2%9C%A8" />
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&height=40&duration=3000&pause=800&color=1F2328&center=true&vCenter=true&width=650&lines=6%2B+years+building+production+web+apps;Shipping+AI+products+solo+%F0%9F%A4%96;Real-time+systems+%C2%B7+payments+%C2%B7+scale;Turning+ideas+into+real+products+%E2%9C%A8" alt="Typing SVG" />
</picture>

<a href="https://linkedin.com/in/vineet-bhatti-935703216"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="https://x.com/vineetCodes"><img src="https://img.shields.io/badge/X-@vineetCodes-000000?style=for-the-badge&logo=x&logoColor=white" /></a>
<a href="https://www.npmjs.com/~vindev02"><img src="https://img.shields.io/badge/npm-vindev02-CB3837?style=for-the-badge&logo=npm&logoColor=white" /></a>
<br/>
<img src="https://komarev.com/ghpvc/?username=vineetdev02&style=flat-square&color=8B5CF6&label=PROFILE+VIEWS" />
<img src="https://img.shields.io/github/followers/vineetdev02?style=flat-square&color=6366F1&labelColor=1a1b27&label=FOLLOWERS" />
<img src="https://img.shields.io/badge/EXPERIENCE-6%2B%20YEARS-EC4899?style=flat-square&labelColor=1a1b27" />
<img src="https://img.shields.io/badge/BASED%20IN-RAJKOT%2C%20INDIA-10B981?style=flat-square&labelColor=1a1b27" />

</div>

<br/>

<!-- ══════════════════ ABOUT ══════════════════ -->

## <img src="https://media.giphy.com/media/mGcNjsfWAjY5AEZNw6/giphy.gif" width="28"> &nbsp;About Me

```ts
const vineet = {
  location:   "Rajkot, Gujarat, India 🇮🇳",
  role:       "Full Stack Developer · 6+ years",

  focus: [
    "building & shipping my own products",   // idea → live, solo
    "AI-powered platforms",                  // streaming, multi-provider
    "real-time systems at scale",            // sockets, queues, SSE
    "payment infrastructure",                // Stripe subscriptions
    "performance & clean architecture",
  ],

  building:   ["Dopamind", "VibeGF"],
  shipped:    ["QPER Health", "AWGRO", "Arehna", "Car Rental", "…& more"],
  openSource: ["critpath", "lockreview", "photobox"],
  currently:  "Experimenting with AI, turning ideas into real products",
};
```

<br/>

<!-- ══════════════════ PROJECTS ══════════════════ -->

## 🚀 &nbsp;Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🤖 VibeGF

**AI character chat platform, built solo and shipped.** 100+ characters, real-time SSE token streaming, multi-provider AI, atomic coin economy, 5 background workers.

<img src="https://skillicons.dev/icons?i=nextjs,nodejs,prisma,redis" height="32" />

<img src="https://img.shields.io/badge/AI%20Character%20Chat-EC4899?style=for-the-badge&logo=openai&logoColor=white" />

</td>
<td width="50%" valign="top">

### 🧠 Dopamind

A privacy-focused app to **quit porn, build healthier digital habits, and regain focus** — streak tracking, AI support, habit tools.

<img src="https://skillicons.dev/icons?i=react,nodejs,prisma,docker" height="32" />

<img src="https://img.shields.io/badge/Privacy%20First-10B981?style=for-the-badge&logo=shieldsdotio&logoColor=white" />

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🩺 QPER Health

Large-scale healthcare platform — **GraphQL APIs for web, REST for iOS**, Stripe subscription lifecycle, BullMQ + Redis notification queues.

<img src="https://skillicons.dev/icons?i=nextjs,graphql,mysql,redis" height="32" />

<a href="https://qper.health"><img src="https://img.shields.io/badge/qper.health-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>

</td>
<td width="50%" valign="top">

### 🏠 Awgro

**Real estate ERP + CRM.** Public property portal (web + mobile via Capacitor) plus a robust role-based admin — full **Leads CRM**, property & project data management, **revenue tracking** and analytics. Federated **GraphQL + REST** microservices, bulk Excel import/export, per-field audit logs, TOTP 2FA.

<img src="https://skillicons.dev/icons?i=nextjs,ts,graphql,mysql" height="32" />

<img src="https://img.shields.io/badge/In%20Progress-F59E0B?style=for-the-badge&logo=buildkite&logoColor=white" />

</td>
</tr>
</table>

<br/>

<!-- ══════════════════ OPEN SOURCE ══════════════════ -->

## 📦 &nbsp;Open Source — published on npm

<table>
<tr>
<td width="50%" valign="top">

### 🖼️ photobox &nbsp;<sub>`React`</sub>

**An image viewer for React that is all props.** Groups, zoom, pan, pinch, rotate, fullscreen, share, thumbnails, custom header actions and a feedback bar — every one of them a prop that *removes* the feature instead of hiding it.

Zero runtime dependencies. ESM + CJS + types, `"use client"` baked in, so it drops into the **Next.js App Router** unwrapped.

```tsx
<ImageViewer images={images} {...viewer.props} />
```

<img src="https://skillicons.dev/icons?i=react,ts,nextjs" height="32" />
&nbsp;
<a href="https://www.npmjs.com/package/photobox"><img src="https://img.shields.io/npm/v/photobox?style=for-the-badge&label=photobox&color=CB3837&logo=npm&logoColor=white" /></a>

</td>
<td width="50%" valign="top">

### ⏱️ critpath &nbsp;<sub>`CLI`</sub>

**Everyone knows CI takes 22 minutes; nobody knows *which* 22 minutes.** The Actions tab lists jobs and durations — the one view that cannot answer it, because a job running in parallel costs you nothing.

Reads the GitHub Actions API and prints the chain of jobs that actually decided wall time, the queue time, and the billable minutes. Ships as a GitHub Action with a `--budget` gate.

```yaml
uses: vineetdev02/critpath@v0.1.4
```

<img src="https://skillicons.dev/icons?i=ts,nodejs,githubactions" height="32" />
&nbsp;
<a href="https://www.npmjs.com/package/critpath"><img src="https://img.shields.io/npm/v/critpath?style=for-the-badge&label=critpath&color=CB3837&logo=npm&logoColor=white" /></a>

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 🔒 lockreview &nbsp;<sub>`CLI`</sub>

**Nobody reviews a 4,000-line lockfile diff** — GitHub shows a wall of JSON, the reviewer types LGTM, and a package nobody has heard of arrives with a `postinstall` script.

`npx lockreview` reads it instead and surfaces the handful of lines worth a second look: a package that **gained an install script**, an account that **gained publish rights**, a **licence change**, advisories introduced — and advisories *fixed*, which nothing else bothers to tell you. Reads **npm, pnpm, yarn, bun and deno** lockfiles.

<img src="https://skillicons.dev/icons?i=ts,nodejs,githubactions" height="32" />
&nbsp;
<a href="https://www.npmjs.com/package/lockreview"><img src="https://img.shields.io/npm/v/lockreview?style=for-the-badge&label=lockreview&color=CB3837&logo=npm&logoColor=white" /></a>
<a href="https://www.npmjs.com/~vindev02"><img src="https://img.shields.io/badge/more%20on%20npm-vindev02-8B5CF6?style=for-the-badge&logo=npm&logoColor=white" /></a>

</td>
</tr>
</table>

<br/>

<!-- ══════════════════ ALSO BUILT ══════════════════ -->

## 🧰 &nbsp;Also Built — Client & Admin Panels

<table>
<tr>
<td width="50%" valign="top" align="center">

### 🏗️ Arehna

**Construction site management.** Admin panel for sites, workforce & daily progress tracking.

<img src="https://skillicons.dev/icons?i=react,nodejs" height="28" />

</td>
<td width="50%" valign="top" align="center">

### 🚗 Car Rental & Travels

**Booking + fleet admin.** Vehicles, reservations & customer management in one dashboard.

<img src="https://skillicons.dev/icons?i=react,nodejs" height="28" />

</td>
</tr>
</table>

<div align="center">

<sub><i>…and many more freelance & client projects — this is just a slice. ✨</i></sub>

</div>

<br/>

<!-- ══════════════════ TECH STACK ══════════════════ -->

## 🛠️ &nbsp;Tech Stack

<div align="center">

<table>
<tr>
<td align="right"><b>&nbsp;Frontend&nbsp;</b></td>
<td><img height="38" src="https://skillicons.dev/icons?i=ts,js,html,css,react,nextjs,vite,redux,tailwind,mui,bootstrap&perline=11" /></td>
</tr>
<tr>
<td align="right"><b>&nbsp;Mobile&nbsp;</b></td>
<td>
<img height="26" src="https://img.shields.io/badge/React%20Native-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
<img height="26" src="https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white" />
<img height="26" src="https://img.shields.io/badge/Capacitor-119EFF?style=for-the-badge&logo=capacitor&logoColor=white" />
</td>
</tr>
<tr>
<td align="right"><b>&nbsp;Backend&nbsp;</b></td>
<td>
<img height="38" src="https://skillicons.dev/icons?i=nodejs,express,graphql,apollo,php,laravel,python&perline=7" />
&nbsp;
<img height="26" src="https://img.shields.io/badge/Yii2-40B3E0?style=for-the-badge&logo=yii&logoColor=white" />
</td>
</tr>
<tr>
<td align="right"><b>&nbsp;Databases&nbsp;</b></td>
<td><img height="38" src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis,prisma,sequelize&perline=6" /></td>
</tr>
<tr>
<td align="right"><b>&nbsp;DevOps&nbsp;</b></td>
<td><img height="38" src="https://skillicons.dev/icons?i=docker,githubactions,git,github,vercel,postman,jest,linux&perline=8" /></td>
</tr>
<tr>
<td align="right"><b>&nbsp;Integrations&nbsp;</b></td>
<td>
<img height="26" src="https://img.shields.io/badge/Stripe-635BFF?style=for-the-badge&logo=stripe&logoColor=white" />
<img height="26" src="https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socketdotio&logoColor=white" />
<img height="26" src="https://img.shields.io/badge/BullMQ-DA3B01?style=for-the-badge&logo=redis&logoColor=white" />
<img height="26" src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" />
<img height="26" src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" />
<img height="26" src="https://img.shields.io/badge/OpenRouter-8B5CF6?style=for-the-badge&logo=openai&logoColor=white" />
<img height="26" src="https://img.shields.io/badge/MailerSend-2E7CF6?style=for-the-badge&logo=maildotru&logoColor=white" />
<img height="26" src="https://img.shields.io/badge/PM2-2B037A?style=for-the-badge&logo=pm2&logoColor=white" />
</td>
</tr>
</table>

</div>

<br/>

<!-- ══════════════════ STATS ══════════════════ -->

## 📊 &nbsp;GitHub Stats

<div align="center">

<img width="90%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=vineetdev02&theme=github_dark" />

<br/>

<img width="44%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=vineetdev02&theme=github_dark" />
<img width="44%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=vineetdev02&theme=github_dark" />

<br/>

<img width="90%" src="https://github-readme-activity-graph.vercel.app/graph?username=vineetdev02&bg_color=0D1117&color=8B5CF6&line=EC4899&point=FFFFFF&area=true&hide_border=true" />

</div>

<br/>

<!-- ══════════════════ CONNECT ══════════════════ -->

## 🌐 &nbsp;Let's Connect

<div align="center">

| | |
|---|---|
| 💼 &nbsp;**LinkedIn** | [vineet-bhatti](https://linkedin.com/in/vineet-bhatti-935703216) |
| 𝕏 &nbsp;**X / Twitter** | [@vineetCodes](https://x.com/vineetCodes) |
| 📦 &nbsp;**npm** | [vindev02](https://www.npmjs.com/~vindev02) |

<br/>

> *"Building products, experimenting with AI, and turning ideas into real-world applications."*

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:EC4899,50:8B5CF6,100:6366F1&height=120&section=footer" />

</div>
