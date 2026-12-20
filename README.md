# Diagnostyka S.A. (GPW: DIAG): wycena DCF

**[Raport online (GitHub Pages)](https://michalrutkowski-analizy.github.io/michalanalizaspolkidiagnostyka/)** · [Model w Google Sheets]([WKLEJ_LINK_DO_GOOGLE_SHEETS]) · [Pobierz Excel (.xlsx)](Model_DCF_Diagnostyka_Pro_v3.xlsx) · [LinkedIn](https://www.linkedin.com/in/michalrutkowski1)

Moja wycena Diagnostyki metodą DCF (FCFF), na danych za 2023–2025 i raportach z 2026 r.

- **Strona** to czytelny raport z moją wyceną w scenariuszu bazowym.
- **Excel / Google Sheets** to pełny model do edycji. Ma 3 scenariusze, założenia zmieniane rok po roku i przełącznik dyskontowania Mid-Year.

## Rekomendacja: TRZYMAJ

Scenariusz bazowy to moja jedyna, oficjalna wycena. Cena docelowa 12M wynosi **146,24 PLN**, czyli +2,0% wobec kursu 143,40 PLN (z dywidendą +5,0%).

| Scenariusz bazowy (koniec okresu) | Wartość dziś (PLN) | Cena docelowa 12M (PLN) | vs kurs |
|---|---:|---:|---:|
| Gordon (g = 2,5%) | 132,12 | 141,34 | −1,4% |
| Exit Multiple (8,5x EV/EBITDA) | 141,00 | 151,13 | +5,4% |
| **DCF łączony 50/50** | **136,56** | **146,24** | **+2,0%** |

**Profil ryzyka i potencjału (12M TP).** Scenariusze skrajne traktuję tylko jako kontekst ryzyka:

| Pesymistyczny | **Bazowy (TRZYMAJ)** | Optymistyczny |
|---:|---:|---:|
| 89,06 PLN (−37,9%) | **146,24 PLN (+2,0%)** | 222,10 PLN (+54,9%) |

Stosunek potencjału do ryzyka (Bull / Bear): 1,45x.

## Skąd te założenia

- **Wzrost 8% r/r.** Tempo powyżej 23% z lat 2024–2025 napędzały przejęcia i inflacyjne podwyżki cen, więc nie da się go utrzymać. Dalej wzrost wspiera starzenie się społeczeństwa i rosnąca liczba badań na pacjenta.
- **Marża EBITDA 23%, CapEx 7,5%, ΔNWC 6%.** Inwestycje w sprzęt i laboratoria idą w CapEx. Presja płacowa trzyma marżę poniżej poziomów z lat 2024–2025, ale nie zakładam jej głębokiego spadku.
- **g = 2,5%, Exit 8,5x (dziś ~10,1x).** Spółka nie planuje ekspansji zagranicznej, a polski rynek z czasem będzie dojrzewał. Gordon implikuje 7,9x EV/EBITDA, a Exit implikuje g 2,9%, więc obie metody dobrze się sprawdzają nawzajem.

## Co jest w modelu (5 zakładek)

1. **Dashboard:** główne liczby, porównanie metod i rekomendacja.
2. **Założenia i WACC:** CAPM, struktura kapitału, 3 scenariusze edytowalne rok po roku i przełącznik Mid-Year.
3. **FCFF:** prognoza 2026P–2030P, wartość rezydualna dwiema metodami, przejście z EV na kapitał własny (dług netto i NCI), cena docelowa 12M i ROIC.
4. **Porównawcza:** moduł Comps przygotowany do wyceny łączonej 50/50 z DCF.
5. **Wrażliwość:** siatki 5×5: WACC × g oraz WACC × EV/EBITDA.

Strona liczy scenariusz bazowy tym samym algorytmem co arkusz, w czystym JavaScripcie, więc wyniki są identyczne. Wykresy korzystają z Chart.js ładowanego z CDN. Nic nie trzeba budować: wystarczy otworzyć `index.html`.

---

*Projekt edukacyjny, część mojego portfolio. Nie stanowi rekomendacji inwestycyjnej.*
