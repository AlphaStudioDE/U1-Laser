# U1-Laser

Projekt ręcznie zakładanej głowicy laserowej do znakowania wydruków na drukarce Snapmaker U1. Wybraliśmy moduł Snapmaker IR 2 W / 1064 nm. Celem jest wykonanie czytelnego napisu na części pozostającej na stole drukarki. Kontrast zależy od filamentu. Udokumentowanym przykładem jest jasne oznaczenie na czarnym PETG. [Zdjęcia prób na PETG](https://forum.snapmaker.com/t/ir-on-blue-petg/37077)

**Stan projektu:** koncepcja integracji przed próbami sprzętowymi. Poniżej opisujemy plan prototypu. Pinout wiązki, zgodność elektryczna i zachowanie po awarii wymagają weryfikacji.

## Obsługa na drukarce

Własny firmware U1 ma bazować osie z głowicą drukującą, odłożyć ją do doku i ustawić wózek w pozycji wymiany. Operator ręcznie zakłada głowicę IR na własny adapter. W trybie znakowania U1 prowadzi głowicę po wyznaczonym polu i blokuje automatyczne dokowanie. Po zakończeniu lub anulowaniu pracy operator zdejmuje moduł przed powrotem do drukowania.

## Pole grawerowania

Granice podane przez autora projektu dotyczą położenia środka plamki lasera na stole. Przód oznacza stronę drzwiczek, przy której stoi operator.

| Krawędź stołu | Margines do pola grawerowania |
|---|---|
| Przednia (drzwiczki) | 0 mm — grawerowanie może zaczynać się na krawędzi stołu |
| Lewa i prawa | Po 10 mm od każdej krawędzi do środka stołu |
| Tylna | 20 mm od tylnej krawędzi w stronę drzwiczek |

Przyjmując lewy przedni narożnik stołu za początek lokalnego układu, mierzymy X w prawo, a Y w głąb drukarki. Dla stołu o szerokości W i głębokości D (w mm) pole obejmuje `10 ≤ X ≤ W − 10` i `0 ≤ Y ≤ D − 20`. Przy przeliczeniu tych granic na pozycję wózka trzeba uwzględnić położenie stołu w układzie maszyny oraz przesunięcie plamki wynikające z mocowania głowicy.

## Elektronika prototypu

| Funkcja | Ustalenie | Co wymaga sprawdzenia |
|---|---|---|
| Komunikacja | Adapter USB–CAN w tylnym porcie USB hosta U1. Planowany interfejs w Linuksie to SocketCAN z adapterem zgodnym z `gs_usb`. | Obsługa adaptera w używanym obrazie firmware’u i odpowiedź głowicy na identyfikację oraz odczyt stanu. |
| Zasilanie | Osobny zewnętrzny zasilacz. Moduł ma 2 W mocy optycznej i 40 W mocy elektrycznej. Wstępny dobór to 24 V DC / 3 A, **pod warunkiem potwierdzenia napięcia wejściowego głowicy IR**. | Potwierdzenie parametrów wejścia, pinów i polaryzacji konkretnej wiązki przed podaniem napięcia. |
| Synchronizacja mocy z ruchem | Kandydatem na źródło PWM jest linia wentylatora pokrywy przypisywana do pinu PA8. Oryginalny kontroler stosuje dla głowicy IR PWM 5 kHz. | Pomiar przebiegu na złączu U1, poziomów napięcia, polaryzacji i stanu podczas restartu. W trybie znakowania wyjście musi być sterowane wyłącznie przez moduł zsynchronizowany z ruchem. |
| Montaż i przewody | Własny adapter mechaniczny na wózku i odpinana wiązka głowicy. | Zmierzyć przesunięcie plamki względem punktu odniesienia wózka i sprawdzić prowadzenie wiązki w całym polu grawerowania. |

Gniazdo pokrywy ma limit 24 V / 0,9 A (21,6 W), stąd wybór osobnego zasilacza. Rozważamy wykorzystanie tego gniazda wyłącznie jako źródła sygnału PWM. [Parametry portu pokrywy](https://forum.snapmaker.com/t/collection-thread-u1-top-cover-mod/40429) · [Opis pinów U1](https://github.com/Snapmaker-U1-Extended-Firmware/Snapmaker-U1-Research/blob/main/docs/PRINTER_PIN_DOCUMENTATION.md) · [Specyfikacja modułu IR](https://shop.snapmaker.com/products/snapmaker-1064nm-infrared-laser-module)

Kod Snapmakera 2.0 rozpoznaje model jako `MODULE_DEVICE_ID_LASER_RED_2W_2023`, obsługuje raporty stanu bezpieczeństwa i dobiera charakterystykę mocy do rewizji głowicy. Punktem odniesienia po stronie U1 jest kolejka ruchu Klippera, która pozwala zaplanować zmianę wyjścia według czasu wykonywania ruchu. [Sterownik głowicy w Snapmakerze 2.0](https://github.com/Snapmaker/Snapmaker2-Controller/blob/main/snapmaker/src/module/toolhead_laser.cpp) · [Obsługa PWM w Klipperze U1](https://github.com/Snapmaker/u1-klipper/blob/main/klippy/extras/pwm_tool.py)

## Przewód i pinout głowicy

Do prototypu wybraliśmy 8-stykowy **Toolhead Cable for Snapmaker 2.0**. Producent oferuje warianty A250T/A250/F250 i A350T/A350/F350. Długość przewodu dobieramy do trasy w U1. [Przewód w sklepie Snapmaker EU](https://eu.snapmaker.com/products/toolhead-cable-for-snapmaker-2-0)

Numeracja poniżej pochodzi ze społecznościowego rysunku przewodu Snapmaker 2.0. **Strona widoku pozostaje niepotwierdzona.** Patrząc na wtyczkę od strony styków i od strony żył, otrzymuje się lustrzane układy. Przed przypisaniem numerów do gniazda IR trzeba ustalić położenie klucza i stronę widoku. [Rysunek przewodu 8-pin](https://us1.discourse-cdn.com/flex022/uploads/snapmaker/original/2X/3/3f5f8ae5bd7fa168c383a4ba7d3a0e606cb13a0b.png) · [Opis portu na forum](https://forum.snapmaker.com/t/cables-available-somewhere-pin-layout/8829/8)

| Pin wg rysunku | Sygnał portu 2.0 | Interpretacja dla projektu |
|---|---|---|
| 1 | DGND / NC | Funkcja w głowicy IR nieustalona. |
| 2 | GND | Masa zasilania. |
| 3 | CAN-L | Linia magistrali CAN. |
| 4 | CAN-H | Linia magistrali CAN. |
| 5 | DIR | Funkcja w głowicy IR nieustalona. |
| 6 | STEP | W trybie lasera kontroler wykorzystuje tę linię do sterowania mocą przez PWM. |
| 7 | +24 V | Zasilanie portu narzędziowego Snapmaker 2.0. |
| 8 | ENABLE / EN | Funkcja w głowicy IR nieustalona. Sama nazwa portu nie potwierdza funkcji blokady emisji. |

### Zasilacz i pomiary przed podłączeniem

Do projektu przyjęliśmy wstępnie **zewnętrzny stabilizowany zasilacz 24 V DC / 3 A (72 W)**. Producent podaje 40 W mocy elektrycznej głowicy, co przy 24 V odpowiada ok. 1,67 A. Wartość 24 V wynika z dokumentacji platformy 2.0. Napięcie znamionowe konkretnej rewizji IR wymaga potwierdzenia na etykiecie lub w dokumentacji modułu. [Specyfikacja głowicy IR](https://shop.snapmaker.com/products/snapmaker-1064nm-infrared-laser-module) · [Dokumentacja zasilania i sygnałów Snapmaker 2.0](https://github.com/Snapmaker/Snapmaker2-Controller/blob/main/docs/Hardware-Link.md)

1. **Odłączony przewód.** Pomiarem ciągłości odwzorować styki obu końców i zapisać orientację klucza dla każdego widoku. Ciągłość potwierdza przebieg żyły. Do przypisania jej funkcji potrzebny jest również zweryfikowany punkt odniesienia po stronie fabrycznego portu.
2. **Zasilanie.** Przed wpięciem głowicy zmierzyć napięcie i polaryzację na końcu gotowej wiązki. Kolor żyły nie wystarcza do identyfikacji plusa i masy.
3. **PWM.** Porównać przebieg oryginalnego kontrolera dla IR z przebiegiem PA8 na U1. Na odłączonej głowicy sprawdzić częstotliwość, poziomy napięcia, polaryzację oraz stan wyjścia przy starcie, resecie i utracie sterowania. Zgodność elektryczna obu stron pozostaje do potwierdzenia.

## Pierwsze próby

1. **Mechanika:** z atrapą sprawdzić pełny cykl wymiany, obrys napisu, prześwit i anulowanie zadania.
2. **PWM:** przy odłączonej głowicy sprawdzić przebieg na obciążeniu zastępczym, w tym moment startu, zatrzymania i utraty komunikacji.
3. **CAN:** po potwierdzeniu zasilania i wiązki odczytać identyfikator oraz stan głowicy przy sprzętowo zablokowanej emisji.
4. **Warunki pracy:** przed próbą znakowania zweryfikować osłonę odpowiednią dla 1064 nm, odciąg i sprzętową blokadę emisji niezależną od U1. Osobny zasilacz może podtrzymać zasilanie głowicy po wyłączeniu drukarki. Otwarcie osłony lub utrata sterowania ma blokować emisję, a ponowne zamknięcie osłony wymaga świadomego wznowienia pracy.
