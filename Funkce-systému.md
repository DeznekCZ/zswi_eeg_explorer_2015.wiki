# 3. Funkce systému

Práce s EEG daty získanými pomoci Brain Vision Recorder a Analyzer. Data jsou ve formátu tří souborů *.eeg ,obsahuje surová data, která jsou propojena s dvojicí dalších souborů *.vhdr (tzv. header) , který slouží pro základní údaje o měření. Dále soubor *.vmrk (tzv. marker soubor), který je nutný pro zobrazení signálu. Obsahuje tzv. Markery (doba kdy došlo ke stimulaci).  Přejmenování těchto souborů, editace dat (markerů, headerů), spojování eeg (datových) souborů popřípadě následné vykreslování těchto dat.

##  3.1 Funkce systému 1 

Přejmenování  jednotlivých souborů. Dle požadavků stanovených zadavatelem ve formátu : pohlaví_věk_datum . Tento 

formát by měl být dodržen ve všech souborech tzn. v headerových, markerových i datových souborech.

### 3.1.1 Popis a priorita

Přejmenování souborů dle požadavků zadavatele popřípadě dle zadání jednotlivého uživatele. Primární priorita.

### 3.1.2 Události a odpovědi

Reakce na dialogové okno (zadání specifického názvu) , nebo dodržení předdefinovaného názvu.

### 3.1.3 Funkční požadavky

Dodržení funkcionality data-setu tzn. přejmenování jednotlivých atributů v ostatních souborech (.vmrk, .eeg, .vhdr).

##  3.2 Funkce systému 2 

Spojení EEG datového souboru. Spojení se týká pouze „surových“ dat dostupných v *.eeg souboru . Nutné je načtení ostatních souborů určení markerů a ostatních atributů potřebných pro spojení.

### 3.2.1 Popis a priorita

Spojení jednotlivých měření(*.eeg souborů) do jednoho souboru.S vytvořením nového *.vhdr a *.vmrk souboru tak aby bylo možné pracovat se spojenými daty. Primární priorita.

### 3.2.2 Události a odpovědi

Spojení datové části dle zadáni domluvené se zadavatelem.(Stále se jedná)

### 3.2.3 Funkční požadavky

Příprava a spojení ostatních souborů tak aby se dalo pracovat s daty i v ostatních programech.

## 3.3 Funkce systému 3 

Vykreslení signálu z datového *.eeg souboru dle dostupných  *.vhdr *.vmrk souborů.

### 3.3.1 Popis a priorita

Vytvoření dialogového okna pro zobrazení signálu z daného souboru. Sekundární priorita.

### 3.3.2 Události a odpovědi

Zobrazení dat s možností ovládání pomocí GUI (posuny, scale, zobrazení markeru).

### 3.3.3 Funkční požadavky

Zobrazení dat dle dostupných *.vhdr *.vmrk souborů.