# Primii Pași - Autentificare și Setup 🚀

## Accesarea TestLink

Deschide browserul și accesează adresa TestLink (de ex: `http://localhost:8090`).

## Metode de Autentificare

### 1️⃣ Login cu Utilizator și Parolă

**Cea mai simplă metodă de login:**

1. Pe pagina de login, introduce **Utilizator** și **Parolă**
2. Apasă **Login**
3. Ești redirecționat la pagina principală

**Cerințe:**
- Contul trebuie creat de Administrator
- Parola trebuie să îndeplinească criteriile de calitate

### 2️⃣ Login cu OAuth (Google, GitHub, GitLab)

**Autentificare prin conturi externe:**

1. Pe pagina de login, selectează **"Login cu [Service]"**:
   - 🔵 **Google** - Utilizează contul Google
   - ⚫ **GitHub** - Utilizează contul GitHub
   - 🟠 **GitLab** - Utilizează contul GitLab

2. Ești redirecționat la serviciul ales
3. Autorizează TestLink să acceseze datele tale de bază
4. Ești redirecționat înapoi la TestLink și conectat automat

**Avantaje:**
- Nu trebuie să-ți amintești o altă parolă
- Contul se creează automat la prima autentificare
- Securitate mai bună cu autentificare în doi pași

### 3️⃣ LDAP/Directory Service (dacă e configurat)

Dacă organizația folosește LDAP:
1. Introduce credențiale LDAP
2. Autentificarea se face pe serverul corporativ
3. Rolurile sunt gestionate de administrator

## Schimbarea Parolei

1. După login, mergi la **Profil Utilizator** (icon utilizator în colțul din dreapta sus)
2. Selectează **Schimbă Parolă**
3. Introduce parola veche
4. Introduce parola nouă de 2 ori
5. Apasă **Salvează**

**Cerințe pentru parolă nouă:**
- Lungime minimă: 8 caractere
- Trebuie să conțină litere mari și mici
- Trebuie să conțină numere
- Trebuie să conțină caractere speciale (opțional)

## Logout

1. Apasă pe iconul utilizatorului din colțul din dreapta sus
2. Selectează **Logout**
3. Ești deconectat și redirecționat la pagina de login

## Prima Autentificare

### Dacă este primo login:

Dacă administratorul a activat **auto-înregistrare**:

1. Pe pagina de login, apasă **Crează Cont**
2. Completează formularul:
   - **Utilizator** - Unic, minim 3 caractere
   - **Parolă** - Trebuie să îndeplinească criterii
   - **Confirmare Parolă** - Aceeași cu cea de sus
   - **Nume** - Prenumele tău
   - **Prenume** - Numele de familie
   - **Email** - Adresa de email validă
3. Apasă **Crează Cont**
4. Administratorii sunt notificați despre noul cont
5. Până când sunt aprobați, poți intra doar cu parolă temporară

## Session și Timeout

- Sessiunea te ține conectat pe durata navegării
- Dacă inactivitate pe 30+ minute, ești deconectat automat
- Trebuie să te reconectezi

## Rezolvare Probleme

### "Utilizator sau parolă incorectă"
- Verifică că scrii corect utilizatorul și parola
- Atenție la CAPS LOCK
- Contactează administratorul dacă uiți parola

### "Contul nu este activat"
- Contul tău este în așteptare de aprobare
- Așteptează notificarea de email de la administrator

### "Autentificare OAuth eșuată"
- Verifică că te-ai logat pe platforma OAuth (Google/GitHub/GitLab)
- Autorizează TestLink să acceseze datele
- Încearcă din nou

### "Nu pot crea cont"
- Verifică dacă auto-înregistrarea este activată
- Contactează administratorul pentru a crea contul manual

---

**Gata? Merge la [Utilizatori și Roluri](Utilizatori-și-Roluri) pentru a înțelege ce poți face!** ✅
