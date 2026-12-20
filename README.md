# Diagnostyka: analiza spółki (GPW: DIA)

**[Raport online (GitHub Pages)](https://michalrutkowski-analizy.github.io/michalanalizaspolkidiagnostyka/)** · [Pobierz Excel (.xlsx)](DCFdiagnostyka.xlsx) · [LinkedIn](https://www.linkedin.com/in/michalrutkowski1)

Moja wycena Diagnostyki metodą DCF (FCFF), stan na grudzień 2026 r. Uwzględnia raport za H1 2026 i konferencję wynikową za Q3 2026 (27.11.2026), m.in. MSSF 16, sytuację w NFZ i rozwój aplikacji D+.

- **Strona** to zwięzły raport z moją wyceną w scenariuszu bazowym.
- **Excel** to pełny model do edycji. Ma 3 scenariusze, założenia zmieniane rok po roku i przełącznik dyskontowania Mid-Year.

Rok 0 to szacunek 2026E (na bazie 9M 2026), a prognoza obejmuje 2027P–2031P. Wartość dziś liczę na grudzień 2026, a cenę docelową 12M na grudzień 2027.

## Rekomendacja: TRZYMAJ

Scenariusz bazowy to moja jedyna, oficjalna wycena. Cena docelowa 12M wynosi **155,74 PLN**, czyli +8,6% wobec kursu 143,40 PLN (z dywidendą 4,40 PLN: +11,7%). Progi: KUPUJ od +15%, SPRZEDAJ od −5%.

| Scenariusz bazowy (koniec okresu) | Wartość dziś (PLN) | Cena docelowa 12M (PLN) | vs kurs |
|---|---:|---:|---:|
| Gordon (g = 2,5%) | 135,48 | 145,05 | +1,2% |
| Exit Multiple (8,5x EV/EBITDA) | 154,87 | 166,44 | +16,1% |
| **DCF łączony 50/50** | **145,18** | **155,74** | **+8,6%** |

WACC 9,32% (Ke 10,31%, Kd(1−T) 5,43%, wagi na długu brutto 79,7% / 20,3%). Średni ROIC 2027P–2031P: 21,8% (2026E: 17,3%). EV z DCF: 6 135,3 mln PLN, czyli 9,1x EV/EBITDA 2027P. W trybie Mid-Year (w Excelu) wycena wynosi 150,09 PLN dziś i 161,17 PLN w horyzoncie 12M.

**Profil ryzyka i potencjału (12M TP).** Scenariusze skrajne traktuję tylko jako kontekst ryzyka:

| Pesymistyczny | **Bazowy (TRZYMAJ)** | Optymistyczny |
|---:|---:|---:|
| 96,82 PLN (−32,5%) | **155,74 PLN (+8,6%)** | 231,45 PLN (+61,4%) |

Stosunek potencjału do ryzyka (Bull / Bear): 1,89x.

## Skąd te założenia

- **Wzrost 8% r/r.** W Q3 2026 przychody urosły o 11% r/r przy wolumenie badań +2,5%, więc większość wzrostu robi dziś cena. Pacjenci przechodzą z NFZ do sektora prywatnego (B2C +13,6% vs B2B +9,5%). Nie modeluję nieogłoszonych przejęć.
- **Marża EBITDA 23%.** W Q3 2026 marża spadła do ok. 22,4% przez podwyżki płac. Zarząd widzi dno, ale nie zakładam powrotu do 25,6% z 2024 r.
- **CapEx z odtworzeniem leasingu (MSSF 16) = D&A = 8,5% przychodów.** W H1 2026 CapEx i spłata leasingu wyniosły razem 10,2% przychodów. Przejściowe inwestycje w laboratoria (Gliwice, Trójmiasto) i prywatną chmurę/AI (częściowo pokryte dotacją 51 mln PLN z programu STEP) mogą okresowo podbić nakłady w latach 2027–2028. W bazowym modelu przyjmuję jednak uśredniony w cyklu 5-letnim całkowity CapEx na poziomie 8,5% (= D&A). Test górki CapEx w wybranych latach można zrobić w arkuszu Excel.
- **ΔNWC 6%, CIT 19%.** Należności wzrosły w Q3 do 365 mln PLN (zatory w NFZ, KSeF).
- **g = 2,5%, Exit 8,5x (dziś 9,8x EV/EBITDA 2026E).** Cała działalność jest w Polsce i nie ma planów ekspansji zagranicznej. Gordon implikuje 7,4x EV/EBITDA, a Exit implikuje g 3,35%.
- **Bilans 2026/Q3.** Dług netto 1 206 mln PLN (1,99x EBITDA, refinansowanie w 2027 r.), NCI 28,6 mln PLN.

## Co jest w modelu (5 zakładek)

1. **Dashboard:** główne liczby, porównanie metod i rekomendacja.
2. **Założenia i WACC:** CAPM, struktura kapitału na długu brutto, 3 scenariusze edytowalne rok po roku i przełącznik Mid-Year.
3. **FCFF:** model 2024A–2031P, wartość rezydualna dwiema metodami, przejście z EV na kapitał własny (dług netto i NCI), cena docelowa 12M i ROIC.
4. **Porównawcza:** opcjonalny moduł Comps przygotowany do wyceny łączonej z DCF (dziś nieaktywny, czyli 100% DCF).
5. **Wrażliwość:** siatki 5×5: WACC × g oraz WACC × EV/EBITDA.

Strona liczy scenariusz bazowy tym samym algorytmem co arkusz, w czystym JavaScripcie, więc wyniki są identyczne. Wykresy korzystają z Chart.js ładowanego z CDN. Nic nie trzeba budować: wystarczy otworzyć `index.html`.

---

*Projekt edukacyjny, część mojego portfolio. Nie stanowi rekomendacji inwestycyjnej.*
