
## 1. Naslovna stranica
- **Naslov igre: Zeppelino shoterino**
- **Datum: 4.3.2025**
- **Inačica:**
- **Članovi tima:** 
  - Juraj Vito Kuhtić
  - Marko Bosanac
  - Adrian Stojić
  - Matteo Lež 
  - Dino Zerec 
  - David Sedlan

## Sadržaj
- [1. Sažetak](#3-sažetak)
- [2. Igranje](#4-igranje)
- [3. Priča i okružje](#5-priča-i-okružje)
- [4. Vizuali](#6-vizuali)
- [5. Zvuk i glazba](#7-zvuk-i-glazba)
- [6. Tehnički opis](#8-tehnički-opis)
- [7. Plan razvoja](#9-plan-razvoja)
- [8. Marketing i monetizacija](#10-marketing-i-monetizacija)
- [9. Dodaci](#11-dodaci)

## 3. Sažetak
- **Koncept igre**: Zeppelino shoterino je 2D Shoot 'em up igra s prikazom borbe zračnih brodova, korištenjem Mode7 tehnike za stvaranje dojma 3D prostora.  
- **Jedinstvenost**:
  - Mode7 prikaz, inspiriran SNES konzolom
  - Steampunk atmosfera

- **Ciljna publika**
  - Ljubitelji retro igara i steampunk astetike
  - Igrači koji vole Shoot 'em up žanr
  - Casual igrači koji žele brzu i nostalgičnu akciju

## 4. Igranje
- **Osnovne mehanike igre**: Opis ključnih mehanizama.  
  - Player upravlja zračnim brodom koristeći tipkovnicu.
  - Cilj igre je preživjeti što duže i eliminirati neprijateljske zračne brodove.
  - Igra se igra na wave-ove - nema levele, već se težina progresivno povećava.
  - Player ima pristup 3 različita oružja s različitim stilovima pucanja.
  - Pojavljuju se power-upovi koji povećavaju snagu oružja, brzinu pucanja.
  - Zdravlje se može obnoviti prikupljanjem healthpackova koji se nasumično stvaraju .


- **Progresija igre**: 
  - Igra se igra na wave-ove, što je dulje player živ to je veći izazov.
  - Svakih wave povećava se HP neprijatelja.
  - Player prikuplja bodove na temelju uništenih neprijatelja i vremena preživljavanja.
  - Cilj je pstići što veći rezultat i preživjeti što dulje.
  
- **Izazovi i nagrade**: 
  - Stalan napad neprijatelja
  - Rastuća težina s vremenom

- **Nagrade**:
  - Power-upovi (jačanje oružja, dodatna brzina, kratoktrajni štitovi)
  - Različita oružja (machine gun, shotgun, rocket launcher)
 
- **UI/UX**:
  - Vrijeme preživljavanja
  - Trenutni rezultat
  - HP playera
  - Aktivno oružje/power up
  - Timer za power up

## 5. Priča i okružje
- **Narativ**: U steampunk budućnosti, nebo je postalo bojno polje. Korumpirane nacije upravljaju ogromnim zračnim flotama i bore se za dominaciju nad zračnim koridorima. Ti si posljednji nezavisni pilot — heroj nebesa — koji odbija pokleknuti. Jedina tvoja misija: preživjeti što dulje i uništiti što više neprijatelja.

- **Postavke svijeta**: 
  - Igra se odvija u neprekidnom zračnom prostoru
  - Parallax scrolling stvara osjećaj visine i dubine, dok se oblaci i zračni baloni neprestano miču u pozadini.

- **Likovi**: 
  - Player - Pilot, bivši član zračne vojske
  - Neprijateljski zeppelini - razne klase

## 6. Vizuali

- **Vizualni stil**: Igra koristi steampunk estetiku, inspiriranu industrijskom revolucijom i mehaničkim dizajnom 19. stoljeća. Dominiraju tonovi bronce, bakra i metala, uz efekte pare, dima.
 
- **Dizajn likova**: 
  - Neprijatelji: Zeppelini  različitih veličina i boja. Svaki tip ima jedinstvenu siluetu i boju, uz vizualne naznake jačine (npr. više cijevi = više oružja).
- **Dizajni okružja**: Pozadina uključuje plutajuće tvorničke komplekse, srušene zračne brodove, svjetlosne tornjeve

## 7. Zvuk i glazba
- **Zvučni efekti**:
  - Pucanje: Različite vrste oružja koriste karakteristične chiptune zvukove — od brzih “blip” i “pew” efekata za osnovna oružja, do dubokih i pulsirajućih valova za jače projektile.
  - Eksplozije: Kratki, distorzirani zvukovi sa “raspadanjem” u višim frekvencijama, stvaraju dojam digitalne eksplozije.
  - Neprijatelji: motori koji bruje, sirene, zvukovi pogotka ili pada
  - Okolina: zviždanje vjetra, pare pod pritiskom, metalno zveckanje prilikom kolizija.

- **Glazba**:
  - Glazbena podloga je chiptune/8-bit žanra, inspirirana starim SNES i NES igrama.
  - Sastoji se od dinamičnih i energičnih tema
  - Glazba stvara kontrast iako je svijet igre vizualno steampunk, glazba unosi nostalgični digitalni ton, čime se ističe jedinstveni spoj stila.

## 8. Tehnički opis
- **Stroj igre**: 
  - Igra je izrađena u programskom jeziku Python, koristeći biblioteku PyGame za implementaciju 2D grafike, upravljanje događajima i prikaz animacija.
  - Korišten je vlastiti sustav prikaza Mode7, koji koristi transformaciju spriteova kako bi se simulirala 3D perspektiva unutar 2D prostora. Za zvukove i glazbu koristi se ugrađeni PyGameov audio modul s podrškom za .mp3 i .wav datoteke.
- **Platforme**: 
  - Primarna platforma je Windows, no igra se može pokrenuti i na ostalim operacijskim sustavima
  - Igra se pokreće kao desktop aplikacija i ne zahtijeva instalaciju (pokretanje putem .py skripte ili kompajlirani .exe pomoću PyInstaller-a).

- **Sustavski zahtjevi:**

  - **Minimalni:**
    - OS: Windows 7 / Linux / macOS
    - CPU: Dual-core 1.6 GHz
    - RAM: 2 GB
    - GPU: Integrirana grafika (OpenGL 2.0+)
    - Python: 3.10+
    - Ostalo: PyGame 2.5.0, stereo audio podrška

  - **Preporučeni:**
    - OS: Windows 10 / Linux / macOS Ventura
    - CPU: Quad-core 2.5 GHz
    - RAM: 4 GB ili više
    - GPU: Nvidia GTX 750/Amd Radeon R7 250
    - Python: 3.11 u virtualnom okruženju
    - Ostalo: `pip install -r requirements.txt`


## 9. Plan razvoja
- **Ključne točke**: Milestones i datumi.  
- **Pregled proračuna**: Troškovi softvera, hardvera i rada.  
- **Analiza rizika**: Potencijalni problemi i rješenja.

## 10. Marketing i monetizacija
- **Marketinška strategija**: Promocija igre.  
- **Strategija monetizacije**: Prihod (kupnje, oglasi...).

## 11. Dodaci
- **Reference**: Inspiracije za igru.  
- **Izvori i licence**: Korišteni materijali i licence.  
- **Rječnik**: Definicije pojmova.  
- **Dnevnik promjena**: Povijest promjena dokumenta.