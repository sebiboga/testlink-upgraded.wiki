# Crearea cerințelor din export Mantis XML — ecran modernizat (Refs #1960)

Ecranul orfan 1.9.20 `lib/requirements/reqCreateFromIssueMantisXML.php` (și șablonul Smarty aferent) a fost înlocuit cu o pagină standalone Dashio și un BFF REST cu sesiune și drepturi. Issue de tracking: [#1960](https://github.com/sebiboga/testlink-upgraded/issues/1960).

## De ce

Importatorul Mantis pentru cerințe rămăsese singurul ecran din zonă fără omolog modern, accesibil doar prin URL direct / bookmark. În plus, `dBug()` era instanțiat de două ori pe request și `lib/functions/requirements.inc.php` nu era inclus, ceea ce ducea la fatal error când linkurile interne erau activate.

## Stivă

| Strat | Fișier |
|---|---|
| Ecran | `gui/templates/requirements/reqMantisImport.html` (HTML + JS + CSS Dashio) |
| BFF | `api/reqmantisimport/index.php` — alias stabil către motorul partajat `api/reqfromissues/index.php` (Refs #1503) |
| Motor | `requirement_mgr::createFromMap()` cu maparea legacy Mantis și gestiunea duplicatelor |
| Intrare | linkul `createFromMantisLink` din `reqSpecView.html`, conditionat de `mgt_modify_req`; actiunea `$actions->reqMantisImport` |
| Shim legacy | GET/HEAD → HTTP 302 către ecranul modern; VERB-i de scriere → 405 `modern_endpoint_only` |
| i18n | chei `rqmi.*` in toate cele 10 bundle-uri client; etichetele server `issue_*`, `TestProject` si mesajele de import adaugate in `ro_RO` |

## Comportament

- **Init**: rezolvă specificația și proiectul owner, returnează contextul proiect/spec, limita de upload, drepturile și etichetele localizate.
- **Import**: acceptă un export XML Mantis `<mantis>` / `<issue>`, creează câte o cerință per issue direct sub specificație: `docid = Mantis Task ID:<id>`, titlu `Issue/Task:<id> - <summary>`, descrierea = descriere + pași de reproducere + informații suplimentare. Duplicatele și cerințele FROZEN sunt gestionate de motorul legacy.
- **Ecran**: context, switcher limbă, dropzone, notă de mapare, buton de import cu stare busy, tabel cu rezultate (doc id / cerință / rezultat) și feedback localizat. Stările de eroare 400/401/403/404/405 nu randază formularul.

## Securitate

Guard de same-origin și sesiune înainte de orice acțiune; drepturile `mgt_view_req` + `mgt_modify_req` sunt verificate pe proiectul care deține specificația, nu pe `tproject_id` trimis de client. XML este parsat cu `LIBXML_NONET`, uploadul folosește `is_uploaded_file()` și limita configurată, iar clientul randează toate șirurile server cu `.text()`. Shimul legacy trimite un HTTP 302 real către calea curățată, fără redirect doar în JavaScript.

## Capturi de ecran

Starea normală, după încărcarea unui export cu două issue-uri:

[[File:issue-1960-reqmantis-normal.png|Ecranul de import cerințe Mantis — stare normală]]

Rezultatul unui import (duplicat / FROZEN):

[[File:issue-1960-reqmantis-result.png|Rezultatul importului — două cerințe skipuite ca FROZEN]]

Starea de eroare pentru specificație invalidă:

[[File:issue-1960-reqmantis-error.png|Stare de eroare — specificația cerințelor nu a fost găsită]]

Varianta în limba română, după corectarea etichetelor (#2066):

[[File:issue-1960-reqmantis-ro.png|Import Mantis în limba română — etichete și mesaje localizate]]

## Verificare

Fixture-urile `tmp/fixtures_1960.php` și `tmp/fixtures_1960_mantis.xml` reproduc proiectul RQMI1960, utilizatorul fără drepturi și exportul cu două issue-uri. Suitele `Issue #1960` din `tmp/TLU_Test_Cases.md` acoperă init, import, duplicate/FROZEN, EN/RO, permisiuni, contractul BFF, shimul legacy, expirarea sesiunii și Event Viewer. Defectele găsite în această reluare au fost corectate și închise: #2064, #2065, #2066.
