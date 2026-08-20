# i18n — Internationalizare (Localizare) — Wiki

TestLink 2.0.1 introduce un sistem de internationalizare (i18n) pentru toate ecranele modernizate, permitand utilizatorilor sa schimbe limba interfetei direct din pagina, fara relogare.

**Componente:** `gui/templates/i18n/i18n.js` + fisiere JSON per limba  
**Acoperire:** 7 pagini modernizate, 10 limbi disponibile  
**Prerequisite:** Niciunul — i18n merge pentru orice utilizator logat

---

## Table of Contents

1. [Ce Este i18n?](#1-ce-este-i18n)
2. [Limbi Disponibile](#2-limbi-disponibile)
3. [Cum Functioneaza](#3-cum-functioneaza)
4. [Detectarea Limbii](#4-detectarea-limbii)
5. [Switcher-ul de Limba](#5-switcher-ul-de-limba)
6. [Pagini Modernizate cu i18n](#6-pagini-modernizate-cu-i18n)
7. [Arhitectura Tehnica](#7-arhitectura-tehnica)
8. [Adaugarea unei Limbi Noi](#8-adaugarea-unei-limbi-noi)
9. [Adaugarea unui Text Nou](#9-adaugarea-unui-text-nou)
10. [Fisiere si Referinte](#10-fisiere-si-referinte)

---

## 1. Ce Este i18n?

i18n (de la **i**nternationalizatio**n** — 18 litere intre i si n) este sistemul care permite TestLink sa afiseze textele interfetei in limba aleasa de utilizator.

**Inainte de i18n:**
- Toate textele erau scrise direct in HTML/PHP in Engleza
- Utilizatorul nu putea schimba limba
- Ecranele moderne (Event Viewer, User Management etc.) erau doar in Engleza

**Dupa i18n:**
- Textele sunt in fisiere JSON separate pe limbi
- Utilizatorul selecteaza limba din dropdown — pagina se reincarca tradusa
- Detectarea automata a limbii din profilul utilizatorului

---

## 2. Limbi Disponibile

| Cod | Limba | Nativ | Status |
|-----|-------|-------|--------|
| `en` | English | English | ✅ Complet |
| `ro` | Romana | Romana | ✅ Complet |
| `de` | German | Deutsch | ✅ Complet |
| `fr` | French | Francais | ✅ Complet |
| `es` | Spanish | Espanol | ✅ Complet |
| `it` | Italian | Italiano | ✅ Complet |
| `pt` | Portuguese | Portugues | ✅ Complet |
| `ru` | Russian | Русский | ✅ Complet |
| `ja` | Japanese | 日本語 | ✅ Complet |
| `zh` | Chinese Simplified | 中文 | ✅ Complet |

**Total: 10 limbi, ~160 chei de traducere fiecare**

---

## 3. Cum Functioneaza

### Fluxul unei Pagini

```
1. Pagina se incarca (ex: eventviewer.html)
2. TLi18n.load(callback) este apelat
3. Locale detection:
   a. ?locale= din URL → folosit daca exista
   b. Profilul utilizatorului din DB → /api/userinfo/
   c. Default → 'en'
4. Se incarca fisierul JSON (ex: /gui/templates/i18n/ro.json)
5. TLi18n.apply() traduce toate elementele cu data-i18n="key"
6. TLi18n.initLocaleSwitcher()Afiseaza dropdown-ul
```

### In HTML — Elemente Statice

Elementele vizibile au atributul `data-i18n`:

```html
<span data-i18n="header.eventViewer">Event Viewer</span>
<span data-i18n="header.eventViewerSub">real-time log monitoring</span>
```

Dupa `TLi18n.apply()`, textele devin:

```html
<span data-i18n="header.eventViewer">Vizualizare Evenimente</span>
<span data-i18n="header.eventViewerSub">monitorizare logs in timp real</span>
```

### In JavaScript — Texte Dinamice

Pentru texte construite in JS:

```javascript
// In loc de:
$('#footer').text(r.total + ' events | Generated on ' + new Date().toLocaleString());

// Se foloseste:
$('#footer').text(TLi18n.t('ev.eventsCount', {n: r.total}) + ' | ' + TLi18n.t('common.generatedOn') + ' ' + new Date().toLocaleString());
```

### Interpolare

```json
"ev.eventsCount": "{n} events"
"role.deleteUsersMsg": "{n} user(s) currently have this role: {users}"
```

```javascript
TLi18n.t('ev.eventsCount', {n: 90})    // "90 events"
TLi18n.t('role.deleteUsersMsg', {n: 3, users: "admin, sebiboga"})  // "3 user(s) currently have this role: admin, sebiboga"
```

---

## 4. Detectarea Limbii

Ordinea de prioritate (de la cea mai mare la cea mai mica):

| Prioritate | Sursa | Exemplu | Cand se foloseste |
|-----------|-------|---------|-------------------|
| 1 | `?locale=` URL param | `?locale=ro` | Override explicit — utilizatorul a schimbat limba |
| 2 | Profilul din DB | `ro_RO` | Prima accesare — detecteaza automat din profil |
| 3 | Default | `en` | Daca nu e logat sau profilul nu are locale setat |

**Important:** `localStorage` NU mai este folosit pentru detectare (a fost eliminat pentru ca suprascria setarea din profil).

---

## 5. Switcher-ul de Limba

Switcherul apare in header-ul fiecarei pagini modernizate:

```
┌──────────────────────────────────────────────────────┐
│ Vizualizare Evenimente  monitorizare logs  [Romana ▼]│
└──────────────────────────────────────────────────────┘
```

**Comportament:**
1. Dropdown cu 10 limbi
2. La selectie: se adauga `?locale=xx` in URL → pagina se reincarca
3. Selectia este valabila doar pentru sesiunea curenta (nu se salveaza in localStorage)
4. Limba urmatoarei pagini vine din profilul utilizatorului

---

## 6. Pagini Modernizate cu i18n

| Pagina | Fisier | Chevron Tabs | Locale Switcher |
|--------|--------|:---:|:---:|
| Event Viewer | `eventviewer/eventviewer.html` | Nu | ✅ |
| User Management | `usermanagement/usersView.html` | ✅ | ✅ |
| Role Management | `usermanagement/rolesView.html` | ✅ | ✅ |
| Assign Project Roles | `usermanagement/usersAssignProject.html` | ✅ | ✅ |
| Assign Plan Roles | `usermanagement/usersAssignPlan.html` | ✅ | ✅ |
| Custom Fields | `cfields/cfieldsView.html` | Nu | ✅ |
| User Profile | `usermanagement/userInfo.html` | Nu | ✅ |

**Cele 4 pagini User Management** impart aceeasi bara de tab-uri tradusa.

---

## 7. Arhitectura Tehnica

### Fisierul Principal: `i18n.js`

Modul IIFE (Immediately Invoked Function Expression) — expune API public:

```javascript
var TLi18n = (function() {
  // Private
  var _locale = 'en';
  var _strings = {};
  
  function load(callback) { ... }      // Incarca traducerile
  function apply(root) { ... }          // Aplica pe elementele data-i18n
  function t(key, params) { ... }       // Returneaza string tradus
  function initLocaleSwitcher(sel) { ... } // Creeaza dropdown-ul
  
  // Public
  return {
    load: load,
    apply: apply,
    t: t,
    initLocaleSwitcher: initLocaleSwitcher,
    getLocale: function() { return _locale; }
  };
})();
```

### Fisiere JSON — Structura

```json
{
  "_meta": { "name": "English", "code": "en" },
  "app.version": "2.0.1 [TEST]",
  
  "header.eventViewer": "Event Viewer",
  "header.eventViewerSub": "real-time log monitoring",
  
  "ev.logLevels": "Log Levels",
  "ev.user": "User",
  "ev.allUsers": "All users",
  "ev.eventsCount": "{n} events",
  
  "common.cancel": "Cancel",
  "common.save": "Save",
  "common.loading": "Loading..."
}
```

### Codul de Mapare Locale

TestLink foloseste coduri de 6 caractere (`ro_RO`, `en_GB`), i18n foloseste 2 caractere (`ro`, `en`):

```javascript
var LOCALE_MAP = {
  'en_GB': 'en', 'en_US': 'en',
  'ro_RO': 'ro',
  'de_DE': 'de',
  'fr_FR': 'fr',
  'es_ES': 'es', 'es_AR': 'es',
  'it_IT': 'it',
  'pt_BR': 'pt', 'pt_PT': 'pt',
  'ru_RU': 'ru',
  'ja_JP': 'ja',
  'zh_CN': 'zh'
};
```

---

## 8. Adaugarea unei Limbi Noi

### Pasul 1: Creaza fisierul JSON

Copiaza `en.json` si redenumeste-l:

```bash
cp gui/templates/i18n/en.json gui/templates/i18n/xx.json
```

### Pasul 2: Actualizeaza _meta

```json
{
  "_meta": { "name": "Numele Limbii", "code": "xx" },
  ...
}
```

### Pasul 3: Traduce toate valorile

Schimba doar valorile (partea din dreapta), nu cheile:

```json
{
  "header.eventViewer": "Vizualizare Evenimente",
  "ev.logLevels": "Niveluri Log",
  ...
}
```

### Pasul 4: Adauga in switcher

In `i18n.js`, adauga in array-ul `locales`:

```javascript
var locales = [
  { code: 'en', label: 'English' },
  { code: 'ro', label: 'Romana' },
  { code: 'xx', label: 'Numele Limbii' },  // ← ADAUGA AICI
  ...
];
```

### Pasul 5: Testeaza

Navigheaza la orice pagina modernizata cu `?locale=xx` si verifica ca toate textele sunt traduse.

---

## 9. Adaugarea unui Text Nou

### In HTML

1. Adauga atributul `data-i18n` pe element:

```html
<button data-i18n="myNewButton">Click Me</button>
```

2. Adauga cheia in TOATE fisierele JSON:

```json
"myNewButton": "Click Me"          // en.json
"myNewButton": "Apasa Aici"        // ro.json
"myNewButton": "Klicken Sie hier"  // de.json
... (10 fisiere)
```

### In JavaScript

```javascript
// In loc de:
alert('Saved successfully!');

// Foloseste:
alert(TLi18n.t('msg.savedSuccess'));
```

Si adauga cheia in toate fisierele JSON.

---

## 10. Fisiere si Referinte

| Fisier | Dimensiune | Descriere |
|--------|-----------|-----------|
| `gui/templates/i18n/i18n.js` | ~210 linii | Modul i18n principal |
| `gui/templates/i18n/en.json` | ~160 chei | Engleza (original) |
| `gui/templates/i18n/ro.json` | ~160 chei | Romana |
| `gui/templates/i18n/de.json` | ~160 chei | Germana |
| `gui/templates/i18n/fr.json` | ~160 chei | Franceza |
| `gui/templates/i18n/es.json` | ~160 chei | Spaniola |
| `gui/templates/i18n/it.json` | ~160 chei | Italiana |
| `gui/templates/i18n/pt.json` | ~160 chei | Portugheza |
| `gui/templates/i18n/ru.json` | ~160 chei | Rusa |
| `gui/templates/i18n/ja.json` | ~160 chei | Japoneza |
| `gui/templates/i18n/zh.json` | ~160 chei | Chineza |

### Chei de Traducere per Zona

| Zona | Prefix | Nr. Chei | Exemple |
|------|--------|----------|---------|
| Header | `header.*` | 14 | `header.eventViewer`, `header.userManagement` |
| Common | `common.*` | 12 | `common.cancel`, `common.save`, `common.loading` |
| Event Viewer | `ev.*` | 17 | `ev.logLevels`, `ev.apply`, `ev.eventsCount` |
| User Management | `user.*` | 13 | `user.login`, `user.firstName`, `user.createUser` |
| Role Management | `role.*` | 16 | `role.name`, `role.rights`, `role.system` |
| Assign | `assign.*` | 12 | `assign.testProject`, `assign.saveChanges` |
| Profile | `profile.*` | 23 | `profile.personalData`, `profile.changePassword` |
| Custom Fields | `cf.*` | 18 | `cf.label`, `cf.type`, `cf.createCustomField` |
| Tabs | `tab.*` | 4 | `tab.userManagement`, `tab.roleManagement` |
| Messages | `*.msg.*` | 12 | `profile.msg.profileUpdated`, `role.error.save` |
