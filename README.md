# 🗞️ THE CYBER-AI GAZETTE
### *Daily Chronicles of Artificial Intelligence, Hacks & Cybersecurity*

> **📅 Today's Edition: Issue #96** — *Wednesday, December 23, 2026*
>
> 🌐 **Language:** **English (Default)** &nbsp;|&nbsp; [🇪🇸 Leer en Español (README.es.md)](README.es.md)

![Edition](https://img.shields.io/badge/Edition-Issue_%2396-black?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-EN_%7C_ES-blue?style=for-the-badge)
![Stories](https://img.shields.io/badge/Stories-5_Daily-2088FF?style=for-the-badge)
![Pipeline](https://img.shields.io/badge/Pipeline-GitHub_Actions-success?style=for-the-badge&logo=githubactions&logoColor=white)
![AdFree](https://img.shields.io/badge/Ads-0%25_Clean-success?style=for-the-badge)

Welcome to **The CyberAI Gazette**, an automated daily newspaper. Every day, a **GitHub Actions** pipeline monitors 10 leading cybersecurity and artificial intelligence publications, strips ads and trackers, and compiles an executive digest in both **English** (default) and **Spanish**.

---

## 📢 LEAD STORY OF THE DAY

### 📌 [AI-Assisted Campaign Targets Aerospace and Defense Firms in US, Europe](https://www.securityweek.com/ai-assisted-campaign-targets-aerospace-and-defense-firms-in-us-europe/)
> **Category:** 🛡️ Cybersecurity & Breaches &nbsp;|&nbsp; **Source:** SecurityWeek

- 📌 **What happened?**: More than 130 organizations in the aerospace and defense sectors in the US and Europe were targeted in an AI-assisted campaign, Hunt.io reports.

- 🔍 **Key details**: Between October and November, the cybersecurity firm identified four servers containing roughly 30,000 files that exposed the entire operation. It involved agents executing most of the workflows, and a human seeding the target lists and setting the scope.

- 💡 **Context & Impact**: The attackers used four nodes with distinct operational roles, including a Hermes pipeline, the Artex framework (the largest of the four), a server for probing AI assistants, and a node for intelligence aggregation.

<details>
<summary><b>🇪🇸 Ver resumen en español (Click to expand)</b></summary>
<br>
> **Título en español:** *Una campaña asistida por IA se dirige a empresas aeroespaciales y de defensa de EE. UU. y Europa*

- 📌 **¿Qué sucedió?**: Más de 130 organizaciones de los sectores aeroespacial y de defensa de Estados Unidos y Europa fueron objeto de una campaña asistida por IA, según informa Hunt.io.

- 🔍 **Detalles clave**: Entre octubre y noviembre, la empresa de ciberseguridad identificó cuatro servidores que contenían aproximadamente 30 000 archivos que ponían al descubierto toda la operación. Implicaba que los agentes ejecutaran la mayoría de los flujos de trabajo y que una persona creara las listas de objetivos y definiera el alcance.

- 💡 **Impacto y contexto**: Los atacantes utilizaron cuatro nodos con distintas funciones operativas, entre ellos un «pipeline» Hermes, el «framework» Artex (el mayor de los cuatro), un servidor para sondear a los asistentes de IA y un nodo para la agregación de inteligencia.

</details>

👉 **[Read full article on SecurityWeek ↗](https://www.securityweek.com/ai-assisted-campaign-targets-aerospace-and-defense-firms-in-us-europe/)**

---

## 📰 TOP HIGHLIGHTS (4 Stories)

### 🔹 Column 2: [Meta is glasslighting me on smart glasses privacy](https://www.theverge.com/tech/1061155/meta-glasslighting-privacy-bystander-facial-audio-redaction-smart-glasses)
> **Category:** 🤖 Artificial Intelligence & ML &nbsp;|&nbsp; **Source:** The Verge AI

- 📌 **What happened?**: Last month, I got a strange email from Meta. A spokesperson, Thomas Richards, reached out to tell me the company for years had included a unique privacy feature on its smart glasses — one that should’ve eased fears from privacy advocates and concerned consumers. He said the feature automatically hides faces and...

- 🔍 **Key details**: Given the ‘pervert glasses’ backlash, the obvious answer is embracing transparency. Meta seems to be choosing confusion.

- 💡 **Context & Impact**: This was strange because I’ve been closely covering Meta’s AI glasses for years, and I’d never once heard Meta mention this.

<details>
<summary><b>🇪🇸 Ver resumen en español (Click to expand)</b></summary>
<br>
> **Título en español:** *Meta me está haciendo «glasslighting» con la privacidad de las gafas inteligentes*

- 📌 **¿Qué sucedió?**: El mes pasado, recibí un extraño correo electrónico de Meta. Un portavoz, Thomas Richards, se puso en contacto conmigo para decirme que la empresa llevaba años incluyendo una función de privacidad única en sus gafas inteligentes, una función que debería haber disipado los temores de los defensores de la privacidad y de los consumidores preocupados. Dijo que la función oculta automáticamente los rostros y

- 🔍 **Detalles clave**: Dada la reacción negativa a las «gafas de pervertido», la respuesta obvia es apostar por la transparencia. Meta parece estar optando por la confusión.

- 💡 **Impacto y contexto**: Me pareció extraño, porque llevo años siguiendo de cerca las gafas con IA de Meta y nunca había oído a Meta mencionar esto.

</details>

🔗 **[Read full article on The Verge AI ↗](https://www.theverge.com/tech/1061155/meta-glasslighting-privacy-bystander-facial-audio-redaction-smart-glasses)**

---

### 🔹 Column 3: [DNSSEC Flaw Let Attackers Trick Major DNS Resolvers Into Authenticating Forged Answers](https://thehackernews.com/2026/12/dnssec-flaw-let-attackers-trick-major.html)
> **Category:** 🛡️ Cybersecurity & Breaches &nbsp;|&nbsp; **Source:** The Hacker News

- 📌 **What happened?**: A flaw in DNSSEC validation allowed three widely used DNS resolvers, BIND, Knot Resolver, and PowerDNS Recursor, to return forged addresses for nonexistent names and mark the answers as authenticated.

- 🔍 **Key details**: An attacker needed only a DNSSEC-signed domain of their own to make a vulnerable resolver serve forged answers for nonexistent names in the parent zone above it, without intercepted traffic or stolen keys. All four affected projects, Unbound among them, shipped fixes on July 22.

- 💡 **Context & Impact**: The three resolvers set the Authenticated Data (AD) flag on the forged answers in tests by Palo Alto Networks' Unit 42 and researchers at Purdue University, the University of Texas at Dallas and the University of California, Irvine.

<details>
<summary><b>🇪🇸 Ver resumen en español (Click to expand)</b></summary>
<br>
> **Título en español:** *Una vulnerabilidad de DNSSEC permite a los atacantes engañar a los principales resolutores DNS para que autentiquen respuestas falsificadas*

- 📌 **¿Qué sucedió?**: Un fallo en la validación de DNSSEC permitió que tres resolutores DNS muy utilizados, BIND, Knot Resolver y PowerDNS Recursor, devolvieran direcciones falsificadas para nombres inexistentes y marcaran las respuestas como autenticadas.

- 🔍 **Detalles clave**: Un atacante solo necesitaba un dominio propio firmado con DNSSEC para hacer que un resolutor vulnerable proporcionara respuestas falsificadas para nombres inexistentes en la zona principal superior, sin necesidad de interceptar el tráfico ni de robar claves. Los cuatro proyectos afectados, entre ellos Unbound, publicaron parches el 22 de julio.

- 💡 **Impacto y contexto**: Los tres resolutores activaron el indicador de datos autenticados (AD) en las respuestas falsificadas en las pruebas realizadas por Unit 42 de Palo Alto Networks y por investigadores de la Universidad de Purdue, la Universidad de Texas en Dallas y la Universidad de California en Irvine.

</details>

🔗 **[Read full article on The Hacker News ↗](https://thehackernews.com/2026/12/dnssec-flaw-let-attackers-trick-major.html)**

---

### 🔹 Column 4: [No human in the loop](https://www.theverge.com/features/1055139/no-human-in-the-loop)
> **Category:** 🤖 Artificial Intelligence & ML &nbsp;|&nbsp; **Source:** The Verge AI

- 📌 **What happened?**: Timeback is “the single best product I’ve ever built, in four decades, by far.” — Joe Liemandt, August 2025 interview with Colossus

- 🔍 **Key details**: Alpha School promises to supercharge kids’ education. It’s sending some into a ‘doom loop.’

- 💡 **Context & Impact**: Imagine you are a newly enrolled elementary grade student at Alpha School, a school so allegedly advanced its owner claims it renders the current K-12 model obsolete. Your family is likely wealthy by any conventional definition, as tuition typically runs between $40,000 and $75,000 annually. You arrive at your local...

<details>
<summary><b>🇪🇸 Ver resumen en español (Click to expand)</b></summary>
<br>
> **Título en español:** *No Human in the Loop*

- 📌 **¿Qué sucedió?**: Timeback es «de lejos el mejor producto que he creado en cuatro décadas». — Joe Liemandt, entrevista con Colossus en agosto de 2025

- 🔍 **Detalles clave**: Alpha School promete potenciar al máximo la educación de los niños. Está llevando a algunos a un «círculo vicioso».

- 💡 **Impacto y contexto**: Imagina que eres un alumno de primaria recién matriculado en el Colegio Alpha, un colegio supuestamente tan avanzado que, según afirma su propietario, deja obsoleto el actual modelo de educación primaria y secundaria. Es probable que tu familia sea adinerada según cualquier definición convencional, ya que la matrícula suele oscilar entre 40 000 y 75 000 $ al año. Llegas a tu centro local

</details>

🔗 **[Read full article on The Verge AI ↗](https://www.theverge.com/features/1055139/no-human-in-the-loop)**

---

### 🔹 Column 5: [548 Linux Kernel CVEs Land in One Day, Led by 14-Year-Old Local Kernel Memory Read Vulnerability](https://thehackernews.com/2026/12/548-linux-kernel-cves-land-in-one-day.html)
> **Category:** 🛡️ Cybersecurity & Breaches &nbsp;|&nbsp; **Source:** The Hacker News

- 📌 **What happened?**: The Linux kernel project announced 548 CVEs in a single day yesterday, 71% more than in the previous two weeks combined.

- 🔍 **Key details**: Among them is a 14-year-old flaw in the TUN network driver that allows an unprivileged local user to read kernel memory on systems that allow that user to create the namespaces and virtual network devices the attack requires.

- 💡 **Context & Impact**: The fix is already in the stable kernels released late last week, but Debian's security kernels do not yet include it.

<details>
<summary><b>🇪🇸 Ver resumen en español (Click to expand)</b></summary>
<br>
> **Título en español:** *548 CVE del kernel de Linux aparecen en un solo día, encabezados por una vulnerabilidad de lectura de la memoria del kernel local de 14 años de antigüedad*

- 📌 **¿Qué sucedió?**: El proyecto del núcleo de Linux anunció ayer 548 CVE en un solo día, un 71 % más que en las dos semanas anteriores juntas.

- 🔍 **Detalles clave**: Entre ellos se encuentra un fallo de 14 años de antigüedad en el controlador de red TUN que permite a un usuario local sin privilegios leer la memoria del núcleo en sistemas que permiten a dicho usuario crear los espacios de nombres y los dispositivos de red virtuales que requiere el ataque.

- 💡 **Impacto y contexto**: El parche ya está incluido en los kernels estables publicados a finales de la semana pasada, pero los kernels de seguridad de Debian aún no lo incorporan.

</details>

🔗 **[Read full article on The Hacker News ↗](https://thehackernews.com/2026/12/548-linux-kernel-cves-land-in-one-day.html)**

---

## 🏛️ ARCHIVE / PREVIOUS ISSUES

All previous editions are permanently preserved. Browse them here:

| Issue | Date | Lead Headline | Topic |
| :---: | :---: | :--- | :---: |
| [#96](editions/2026/12/2026-12-23.md) | 2026-12-23 | [AI-Assisted Campaign Targets Aerospace and Defense Firms in US...](https://www.securityweek.com/ai-assisted-campaign-targets-aerospace-and-defense-firms-in-us-europe/) | 🛡️ Cybersecurity |
| [#95](editions/2026/12/2026-12-22.md) | 2026-12-22 | [OpenAI’s New GPT-6.2 Cyber Finds and Patches Flaws Without Sou...](https://www.securityweek.com/openais-new-gpt-6-2-cyber-finds-and-patches-flaws-without-source-code/) | 🛡️ Cybersecurity |
| [#94](editions/2026/12/2026-12-21.md) | 2026-12-21 | [How SelectQuote Turned Compliance Into Better Access Control](https://www.darkreading.com/identity-access-management-security/how-selectquote-turned-compliance-better-access-control) | 🛡️ Cybersecurity |
| [#93](editions/2026/12/2026-12-20.md) | 2026-12-20 | [Mitel Details Eight Exploited MiCollab Flaws as CISA Sounds Alarm](https://www.securityweek.com/mitel-details-eight-exploited-micollab-flaws-as-cisa-sounds-alarm/) | 🛡️ Cybersecurity |
| [#92](editions/2026/12/2026-12-19.md) | 2026-12-19 | [Russian Jailed in US for Role in ICS Hacking Spree](https://www.securityweek.com/russian-jailed-in-us-for-role-in-ics-hacking-spree/) | 🛡️ Cybersecurity |
| [#91](editions/2026/12/2026-12-18.md) | 2026-12-18 | [Microsoft Security Scan Triggered Major Azure Outage](https://www.securityweek.com/microsoft-security-scan-triggered-major-azure-outage/) | 🛡️ Cybersecurity |
| [#90](editions/2026/12/2026-12-17.md) | 2026-12-17 | [Hackers Abuse jsDelivr and Lowe's CDNs to Deploy WebRTC Paymen...](https://thehackernews.com/2026/12/hackers-abuse-jsdelivr-and-lowes-cdns.html) | 🛡️ Cybersecurity |
| [#89](editions/2026/12/2026-12-16.md) | 2026-12-16 | [Germany Sends Security Alerts to Keenadu-Infected Android Devi...](https://thehackernews.com/2026/12/germany-sends-security-alerts-to.html) | 🛡️ Cybersecurity |
| [#88](editions/2026/12/2026-12-15.md) | 2026-12-15 | [House Rules tees up full vote on NDAA, FISA renewal](https://cyberscoop.com/house-rules-committee-advances-ndaa-fisa-section-702-reauthorization/) | 🛡️ Cybersecurity |
| [#87](editions/2026/12/2026-12-13.md) | 2026-12-13 | [China-Linked Hackers Use Nepal-Tibet Flood Lures in Sliver Phi...](https://thehackernews.com/2026/12/china-linked-hackers-use-nepal-tibet.html) | 🛡️ Cybersecurity |
| [#86](editions/2026/12/2026-12-12.md) | 2026-12-12 | [Ledger Urges Affected Users to Move Funds as Signing Flaw Risk...](https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html) | 🛡️ Cybersecurity |
| [#85](editions/2026/12/2026-12-11.md) | 2026-12-11 | [Trump memo directs agencies to improve security with AI ‘where...](https://fedscoop.com/trump-memo-agency-ai-security-threats-si/) | 🛡️ Cybersecurity |
| [#84](editions/2026/12/2026-12-10.md) | 2026-12-10 | [Cyber experts, Democrats accuse feds of being asleep at the wh...](https://cyberscoop.com/house-homeland-security-hearing-ai-enabled-hacking-cisa-critical-infrastructure/) | 🛡️ Cybersecurity |
| [#83](editions/2026/12/2026-12-09.md) | 2026-12-09 | [NemesIIS is living up to its name: Hackers are scanning server...](https://cyberscoop.com/nemesiis-cve-2026-142748-microsoft-aspnet-vulnerability-exploited/) | 🛡️ Cybersecurity |
| [#82](editions/2026/12/2026-12-08.md) | 2026-12-08 | [Ready, Set, Remediate! Lessons From the Outlook Outage &amp; B...](https://www.darkreading.com/cybersecurity-operations/lessons-outlook-outage-remediate-fast) | 🛡️ Cybersecurity |

*... and 81 more archived editions in `/editions` directory.*

---

## ⚙️ How does this automated digest work?

1. **Daily Trigger:** Every morning at 11:00 UTC, a GitHub Actions workflow (`.github/workflows/daily_edition.yml`) starts automatically.
2. **Multi-Source Ingestion:** Scrapes and filters 10 leading global sources (*Dark Reading, The Hacker News, Krebs on Security, CyberScoop, SecurityWeek, Wired AI, TechCrunch AI, The Verge AI, MIT Tech Review, Hugging Face*).
3. **Clean Extraction:** Pulls full body content, removing ads, trackers, cookie prompts, and sidebars.
4. **Bilingual Synthesis:** Synthesizes structured bullets in **English** and **Spanish** (*What happened, Key details, Impact*).
5. **Autonomous Commit & Push:** Archives the daily issue in `editions/` and updates this front page (`README.md`).

⭐ *If you find this daily gazette helpful, don't forget to star the repository!*