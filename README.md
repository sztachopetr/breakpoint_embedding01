# Úvod do analýzy fúzních genů pomocí genomických transformerů

Vítám vás ve svém repozitáři! Tento projekt je mým **úplně prvním praktickým pokusem v oblasti bioinformatiky**. Vytvořil jsem ho jako samostatný úkol v rámci svého studia na **FBMI ČVUT**. 

Hlavním cílem pro mě bylo rozkoukat se v tomto fascinujícím oboru, naučit se pracovat s reálnými genetickými daty v Pythonu a vyzkoušet si základy práce s moderními genomickými AI modely. Celý projekt beru jako svou osobní učící se křivku a přípravu na budoucí, komplexnější úkoly (např. bakalářskou práci).

---

## 🧭 Jak jsem na začátku uvažoval? (Propojení biologie a IT)

Jako student informatiky a kybernetiky jsem musel nejprve proniknout do biologického základu:
1. **Biologický kontext (CML):** Vybral jsem si modelové onemocnění Chronická myeloidní leukémie. Dochází při něm k tomu, že se kousky chromozomů 9 a 22 nešťastně zlomí a spojí dohromady. Vznikne tak hybridní fúzní gen **BCR-ABL1**. Pro mě jako ajťáka to byl skvělý příklad „chyby v kódu“ (Merge Conflict), která buňce dává špatné instrukce k neustálému dělení. Místo tohoto kritického spojení se nazývá **breakpoint**.
2. **Informatické zpracování:** K DNA přistupuji jako k dlouhému textovému řetězci (`string` z písmen A, C, G, T). Abych porozuměl okolí breakpointu, vyzkoušel jsem model **Nucleotide Transformer (v2-500m)** od InstaDeep. Tento model funguje podobně jako jazykové modely (např. GPT), ale místo lidské řeči analyzuje sémantiku DNA. Výstupem jsou **embeddingy** (1280-dimenzionální vektory), u kterých pomocí **Cosine Similarity** zkoumám matematickou podobnost. Chtěl jsem zjistit, jak se mění „názor“ modelu na breakpoint, když mu postupně odkrývám větší či menší okolní kontext.

---

## 🛠️ Evoluce mého kódu: Moje učící se křivka

V repozitáři záměrně ponechávám obě verze svých Jupyter notebooků, protože věrně ukazují postup, jakým jsem se učil, dělal chyby a snažil se je opravovat.

### Fáze 1: První naivní pokus (Soubor `get_embeddings_ntv2.ipynb`)
* **Můj postup:** Vzal jsem sekvenci z okolí breakpointu a posílal do modelu výřezy o proměnlivé délce (od 200 bp do 4000 bp). 
* **Co jsem se naučil:** Zjistil jsem, že proměnlivá délka vstupu není ideální. Tokenizér modelu totiž řetězec pokaždé rozsekal trochu jinak a do dat se mi dostal technický šum, který tam z biologického hlediska nepatřil.
* **Výstup:** Data zatížená tímto šumem jsou uložena v souboru `analyzaBPembegging9379V2.csv`.

### Fáze 2: Snaha o nápravu a optimalizaci (Soubor `embeddingV04 (2).ipynb`)
* **Můj postup:** Abych odstranil šum z proměnlivé délky tokenů, zkusil jsem pokročilejší přístup – **Fixed-Context Windowing**. Velikost vstupního okna pro model jsem zafixoval na stabilních **8000 bp** (limit modelu).
* **Technické řešení:** Menší biologické výřezy vkládám doprostřed a zbytek kapacity doplňuji neutrálním paddingem (`'N'`). Pomocí **Attention Masky** (binární pole jedniček a nul) pak modelu explicitně říkám: *„Měj neustále stejný kontextový rozhled 8000 bp, ale ignoruj padding a soustřeď se jen na biologická data v daném poloměru.“* Pro mě to byl skvělý trénink práce s knihovnou PyTorch a správou GPU paměti.
* **Výstup:** Čistší data bez technického šumu jsou uložena v souboru `analyza_final_v2.csv`.

---

## 📊 Co jsem v datech zpozoroval?

Když jsem analyzoval výsledky z opraveného druhého programu (`analyza_final_v2.csv`), všiml jsem si velmi zajímavého jevu. Hodnoty sémantické podobnosti (Cosine Similarity) se s rostoucím poloměrem neměnily náhodně, ale vykazovaly **pravidelné vlnění (periodicitu) přibližně každých 600 bp**. 

Když jsem se snažil dohledat, co by to mohlo znamenat, zjistil jsem, že v biologii existuje periodické uspořádání chromatinu (DNA se v buňce namotává kolem bílkovinných jader – nukleozomů). Přijde mi fascinující, že AI model, který dostal na vstup čistě textový řetězec, dokázal v datech tuto strukturální pravidelnost zachytit. Pro mě jako začátečníka je to skvělé ověření, že kód generuje biologicky smysluplné výsledky.

---

## 🌱 Co plánuji dál?

Tento projekt splnil přesně to, co jsem od něj čekal – pomohl mi získat základní orientaci v bioinformatice. Rád bych na tyto první zkušenosti navázal v rámci své budoucí bakalářské práce, kde bych se chtěl pokusit o:
* Otestování této metody na datech od více různých pacientů, abych si ověřil, zda se zpozorovaná periodicita projevuje obecně.
* Podívat se hlouběji do vnitřních struktur modelu (tzv. *Attention Maps*) a pokusit se vizualizovat, na které konkrétní nukleotidy (písmena) se model nejvíce zaměřuje při analýze zlomových bodů.

---

## 💻 Použité technologie a knihovny
* **Jazyk:** Python 3.12
* **Knihovny:** PyTorch (s CUDA akcelerací), HuggingFace Transformers, Pandas, NumPy
* **Využitý model:** InstaDeep `nucleotide-transformer-v2-500m-multi-species`

*Tento projekt je mým prvním studentským pokusem na FBMI ČVUT a slouží výhradně pro mé vzdělávací účely a rozvoj v oboru.*
