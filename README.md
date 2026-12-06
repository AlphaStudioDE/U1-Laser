# U1-Laser

Projekt ręcznie zakładanej głowicy laserowej do znakowania wydruków na drukarce Snapmaker U1. Wybraliśmy moduł Snapmaker IR 2 W / 1064 nm. Celem jest wykonanie czytelnego napisu na części pozostającej na stole drukarki. Kontrast zależy od filamentu. Udokumentowanym przykładem jest jasne oznaczenie na czarnym PETG. [Zdjęcia prób na PETG](https://forum.snapmaker.com/t/ir-on-blue-petg/37077)

**Stan projektu:** koncepcja integracji przed próbami sprzętowymi. Poniżej opisujemy plan prototypu. Pinout wiązki, zgodność elektryczna i zachowanie po awarii wymagają weryfikacji.

## Obsługa na drukarce

Własny firmware U1 ma bazować osie z głowicą drukującą, odłożyć ją do doku i ustawić wózek w pozycji wymiany. Operator ręcznie zakłada głowicę IR na własny adapter. W trybie znakowania U1 prowadzi głowicę po wyznaczonym polu i blokuje automatyczne dokowanie. Po zakończeniu lub anulowaniu pracy operator zdejmuje moduł przed powrotem do drukowania.

## Elektronika prototypu

| Funkcja | Ustalenie | Co wymaga sprawdzenia |
|---|---|---|
| Komunikacja | Adapter USB–CAN w tylnym porcie USB hosta U1. Planowany interfejs w Linuksie to SocketCAN z adapterem zgodnym z `gs_usb`. | Obsługa adaptera w używanym obrazie firmware’u i odpowiedź głowicy na identyfikację oraz odczyt stanu. |
| Zasilanie | Osobny zewnętrzny zasilacz. Moduł ma 2 W mocy optycznej i 40 W mocy elektrycznej. Wstępny dobór to 24 V DC / 3 A, **pod warunkiem potwierdzenia napięcia wejściowego głowicy IR**. | Potwierdzenie parametrów wejścia, pinów i polaryzacji konkretnej wiązki przed podaniem napięcia. |
| Synchronizacja mocy z ruchem | Kandydatem na źródło PWM jest linia wentylatora pokrywy przypisywana do pinu PA8. Oryginalny kontroler stosuje dla głowicy IR PWM 5 kHz. | Pomiar przebiegu na złączu U1, poziomów napięcia, polaryzacji i stanu podczas restartu. W trybie znakowania wyjście musi być sterowane wyłącznie przez moduł zsynchronizowany z ruchem. |
| Montaż i przewody | Własny adapter mechaniczny na wózku i odpinana wiązka głowicy. | Prześwit względem doków, prowadzenie przewodu i rzeczywisty zakres ruchu. |

Gniazdo pokrywy ma limit 24 V / 0,9 A (21,6 W), stąd wybór osobnego zasilacza. Rozważamy wykorzystanie tego gniazda wyłącznie jako źródła sygnału PWM. [Parametry portu pokrywy](https://forum.snapmaker.com/t/collection-thread-u1-top-cover-mod/40429) · [Opis pinów U1](https://github.com/Snapmaker-U1-Extended-Firmware/Snapmaker-U1-Research/blob/main/docs/PRINTER_PIN_DOCUMENTATION.md) · [Specyfikacja modułu IR](https://shop.snapmaker.com/products/snapmaker-1064nm-infrared-laser-module)

Kod Snapmakera 2.0 rozpoznaje model jako `MODULE_DEVICE_ID_LASER_RED_2W_2023`, obsługuje raporty stanu bezpieczeństwa i dobiera charakterystykę mocy do rewizji głowicy. Punktem odniesienia po stronie U1 jest kolejka ruchu Klippera, która pozwala zaplanować zmianę wyjścia według czasu wykonywania ruchu. [Sterownik głowicy w Snapmakerze 2.0](https://github.com/Snapmaker/Snapmaker2-Controller/blob/main/snapmaker/src/module/toolhead_laser.cpp) · [Obsługa PWM w Klipperze U1](https://github.com/Snapmaker/u1-klipper/blob/main/klippy/extras/pwm_tool.py)

## Pierwsze próby

1. **Mechanika:** z atrapą sprawdzić pełny cykl wymiany, obrys napisu, prześwit i anulowanie zadania.
2. **PWM:** przy odłączonej głowicy sprawdzić przebieg na obciążeniu zastępczym, w tym moment startu, zatrzymania i utraty komunikacji.
3. **CAN:** po potwierdzeniu zasilania i wiązki odczytać identyfikator oraz stan głowicy przy sprzętowo zablokowanej emisji.
4. **Warunki pracy:** przed próbą znakowania zweryfikować osłonę odpowiednią dla 1064 nm, odciąg i sprzętową blokadę emisji niezależną od U1. Osobny zasilacz może podtrzymać zasilanie głowicy po wyłączeniu drukarki. Otwarcie osłony lub utrata sterowania ma blokować emisję, a ponowne zamknięcie osłony wymaga świadomego wznowienia pracy.
