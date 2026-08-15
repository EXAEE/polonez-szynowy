# Polonez Szynowo-Drogowy z autozmianą trybu

Dokument eksploracyjny. Cel: sprawdzić, jak daleko da się pociągnąć ideę pojazdu, który sam przełącza się między kołami drogowymi a szynowymi przy wjeździe/zjeździe z torów, oraz jakie są realne limity prędkości i ekonomii.

---

## 1. Mechanizm autozmiany trybu

### Najbardziej realna architektura

**Hi-rail style (najczęściej stosowana w świecie rzeczywistym):**
- Pojazd ma normalne koła drogowe jako podstawowe.
- Dodatkowe zestawy kół szynowych (przód + tył) są opuszczane i podnoszone.
- Gdy koła szynowe są opuszczone – one prowadzą i częściowo lub w pełni przenoszą ciężar na torze.
- Koła drogowe mogą pozostać lekko uniesione lub toczyć się luzem (zależnie od konstrukcji).

**Sekwencja autozmiany (propozycja):**

1. Pojazd podjeżdża do specjalnego stanowiska / rozjazdu wejściowego.
2. Czujniki (wizyjne + indukcyjne + GPS/RTK) potwierdzają pozycję nad torem.
3. System blokuje kierownicę / ustawia koła prosto.
4. Siłowniki opuszczają osie szynowe.
5. Ciężar przechodzi na koła szynowe (kontrola nacisku).
6. Potwierdzenie zablokowania pozycji szynowej → jazda po torze dozwolona.
7. Zjazd z toru = sekwencja odwrotna.

### Co jest trudne

- Precyzyjne naprowadzenie na tor (centymetry)
- Synchronizacja opuszczania przód/tył
- Przeniesienie masy bez uderzeń i bez przeciążenia łożysk
- Blokady mechaniczne (nie wolno polegać tylko na siłownikach)
- Uszkodzenie toru lub pojazdu przy błędnej sekwencji
- Homologacja i odpowiedzialność przy wjeździe na czynne tory

Automatyczna zmiana „w biegu” (bez zatrzymania) jest znacznie trudniejsza i na razie nie jest rekomendowana. Bezpieczny wariant: **zatrzymaj się → zmień tryb → jedź**.

---

## 2. Teoretyczna największa bezpieczna prędkość

### Na torze (tryb szynowy)

Czynniki limitujące:
- Profil kół i stan toru
- Sztywność ramy i zawieszenia
- Środek ciężkości
- Prowadzenie w łukach (siła odśrodkowa)
- Jakość łożysk i osi
- Hamowanie

**Szacunki dla lekkiego pojazdu typu Polonez Szynowy (1–2 tony, DIY/semi-pro):**

| Warunki                        | Bezpieczna prędkość orientacyjna |
|--------------------------------|----------------------------------|
| Bocznica / tor słabej jakości  | 20–40 km/h                      |
| Dobry tor, prosta geometria    | 60–80 km/h                      |
| Bardzo dobry tor + dopracowane prowadzenie i zawieszenie | 90–110 km/h (górny teoretyczny limit amatorski/semi-pro) |
| Powyżej 120 km/h               | Wymaga już poważnej inżynierii kolejowej, nie garażowej |

Dla porównania: profesjonalne lekkie drezyny i pojazdy hi-rail rzadko przekraczają 80–100 km/h na torze, a większość pracuje znacznie wolniej.

### Na drodze (tryb drogowy)

Ograniczeniem jest głównie:
- masa dodatkowego układu szynowego (siłowniki, osie, koła),
- punkt ciężkości,
- homologacja.

Realistycznie: 80–120 km/h w zależności od udanego zintegrowania masy i zawieszenia. Nie będzie to sportowe auto.

---

## 3. Ekonomia całościowa podróży

### Założenia uproszczone do porównań

- Masa pojazdu z pasażerami: ~1800–2200 kg
- Zużycie energii w trybie szynowym: wyraźnie niższe dzięki małym oporom toczenia (szacunek 8–15 kWh/100 km przy umiarkowanej prędkości)
- Zużycie w trybie drogowym: 18–28 kWh/100 km (typowy lekki EV + dodatkowa masa)
- Koszt energii: przyjmujemy orientacyjnie 0,7–1,2 zł/kWh (zależnie od ładowania)

### Między miastowe (np. 200–400 km)

**Teoretyczna zaleta szyn:** niższe zużycie energii i płynniejsza jazda.  
**Rzeczywista bariera:** dostęp do torów. Bez specjalnych korytarzy / bocznic / uzgodnień nie wjedziesz na linię międzymiastową.

W praktce ekonomia między miastowa takiego pojazdu będzie gorsza niż zwykłego EV albo pociągu, bo:
- tracisz czas na procedurę zmiany trybu,
- nie masz gwarancji wolnej drogi po torach,
- infrastruktura wejścia/zejścia praktycznie nie istnieje dla prywatnych pojazdów.

### Między krajowe (500–1500 km)

Jeszcze trudniej. Różne zarządcy infrastruktury, różne przepisy, różne skrajnie, systemy zabezpieczenia ruchu.  
Pojazd dwusystemowy musiałby być traktowany jak bardzo specjalny tabor – nie jak samochód.

Ekonomia: niekorzystna względem pociągu i samolotu low-cost przy obecnym stanie infrastruktury i prawa.

### Międzykontynentalne

W obecnym i dającym się przewidzieć świecie – **nie realne** jako samodzielna podróż „wsiadłem i jadę”.  
Jedyna teoretyczna ścieżka to model „piggyback” (pojazd wjeżdża na platformę kolejową/morską/promową) albo całkowicie osobne, dedykowane korytarze przyszłości (Hyperloop-style / osobne torowiska), których nie ma.

Czysto energetycznie szyny wygrywają na długich dystansach, ale problemem nie jest fizyka toczenia, tylko dostęp, prawo, bezpieczeństwo ruchu i infrastruktura.

---

## 4. Wnioski twarde

| Aspekt                    | Ocena                                      |
|---------------------------|--------------------------------------------|
| Mechanizm autozmiany      | Da się zrobić (hi-rail + sekwencja), ale skomplikowany i wymaga precyzji |
| Bezpieczna prędkość torowa| Realnie 40–80 km/h, teoretycznie do ~100–110 km/h przy bardzo dobrym wykonaniu |
| Ekonomia między miastowa  | Słaba bez dedykowanej infrastruktury wejścia na tory |
| Ekonomia międzynarodowa   | Bardzo słaba (prawo + dostęp)              |
| Ekonomia międzykontynentalna | Nie realna w modelu „sam jadę”         |
| Sens projektu             | Największy jako drezyna / pojazd serwisowy / rekreacyjny / eksperymentalny na zamkniętych torach i bocznicach |

---

## 5. Rekomendacja dla linii Polonez

1. Najpierw dopracować **czystą drezynę szynową** (już rozpoczętą).
2. Dopiero potem eksperymentować z opuszczanymi kołami szynowymi na bazie drogowej (hi-rail).
3. Automatyczną zmianę trybu traktować jako osobny, trudny podprojekt mechaniczny + sensoryczny.
4. Nie budować narracji o międzykontynentalnych podróżach – to wykracza poza realia fizyczne, prawne i infrastrukturalne.

Projekt pozostaje ciekawy jako eksperyment z pogranicza motoryzacji i kolei, pod warunkiem zachowania uczciwości co do limitów.
