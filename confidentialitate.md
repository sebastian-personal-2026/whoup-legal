---
title: Politica de confidențialitate
permalink: /confidentialitate
---

<!-- GENERAT de scripts/build-legal-site.mjs. Nu se editează aici:
     sursa este docs/confidentialitate.md, iar modificările de aici se pierd. -->
**Ultima actualizare: 21 decembrie 2026**

Adresa publică a acestui document:
<https://whoup.ro/confidentialitate>

---

## Pe scurt

**WHOUP** îți arată cine e disponibil să iasă din casă în apropierea ta,
chiar acum. Ca să facă asta, are nevoie de poziția ta. Pentru că știm cât de
sensibil e lucrul ăsta, l-am construit cu trei reguli pe care le poți verifica
în felul în care se comportă aplicația:

1. **Poziția ta exactă nu ajunge niciodată la alți utilizatori.** Serverul o
   primește, dar celorlalți le dă doar celula de aproximativ 150 de metri în
   care te afli. Doi oameni din aceeași celulă primesc exact aceleași
   coordonate.
2. **Poziția se stochează doar cât timp ești disponibil.** Când oprești
   disponibilitatea, rândul cu poziția ta se șterge din baza de date; când
   expiră singură, se șterge în cel mult cinci minute, chiar dacă nu mai
   deschizi aplicația. Nu e o setare pe care ai putea s-o uiți pornită.
3. **Data nașterii nu părăsește serverul.** Stă într-un tabel separat. Afară
   iese doar vârsta în ani.

Nu vindem date nimănui. Nu facem publicitate targetată. Nu folosim date de
localizare în alt scop decât cel pentru care e făcută aplicația.

---

## 1. Cine este operatorul

**EBEBE RETAIL CSA S.R.L.**, cu sediul în Str. Mărgeanului nr. 22, bl. M35,
sc. 2, et. 7, ap. 69, camera 1, Sector 5, București, România, CUI **42863783**,
înregistrată la Registrul Comerțului sub nr. **J40/9152/03.08.2020**, este
operatorul datelor tale cu caracter personal în sensul Regulamentului (UE)
2016/679 (GDPR).

Pentru orice întrebare sau cerere legată de datele tale, scrie la `whoup.contact@gmail.com`.

Nu am desemnat un responsabil cu protecția datelor (DPO): nu ne încadrăm în
niciunul dintre cazurile în care legea îl cere. Cererile le tratăm direct, la
adresa de mai sus.

---

## 2. Ce date colectăm, de ce, și în ce temei

### 2.1. Contul

| Dată | De ce |
|---|---|
| Adresa de email | Ca să te poți conecta și ca să-ți trimitem emailurile legate de cont, cum ar fi confirmarea adresei sau resetarea parolei |
| Parola | Nu o vedem niciodată: se stochează sub formă de amprentă criptografică (hash) |

**Temei:** executarea contractului dintre tine și noi (art. 6 alin. 1 lit. b
GDPR) — fără cont, aplicația nu poate funcționa.

### 2.2. Profilul, vizibil celorlalți utilizatori

Numele afișat, descrierea, poza de profil (dacă alegi să pui una) sau avatarul
desenat, limbile vorbite, interesele, eticheta „nou în zonă", etichetele „la
întâlnire", genul (dacă alegi să-l completezi) și vârsta în ani.

Toate acestea sunt **publice pentru ceilalți utilizatori ai aplicației**. Le
completezi tu, iar aplicația funcționează și dacă lași aproape totul gol: poza
nu este obligatorie niciodată.

**Temei:** executarea contractului.

### 2.3. Data nașterii

Se stochează separat de restul profilului, într-un tabel din care **nu iese
niciodată în aplicație**. Din ea calculăm doar vârsta în ani, iar aceea se
vede pe profilul tău public.

O folosim în două scopuri: să afișăm vârsta și să verificăm pragul de 18 ani.

**Temei:** executarea contractului și obligația noastră de a nu permite accesul
minorilor (art. 6 alin. 1 lit. b și c).

### 2.4. Disponibilitatea

Intenția pentru care ești disponibil (un pahar, o cafea, o masă, business, sport,
plimbat câinele, ieșit cu copiii, dating), pentru cât timp, nota liberă pe care
o scrii („la Ceaun, pe la 19:30") și dacă ai bifat „sunt deja acolo".

Cât timp disponibilitatea este activă, aceste date sunt **vizibile celorlalți
utilizatori din apropiere**. Ele expiră singure, la termenul ales de tine.

Separat, păstrăm un **istoric fără nume**: pentru ce intenții s-a pornit o
disponibilitate, când a pornit și când s-a oprit. Nu conține contul tău, nota,
poziția sau altceva despre tine, deci nu se poate lega de tine. Îl folosim doar
ca să numărăm câți oameni sunt pe hartă seara.

**Temei:** executarea contractului.

### 2.5. Locația — secțiunea care contează cel mai mult

Aplicația cere permisiunea de localizare doar cât timp o folosești în
prim-plan. **Nu urmărim poziția în fundal**, niciodată.

Ce se întâmplă exact cu ea:

- **Telefonul trimite poziția exactă** către serverul nostru, dar numai cât
  timp ai o disponibilitate activă **și** ai pornită setarea „Apari pe hartă".
- **Serverul o stochează**, ca să poată calcula ce e în jurul tău.
- **Ceilalți utilizatori primesc doar celula de ~150 m** în care te afli,
  rotunjită mereu la fel (nu cu zgomot aleatoriu, tocmai ca nimeni să nu poată
  deduce poziția exactă făcând media mai multor măsurători). Distanța afișată
  se calculează din poziția deja rotunjită. Până pe 16 decembrie 2026 celula
  avea ~250 m.
- **Numele tău apare lângă marcajul de pe hartă doar pentru oamenii cu care
  ai deja o conversație.** Pentru toți ceilalți, pe hartă se vede doar iconița
  intenției, iar numele apare abia când cineva atinge marcajul și deschide
  cardul. Dacă ștergi conversația sau blochezi persoana, numele tău nu-i mai
  apare pe hartă.
- **Când oprești disponibilitatea, rândul cu poziția se șterge.** La fel dacă
  oprești „Apari pe hartă" sau dacă te deconectezi. Dacă disponibilitatea
  expiră singură, serverul șterge poziția în cel mult cinci minute — fără să
  aștepte să deschizi din nou aplicația.

Poziția ta exactă nu este arătată niciunui alt utilizator, în nicio situație.

**Temei:** executarea contractului, pe baza permisiunii pe care o dai din
sistemul telefonului. Poți retrage permisiunea oricând din setările
telefonului; aplicația rămâne folosibilă, dar nu-ți mai poate arăta ce e lângă
tine.

### 2.6. Mesajele

Textul mesajelor (maximum 500 de caractere), momentul trimiterii și, dacă
trimiți un punct de întâlnire, coordonatele acelui punct și numele localului.

Punctul de întâlnire îl vede **doar persoana cu care vorbești**. Nu apare
nicăieri public.

Două lucruri pe care le spunem pe față:

- **Mesajele nu pot fi modificate sau șterse**, nici de tine, nici de
  destinatar. Este o măsură de siguranță: altfel, cine hărțuiește pe cineva
  și-ar putea șterge dovada exact înainte ca noi să ne uităm peste o raportare.
- **„Șterge conversația" o scoate din lista ta**, nu din a celuilalt și nu din
  baza de date. După ștergere nu mai vezi mesajele de dinainte; ele rămân
  stocate și pot fi citite de noi în cazul unei raportări.
- **Mesajele tale rămân la celălalt și după ce îți ștergi contul**, fără
  numele și fără poza ta: apar ca de la „Cont șters", iar în conversație nu
  se mai poate scrie. Din același motiv: ștergerea contului n-are voie să fie
  o cale de a distruge dovada. Conversația se șterge cu totul când își șterge
  contul și celălalt.

**Temei:** executarea contractului, plus interesul nostru legitim de a menține
un mediu sigur (art. 6 alin. 1 lit. f).

### 2.7. Postările

Textul postării, locul de care o legi și termenul de expirare. Sunt publice
pentru utilizatorii din apropiere. Nu pot fi modificate — se șterg și se scriu
altele.

**Temei:** executarea contractului.

### 2.8. Siguranță: blocări și raportări

- **Blocările:** cine pe cine a blocat. Efectul este reciproc — dacă blochezi
  pe cineva, nu vă mai vedeți deloc, în niciun sens.
- **Raportările:** pe cine ai raportat, motivul ales, detaliile scrise de tine
  (opțional), și ce am hotărât noi în urma ei.

**Raportările nu se pot citi din aplicație**, nici măcar de cel care le-a
trimis. Un ecran care ar arăta „ai fost raportat de 3 ori" ar transforma
raportarea într-o armă.

O raportare **supraviețuiește ștergerii contului celui care a trimis-o**, dar
fără legătura cu el: informația despre persoana raportată nu dispare pentru că
a plecat cel care a semnalat-o.

O raportare **despre cineva care își șterge contul se păstrează un an** de la
ștergere, împreună cu adresa de email și numele afișat pe care le avea atunci.
Fără ele, raportarea n-ar mai spune despre cine e vorba, iar un om hărțuit
trebuie să poată merge la poliție și după ce celălalt a plecat din aplicație.
După un an se șterge automat.

**Temei:** interesul legitim de a proteja utilizatorii și obligațiile care ne
revin ca furnizor de serviciu (art. 6 alin. 1 lit. f și c).

### 2.9. Notificări

Dacă accepți notificările, stocăm un identificator al aparatului tău (token de
notificare) și platforma (iOS sau Android), ca să putem trimite notificarea
atunci când primești un mesaj. Dacă activezi digestul zilnic, stocăm ora la
care îl vrei și ziua în care ți l-am trimis ultima dată.

Tokenul aparține **aparatului**, nu contului: dacă altcineva se conectează pe
același telefon, tokenul trece la contul lui, ca notificările să nu ajungă la
fostul proprietar.

**Temei:** consimțământul tău, dat prin acceptarea notificărilor. Îl poți
retrage oricând din setările telefonului.

### 2.10. Erori tehnice

Când aplicația se defectează pe telefonul tău, ne trimite mesajul erorii, urma
tehnică a defectului, versiunea aplicației și platforma. Dacă ești conectat, se
trimite și identificatorul contului tău.

Nu citim aceste date din aplicație și nu le folosim în alt scop decât repararea
defectelor. Le păstrăm cel mult **90 de zile**, apoi se șterg automat.

**Temei:** interesul legitim de a menține aplicația în stare de funcționare.

### 2.11. Abonamentul

Stocăm doar dacă ai sau nu abonament activ.

**Plata trece integral prin App Store sau Google Play.** Nu vedem și nu
stocăm niciodată datele cardului tău. Pentru facturare și rambursări se aplică
politicile Apple, respectiv Google.

**Temei:** executarea contractului.

### 2.12. Contoare fără nume

Aplicația ne spune când e deschisă și când folosești câteva lucruri din ea:
deschizi cardul unui local, apeși o scurtătură de deasupra hărții („Lucru la
laptop”), „Cum ajung” sau „Trimite unui prieten”. Fiecare devine un rând cu
patru informații: **ce s-a întâmplat, dacă telefonul e iPhone sau Android,
dacă aveai cont și momentul.**

Rândul **nu conține** contul tău, numele localului, poziția sau vreun
identificator al telefonului ori al instalării. Deci nu se poate lega de tine
și nici de celelalte rânduri ale tale: nu putem afla ce a făcut un om anume.
Ca să nu numere de două ori prima deschidere, aplicația ține minte pe telefonul
tău doar că a mai fost deschisă; informația asta nu pleacă de pe telefon. Ca
orice cerere către server, și aceasta trece prin Supabase, care vede adresa IP
a telefonului; noi n-o scriem în contoare.

Le folosim doar ca să numărăm câți oameni deschid aplicația și ce le e util.
Se șterg automat după un an.

**Temei:** interesul legitim de a afla dacă aplicația e utilă și ce trebuie
îmbunătățit.

---

## 3. Cui transmitem datele

Nu vindem date. Nu le dăm brokerilor de date. Nu facem publicitate targetată.

Lucrăm cu următorii furnizori, strict pentru ca aplicația să funcționeze:

| Furnizor | Ce face | Ce vede |
|---|---|---|
| **Supabase** | Baza de date, autentificarea, stocarea pozelor | Toate datele descrise mai sus. Serverele sunt în Uniunea Europeană (Frankfurt, Germania) |
| **Expo** | Actualizările aplicației și livrarea notificărilor | Tokenul de notificare și conținutul notificării |
| **Apple (APNs)** și **Google (Firebase Cloud Messaging)** | Livrarea propriu-zisă a notificării pe telefon | Tokenul aparatului și conținutul notificării |
| **MapTiler** | Fundalul hărții (străzi, clădiri) | Adresa IP a telefonului și zona de hartă la care te uiți. **Nu primește poziția ta și nu știe cine ești** |
| **Resend** | Trimiterea emailurilor legate de cont (confirmarea adresei, resetarea parolei) | Adresa ta de email și textul emailului. Emailurile pleacă de pe servere din Uniunea Europeană (Irlanda). Nu urmărim dacă deschizi emailul sau pe ce apeși în el |
| **Cloudflare** și **Google (Gmail)** | Primirea emailurilor pe care ni le trimiți: Cloudflare le redirecționează pe cele trimise la o adresă `@whoup.ro`, iar căsuța în care le citim este în Gmail | Adresa ta de email și ce ne scrii |
| **Apple App Store** / **Google Play** | Distribuția aplicației și plata abonamentului | Datele de plată, pe care noi nu le vedem |

Putem transmite date și autorităților, dacă ne obligă legea, sau dacă e necesar
pentru a preveni un pericol pentru viața ori integritatea cuiva.

Furnizorii de mai sus pot procesa date și în afara Uniunii Europene. Când se
întâmplă, transferul se face în temeiul clauzelor contractuale standard
aprobate de Comisia Europeană.

---

## 4. Cât timp păstrăm datele

| Ce | Cât |
|---|---|
| Contul și profilul | Cât timp ai cont |
| Poziția ta | Doar cât ai o disponibilitate activă. Se șterge când o oprești, iar dacă expiră singură, în cel mult cinci minute |
| Disponibilitățile | Expiră la termenul ales și nu mai apar nicăieri; rândul se șterge odată cu contul |
| Istoricul fără nume al disponibilităților | Nu conține nimic despre tine, deci nu se leagă de cont |
| Mesajele și conversațiile | Cât timp există cel puțin unul dintre cele două conturi. Dacă îți ștergi contul, mesajele tale rămân la celălalt, sub „Cont șters"; conversația se șterge cu totul când își șterge contul și el |
| Postările | Expiră la termenul ales; se șterg odată cu contul |
| Blocările | Cât timp ai cont, sau până le anulezi tu |
| Raportările | Se păstrează și după ștergerea contului celui care a raportat, fără legătura cu el. Cele despre un cont șters: un an de la ștergere, apoi se șterg automat |
| Erorile tehnice | Cel mult 90 de zile |
| Contoarele fără nume | Un an, apoi se șterg automat |

---

## 5. Drepturile tale

Ai, în temeiul GDPR:

- **dreptul de acces** — să afli ce date avem despre tine;
- **dreptul la rectificare** — să corectezi ce e greșit; numele, descrierea,
  poza, limbile, interesele și data nașterii le poți schimba direct din
  aplicație;
- **dreptul la ștergere** — vezi secțiunea următoare;
- **dreptul la restricționarea prelucrării**;
- **dreptul la portabilitate** — să primești datele tale într-un format citibil
  de o mașină;
- **dreptul de opoziție** față de prelucrările întemeiate pe interesul nostru
  legitim;
- **dreptul de a-ți retrage consimțământul** pentru notificări și localizare,
  oricând, din setările telefonului.

Scrie la `whoup.contact@gmail.com` și îți răspundem în cel mult **30 de zile**.

Dacă nu ești mulțumit de răspuns, te poți adresa **Autorității Naționale de
Supraveghere a Prelucrării Datelor cu Caracter Personal** (ANSPDCP),
B-dul G-ral. Gheorghe Magheru 28-30, București, www.dataprotection.ro.

---

## 6. Cum îți ștergi contul

**Din aplicație:** `Profil → Cont și securitate → Zonă periculoasă → Șterge
contul definitiv`. Este definitivă și nu poate fi anulată.

**Fără aplicație:** scrie-ne la `whoup.contact@gmail.com` de pe adresa cu care
ți-ai făcut contul. Pașii sunt pe [pagina despre ștergerea
contului]({{ '/stergere-cont' | relative_url }}).

Se șterg: contul, profilul, data nașterii, poza de profil, disponibilitățile,
poziția, postările, blocările, tokenurile de notificare, conversațiile în care
n-a scris nimeni nimic și cele în care celălalt și-a șters deja contul.

Rămân, fără numele tău: **mesajele tale din conversațiile celorlalți**, care
apar ca de la „Cont șters" și se șterg când își șterge contul și celălalt
(secțiunea 2.6); istoricul fără nume al disponibilităților (secțiunea 2.4);
raportările pe care le-ai trimis despre alți utilizatori (ca informația despre
cel raportat să nu dispară); și erorile tehnice trimise de telefonul tău, care
se șterg oricum la cel mult 90 de zile.

Dacă **ai fost raportat**, raportarea rămâne un an de la ștergerea contului,
cu adresa de email și numele de atunci (secțiunea 2.8).

---

## 7. Vârsta minimă

Aplicația este **doar pentru persoane de 18 ani și peste**. Pragul este impus
la înscriere și la orice modificare ulterioară a datei nașterii.

Dacă afli că un minor și-a făcut cont, scrie-ne la `whoup.contact@gmail.com` și îl ștergem.

---

## 8. Securitate

Datele stau pe servere în Uniunea Europeană, iar accesul la ele este
restricționat la nivel de bază de date: fiecare utilizator poate citi doar ce
are dreptul să citească, iar regula se aplică pe server, nu în aplicație — o
aplicație modificată nu poate ocoli nimic.

Niciun sistem nu e perfect sigur. Dacă se produce o breșă care îți pune în
pericol drepturile, te anunțăm și anunțăm ANSPDCP în cel mult 72 de ore, cum
cere legea.

---

## 9. Modificări ale acestei politici

Când o modificăm, actualizăm data de la început. Dacă schimbarea e importantă
— de exemplu dacă am începe să colectăm date noi — te anunțăm în aplicație
înainte să intre în vigoare.

---

## 10. Contact

**EBEBE RETAIL CSA S.R.L.** · CUI 42863783 · J40/9152/03.08.2020
Str. Mărgeanului nr. 22, bl. M35, sc. 2, et. 7, ap. 69, camera 1, Sector 5,
București, România · `whoup.contact@gmail.com`
