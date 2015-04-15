# Na naší aplikace můžeme otestovat následující případy.

## Vstupy

### 1) žádný vstup



### 2) chybný vstup

- nekompletní dataset

 - chybí headrový soubor
                     
 - chybí markerový soubor

 - chybí datový soubor

- špatný odkaz v headrovém souboru na ostatní soubory

### 3) neočekávaný vstup

- otevření neočekávaných formátů 

## Editace

### 1) chybná editace *.vmrk souborů

- zadání chybné velikosti datapointu
- zadání chybného názvu markeru
- vymazání názvu markeru

### 2) chybná editace *.vhdr souborů

- zadání chybného odkazu na jiné soubory (*.vmrk , *.eeg)
- zadání chybného formátu (záměna) datového souboru (*.eeg , *.avg)
- zadání chybné orientace dat
- zadání chybného počtu kanálů

## Ukládání

### 1) Název

- nedodržení standartního formátu
- prázdný název
- chybné údaje

# Testování

- Díky znalosti implementace můžeme otestovat a zachytit většinu bodů (viz tento dokument). Pro testování využijeme jednotkové (Junit) testy. Jako první budeme testovat hraniční případy užívání aplikace. Konstrukce testů musí být navržena tak, aby zmněna struktury balíků měla co nejmenší vliv na funkčnost testu.

- Pokrytí kódu testovacími případy. Pokrytí musí být takové abychom zaručili 100% funkcionalitu naší aplikace. Předpokládaná coverage fukncí by se měla pohybovat kolem 80%. Nepředpokládá se 100% coverage celé aplikace. Testování GUI není potřeba.

## 1) Nástroje pro testování

###  Junit 

 - Pomůcka pro testování jednotek v jazyce Java. Umí graficky i textově zobrazovat výsledky testů.
 - zavedení konvencí testování
  - pro každou testovanou třídu vytvoříme třídu testovací
  - pro každou veřejnou metodu vytvoříme testovací metodu
  - pro důležité soukromé metody vytvoříme testovací metodu
 - budeme testovat chování správných i chybných kroků
  - správně chování --> testovací metoda
  - chybné chování  --> testovací metoda failed

# Alfa a beta testování

- alfa testy proběhnou na pracovištích vývojářů
- beta testy proběhnou u zadavatele kvůli zachycení defektů před nasazením finální verze
