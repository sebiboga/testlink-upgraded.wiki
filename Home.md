# Bun venit la TestLink Upgraded v2.0.1 📋

- [Test Plan Requirement Link Freshness (Modernized)](Test-Plan-Requirement-Link-Freshness-Modernized) — read-only plan report comparing requirement/design link freshness and latest execution evidence; build/platform/verdict/search filters, evidence modal and guarded CSV (Refs #2188)

**TestLink** este o platformă de management pentru testarea software-ului care ajută echipele de QA să organizeze, să execute și să urmărească testele sistematic.


## Ce poți face cu TestLink?

🎯 **Gestionare Proiecte** | 📝 **Test Cases** | 📦 **Build-uri** | 📅 **Planuri de Test** | ▶️ **Execuție** | 📋 **Cerințe** | 🔗 **Trasabilitate** | 🐛 **Bug Management** | 🔌 **Integrări** | 📊 **Rapoarte** | 🔍 **Căutare** | 🏷️ **Tags** | 📐 **Custom Fields** | 🖥️ **Platforme** | 🔌 **Extensii**

---

## 📚 Documentație Completă (32 Pagini)

### 🚀 Inceput (Orientare):
1. **[Ce este TestLink](Ce-este-TestLink)** - Overview, istoric, cazuri de utilizare
2. **[Primii Pași](Primii-Pași)** - Autentificare (OAuth + User/Pass + LDAP)
3. **[Header și Navigare](Header-si-Navigare)** - Selector proiect/plan, sidebar, context propagation
4. **[Dashboard (Landing Page)](Dashboard)** - Pie chart exec status, bugs, monthly test case growth

### 👥 Users & Access Control:
5. **[Utilizatori și Roluri](Utilizatori-și-Roluri)** - Admin/Manager/Tester/Viewer cu matrice permisiuni
6. **[Gestionarea Utilizatorilor și Rolurilor (Nou)](Gestionarea-Utilizatorilor-si-Rolurilor-Nou)** - Ecrane moderne: User Mgmt, Role Mgmt, Assign Project/Plan Roles + BFF API

### 🏗️ Setup & Configuration:
7. **[Gestionarea Proiectelor](Gestionarea-Proiectelor)** - Creare proiecte, platforme, build-uri
8. **[Gestionarea Build-urilor](Gestionarea-Build-urilor)** - Versioning, release management, RC/GA
9. **[Platforme Management](Platforme-Management)** - Testing environments (Windows, macOS, iOS, Android)
10. **[Câmpuri Personalizate](Campuri-Personalizate)** - Custom metadata fields + exemple reale (e-commerce, banking, cross-browser)

### 📝 Test Content Creation:
11. **[Gestionarea Cazurilor de Test](Gestionarea-Cazurilor-de-Test)** - Scriere, organizare, versioning
 12. **[Keywords și Tags](Keywords-si-Tags)** - Organization cu etichete flexibile
 - **[Test Case Keyword Tagging Drift](Test-Case-Keyword-Tagging-Drift)** - Detectează tag-uri pierdute/adăugate între versiunile de design ale cazurilor de test (Refs #2202)
 12b. **[Compararea Versiunilor Test Cases](Test-Case-Compare-Modernized)** - Diff versiuni (HTML/text) — ecran modernizat

### 📅 Planning & Coordination:
13. **[Gestionarea Cerințelor](Gestionarea-Cerințelor)** - Requirements lifecycle (creare, tracking, prioritate)
13b. **[Crearea cerințelor din export Mantis XML](Requirement-Mantis-Import-Modernized)** - Ecran Dashio + BFF, import cu un issue = o cerință, duplicate/FROZEN și i18n EN/RO (#1960)
14. **[Planuri de Test](Planuri-de-Test)** - Creare planuri, atribuire teste, deadline management
15. **[Adăugare/Înlăturare Test Cases în Planuri](Adaugare-Inlaturare-Test-Cases-in-Planuri)** - Selectare care teste intră în plan

### ▶️ Execution & Issues:
16. **[Execuția Testelor](Execuția-Testelor)** - Rulare teste, înregistrare rezultate, retest
17. **[Gestionarea Bug-urilor și Problemelor](Gestionarea-Bug-urilor-si-Problema)** - Bug lifecycle, linking, severity
17b. **[Bug Severity (Test Strategy)](Bug-Severity)** - Severity levels definiti în strategia de test, Importance × Urgency → Priority

### 🔗 Integrations & Extensions:
18. **[Issue Tracker Management](Issue-Tracker-Management)** - Integrare GitHub, JIRA, Redmine, Bugzilla, Mantis + exemplu complet GitHub
19. **[Code Tracker Management](Code-Tracker-Management)** - Integrare GitHub, GitLab, Gitea trasabilitate cod ↔ test
20. **[Integrări Externe](Integrări-Externe)** - JIRA, GitHub, GitLab, Mantis, Bugzilla auto-sync
21. **[Pluginuri](Pluginuri)** - Extensii custom, hooks, automații, event-driven architecture

### 📊 Analysis & Reporting:
22. **[Cerințe și Trasabilitate](Cerințe-și-Trasabilitate)** - Requirements coverage tracking, traceability matrix
23. **[Rapoarte](Rapoarte)** - 7 tipuri rapoarte (execution, metrics, coverage, platform, tester, trending)
24. **[Căutare și Filtrare Avansată](Cautare-si-Filtrare-Avansata)** - Advanced search, saved searches, bulk operations
24b. **[Risk-Based Testing](Risk-Based-Testing)** - Dashboard read-only de risc (#1277)
24c. **[Risk Register](Risk-Register)** - Registrul de riscuri al proiectului (#1930)
24d. **[Risk Coverage Matrix](Risk-Coverage-Matrix)** - Acoperirea riscurilor, riscul rezidual și verdictul de release (#1951)
24e. **[Exit Criteria Evaluation](Exit-Criteria-Evaluation)** - Evaluarea criteriilor de ieșire pe planul de test: verdict, KPI-uri, niveluri de test și verdict per criteriu (#1953) — perechea de evaluare a ecranului [Exit Criteria Definitions](Exit-Criteria-Definitions) (#1936)
24f. **[Flaky / Unstable Test Cases](Flaky-Unstable-Test-Cases)** - Raport nou: verdictul de flaky pe versiunea de test case (flaky / stable / unproven / not run), KPI-uri, istoricul de execuții per versiune și export CSV (#1954)
24g. **[Test Specification Health](Test-Specification-Health)** - Raport nou: sănătatea specificației de test pe proiect (nume duplicate, rezumat gol, fără cerință, neexecutat niciodată, învechit), KPI-uri, 9 verificări, modal cu pași și cerințe, export CSV (#1956)
24h. **[Test Plan Execution History](Execution-History-Report-Modernized)** - Raport nou: istoricul execuțiilor planului (build/platform/status/tester), KPI-uri, modal de detaliu cu defecte și export CSV (#1961)
24i. **[Baseline Snapshot Creation](Baseline-Snapshot-Creation)** - Creare explicită a unui instantaneu de referință per platformă, cu previzualizare, instantanee existente și refuz la plan fără execuții (#1964)
24j. **[Test Plan Build × Platform Coverage Matrix](Test-Plan-Build-Platform-Coverage-Modernized)** - Raport nou: acoperirea fiecărui build pe fiecare platformă, cu matrice build × platformă, KPI-uri, verdict, totaluri per build/platformă, filtrare prin clic pe celulă și export CSV (#1987)
24j. **[Requirements Based Report](Requirements-Based-Report)** - Raportul de acoperire a cerințelor pe plan: filtre platformă/build, verdict pe cerință, TCs legate expandabile, i18n EN/RO; controllerul legacy retras în shim (#1966)
24k. **[Work Areas Hub](Modernize-Work-Areas-Hub)** - Pagina modernă de pornire a zonelor de lucru: patru carduri gated pe drepturi, păstrarea contextului proiect/plan și redirectarea linkurilor legacy `frmWorkArea.php?feature=` (#1971)
24l. **[Test Plan Execution Burn-down](Execution-Burn-Down-Report-Modernized)** - Raport nou: seria planului în timp (executat cumulat vs rămas de executat), fereastră 7–365 zile, filtru build, KPI-uri, tabel zilnic cu totaluri, export CSV și repararea totalurilor pe fereastră (#1973/#1974)

24m. **[Test Plan Results by Build](Test-Plan-Results-by-Build-Modernized)** - Raport nou: starea fiecărui build al planului (executat/pass/fail/blocked/not run, coverage, pass rate, evenimente, ultima execuție), instantaneu plan-wide cu „latest wins”, filtru platformă, KPI-uri, verdict și export CSV (#1980)

24n. **[Test Plan Blocked Tests Ageing](Test-Plan-Blocked-Tests-Ageing-Modernized)** - Raport nou: îmbătrânirea backlog-ului blocat — fiecare versiune de test a cărei ultimă execuție este blocată, cu vechimea în zile, build/platformă, tester, defecte asociate și nota de blocare; verdict at_risk > 30 zile / watch > 7 zile, 9 KPI-uri, refiltrare build/platformă (un test recuperat pe un build nou nu mai este blocat), tabel oldest-first și export CSV (#1981)

24o. **[Test Plan Completion Forecast](Test-Plan-Completion-Forecast-Modernized)** - Raport nou: prognoza finalizării planului — viteza de execuție (primele execuții/zi) pe o fereastră glisantă de 1–90 zile, data estimată de finalizare a lucrului rămas, verdict per milestone (on_track / at_risk ≤ +7 zile / late / past_due / stalled / no_milestone), 9 KPI-uri, tabel de proiecție pe milestone-uri, activitate zilnică și export CSV (#1983)

24p. **[Test Plan Execution Effort](Test-Plan-Execution-Effort-Modernized)** - Raportul 1.9.20 estamat vs real adus în 2.0.1: pentru fiecare versiune de test asignată, estimarea, durata reală înregistrată, variația (min/%) și verdictul over/within/not_run/untimed/no_estimate față de o toleranță configurabilă 0–100%, tabel ordonat după depășire + defalcare pe suită, 9 KPI-uri, refiltrare build/platformă, verdict de plan over/within/no_data, export CSV (#1984)
24q. **[Test Plan Design Version Drift](Version-Drift-Modernized)** - Raport nou: compară versiunea de design fixată în plan cu ultima versiune de design a cazului; KPI-uri, verdict at_risk/watch/clean/no_data, filtre build/platformă/verdict, detaliu versiuni+execuții, export CSV (#2177)
24q. **[Test Plan Custom Fields Coverage](Test-Plan-Custom-Fields-Coverage-Modernized)** - Raport nou: acoperirea câmpurilor personalizate de proiectare a planului pe tot proiectul — un rând per plan cu atribuiri, cazuri cu valori, procent de acoperire și status empty/not_filled/partial/complete, 6 KPI-uri, filtru de status, legătură către raportul per plan și export CSV (#1994)
24q1. **[Classic Requirement Search](Classic-Requirement-Search)** - Ecranul modern de căutare clasică a cerințelor: criterii AND complete, versiuni + revizii în același rezultat, câmpuri personalizate, DataTables, stări/localizare EN/RO și BFF cu verificare drepturilor pe proiectul adresat (#2185)

24r. **[Test Plan Suite × Platform Coverage Matrix](Test-Plan-Suite-Platform-Coverage-Modernized)** - Raport nou: matrice suită × platformă — suitele planului pe rânduri, platformele pe coloane, fiecare celulă cu acoperirea și rata de trecere din ultima execuție per (platformă, versiune de test), aplicabilitate din `testplan_tcversions.platform_id`, filtrare pe celulă și pe platformă, CSV.

### 🌍 i18n & Modernization:
25. **[i18n — Localizare](i18n-Localizare)** - 10 limbi, switcher automat, arhitectura tehnica, cum adaugi o limba noua

### 📖 Reference & Best Practices:
26. **[Bune Practici](Bune-Practici)** - Workflow ideal, tips, recommendations, pre-launch checklist
27. **[Event Viewer](Event-Viewer)** - Monitorizare evenimente în timp real (filtru, chart-uri, ștergere, screenshot)
28. **[Developer Guide](Developer-Guide)** - Architecture, codebase, contribution guide
29. **[REST API Testing](REST-API-Testing)** - API testing guide
30. **[System Information & Diagnostics](System-Information-Diagnostics)** - System info, logs, troubleshooting
31. **[CHANGELOG 2.0.1](CHANGELOG-2.0.1)** - What was implemented in TestLink 2.0.1 (Refs #1424)
32. **[Prima Bug din Istorie](Prima-Bug-Istorica)** - 9 septembrie 1947: fluturele din Harvard Mark II, originea cuvântului *bug* și a debugging-ului (Refs #1288)

---

## 🎯 Quick Navigation by Role

### 👨‍💻 Pentru Tester:
1. **[Primii Pași](Primii-Pași)** → Login
2. **[Execuția Testelor](Execuția-Testelor)** → Execute your assigned tests
3. **[Gestionarea Bug-urilor](Gestionarea-Bug-urilor-si-Problema)** → Report bugs
4. **[Rapoarte](Rapoarte)** → View your results

### 👨‍💼 Pentru Manager:
1. **[Gestionarea Proiectelor](Gestionarea-Proiectelor)** → Create project
2. **[Gestionarea Cerințelor](Gestionarea-Cerințelor)** → Define requirements
3. **[Planuri de Test](Planuri-de-Test)** → Create & assign plans
4. **[Rapoarte](Rapoarte)** → Track progress & quality
5. **[Bune Practici](Bune-Practici)** → Follow proven workflow

### 🔧 Pentru Administrator:
1. **[Utilizatori și Roluri](Utilizatori-și-Roluri)** → User management
2. **[Integrări Externe](Integrări-Externe)** → JIRA/GitHub/GitLab setup
3. **[Pluginuri](Pluginuri)** → Enable extensions
4. **[Bune Practici](Bune-Practici)** → System setup

---

## 📊 Features Coverage:

| Feature | Documentat | Page |
|---------|-----------|------|
| Autentificare | ✅ | Primii Pași |
| Utilizatori & Roluri | ✅ | Utilizatori și Roluri |
| Proiecte | ✅ | Gestionarea Proiectelor |
| Build-uri | ✅ | Gestionarea Build-urilor |
| Platforme | ✅ | Platforme Management |
| Test Cases | ✅ | Gestionarea Cazurilor de Test |
| Keywords | ✅ | Keywords și Tags |
| Custom Fields | ✅ | Câmpuri Personalizate |
| Cerințe | ✅ | Gestionarea Cerințelor |
| Planuri | ✅ | Planuri de Test |
| Adăugare/Înlăturare Cases | ✅ | Adăugare/Înlăturare Test Cases |
| Execuție Teste | ✅ | Execuția Testelor |
| Bug Management | ✅ | Gestionarea Bug-urilor |
| Issue Tracker | ✅ | Issue Tracker Management |
| Code Tracker | ✅ | Code Tracker Management |
| Trasabilitate | ✅ | Cerințe și Trasabilitate |
| Rapoarte | ✅ | Rapoarte |
| Căutare | ✅ | Căutare și Filtrare |
| Integrări | ✅ | Integrări Externe |
| i18n / Localizare | ✅ | i18n — Localizare |
| Pluginuri | ✅ | Pluginuri |
| Best Practices | ✅ | Bune Practici |
| Istoric / Originele termenului *bug* | ✅ | Prima Bug din Istorie |

---

## 🔑 Key Features at a Glance

- ✅ **Multi-role RBAC** - Admin, Manager, Tester, Viewer cu permisiuni granulare
- ✅ **Complete Test Lifecycle** - Creare → Planning → Execution → Analysis
- ✅ **Requirements Traceability** - Link test cases cu requirements
- ✅ **Multi-platform Testing** - Windows, macOS, Linux, iOS, Android
- ✅ **Build Management** - RC1, RC2, GA, Hotfix versioning
- ✅ **Bug Integration** - Auto-sync cu JIRA, GitHub, GitLab, Mantis
- ✅ **Advanced Search** - Find tests cu AND/OR/NOT operators
- ✅ **Flexible Metadata** - Custom fields + Keywords/Tags
- ✅ **Rich Reporting** - 7 tip-uri de rapoarte
- ✅ **Extensibility** - Plugins cu hook system

---

## 📈 Statistics

- **23 Wiki Pages** - Complete user documentation în limba Română
- **50+ GitHub Issues** - Technical documentation per modul
- **~50,000 cuvinte** - Comprehensive coverage
- **Sute de exemple** - Real-world scenarios
- **Best practices** - Workflow guidance

---

## 🚀 Versiune & Suport

- **TestLink v2.0.1 [TEST]**
- **Autentificare:** OAuth (GitHub, GitLab, Google) + Utilizator/Parolă + LDAP
- **Bază:** MySQL 5.7.24+ / MariaDB 11.4+
- **PHP:** 8.1+
- **Suport:** Contact administrator

---

## 🎓 Cum să Folosești Această Documentație:

1. **Novice?** Porneste cu [Ce este TestLink](Ce-este-TestLink)
2. **Need setup help?** Merge la [Gestionarea Proiectelor](Gestionarea-Proiectelor)
3. **Writing tests?** Consulta [Gestionarea Cazurilor de Test](Gestionarea-Cazurilor-de-Test)
4. **Executing?** Urmareste [Execuția Testelor](Execuția-Testelor)
5. **Analysis?** Vezi [Rapoarte](Rapoarte)
6. **Quick lookup?** Foloseș [Căutare](Cautare-si-Filtrare-Avansata)

---

**🎯 Documentația COMPLETĂ - Nimic nu lipsește! Toată informația are în Wiki! 🚀**

**Gata să înveți? Porneste cu [Ce este TestLink](Ce-este-TestLink)!**



- [Plan Milestones View shim (#1970)](Modernized-planMilestonesView-shim) — legacy planMilestonesView.php redirected to modern planMilestones.html

- [Copy Execute Task Assignment (Modernized)](Copy-Execute-Task-Assignment-Modernized)

- [Modernize: Test Plan Build Freshness (#2182)](Modernize-buildFreshness)
