# Dziennik eksperymentów

## 01 Wpis: DummyClassifier — najczęstsza klasa

* Data:26.11.2026
* Zadanie: 2
* Poziom (A, B albo C): A
* Cel albo hipoteza: Ustalenie, jaki wynik można osiągnąć, przypisując każdemu zdjęciu najczęstszą klasę ze zbioru treningowego.
* Reprezentacja i preprocessing: Model ustala regułę predykcji na podstawie etykiet `y_train`. Wartości pikseli nie wpływają na predykcje.
* Model i hiperparametry: `DummyClassifier(strategy="most_frequent", random_state=42)`.
* Co jest zamrożone, a co trenowane: Podział danych z Zadania 1 jest zamrożony. Podczas `fit()` model ustala najczęstszą klasę wyłącznie na train.
* Sposób wyboru hiperparametrów (na validation albo walidacją krzyżową w obrębie train): Strategię `most_frequent` przyjęto jako regułę baseline’u. W notebooku nie przeprowadzono strojenia.
* Seed: 42
* Wynik na validation (metryka główna i pomocnicze): macro-F1 = 0,332991, accuracy = 49,92%, precision klasy `positive` = 49,92%, recall klasy `positive` = 100,00%.
* Koszt (czas, sprzęt, pamięć): `fit()` trwał 0,004779 s. CPU Intel Core i9-14900KF, 63,8 GiB dostępnej pamięci RAM.
* Pliki z wynikami w `results/`: Tak.
* Commit: Commit oznaczony tagiem task-2.
* Wnioski: Model zawsze przewidywał `positive`. Trafił wszystkie 4219 przykładów pozytywnych i pomylił wszystkie 4232 przykłady negatywne. Pokazuje to, dlaczego przy porównywaniu modeli warto uwzględnić macro-F1 obok accuracy.

## 02 Wpis: Regresja logistyczna na pikselach RTG 64 × 64

* Data: 26.11.2026
* Zadanie: 2
* Poziom (A, B albo C): A
* Cel albo hipoteza: Sprawdzenie, czy prosta reprezentacja pikselowa pozwala regresji logistycznej uzyskać wyższe macro-F1 niż `DummyClassifier` na tym samym zbiorze walidacyjnym.
* Reprezentacja i preprocessing: Zdjęcia zamieniono na skalę szarości, zmniejszono do 64 × 64 metodą interpolacji biliniowej, podzielono jasność pikseli przez 255 i spłaszczono każde zdjęcie do wektora 4096 cech. Reprezentacja zachowuje ogólny układ jasności i ogranicza koszt obliczeń. `StandardScaler` standaryzuje każdą cechę na podstawie statystyk z train.
* Model i hiperparametry: `Pipeline` z `StandardScaler()` i `LogisticRegression(C=1.0, solver="lbfgs", max_iter=5000, random_state=42)`. Optymalizator wykonał 1473 iteracje.
* Co jest zamrożone, a co trenowane: Podział danych z Zadania 1 jest zamrożony. `Pipeline.fit(X_train, y_train)` dopasowuje scaler i klasyfikator wyłącznie na train. Podczas `predict(X_val)` scaler używa zapisanych statystyk z train. Final test nie był używany.
* Sposób wyboru hiperparametrów: W notebooku uruchomiono jedną konfigurację. Nie przeprowadzono przeszukiwania hiperparametrów ani walidacji krzyżowej.
* Seed: 42, przekazany jako `random_state`.
* Wynik na validation (8451 zdjęć): macro-F1 = 0,670495, accuracy = 68,89%, precision klasy `positive` = 62,76%, recall klasy `positive` = 92,68%.
* Koszt (czas, sprzęt, pamięć): Dopasowanie całego `Pipeline` trwało 67.68 s. Odczyt zdjęć i przygotowanie cech oraz etykiet dla train i validation zajęły osobno 325,5 s. CPU Intel Core i9-14900KF, 63,8 GiB dostępnej pamięci RAM. Szczytowego użycia RAM nie mierzono.
* Pliki z wynikami w `results/`: Tak.
* Commit: Commit oznaczony tagiem task-2
* Wnioski: Regresja logistyczna podniosła macro-F1 z 0,3330 do 0,6705. Poprawnie rozpoznała 3910 z 4219 zdjęć pozytywnych i 1912 z 4232 negatywnych. Najczęstszą pomyłką było przypisanie klasy `positive` zdjęciu oznaczonemu jako `negative` (2320 przypadków).     Ponieważ źródło zdjęcia jest powiązane z etykietą, część wyniku może wynikać z cech charakterystycznych dla poszczególnych kolekcji.
* Analiza błędów:
Przeanalizowano pięć błędnych predykcji na zbiorze walidacyjnym: trzy fałszywie pozytywne i dwie fałszywie negatywne.
  1. **RSNA (`negative` → `positive`).** Ciemne marginesy i jasny obszar u dołu mogły wpłynąć na predykcję, ponieważ model wykorzystuje piksele z całego kadru.
  2. **RSNA (`negative` → `positive`).** Jasna dolna część zajmuje więcej miejsca niż na pierwszym zdjęciu. Różnice w kadrowaniu mogły sprawić, że piksele o tych samych współrzędnych odpowiadały innym obszarom obrazu.
  3. **RSNA (`negative` → `positive`).** Niski kontrast utrudnia odróżnienie zarysów struktur. W obrazie 64 × 64 model mógł w większym stopniu opierać się na ogólnym rozkładzie jasności.
  4. **BIMCV (`positive` → `negative`).** W obrazie wejściowym widać ogólny zarys pól płucnych. Zmniejszenie rozdzielczości mogło zatrzeć drobne wzorce, które pomogłyby odróżnić klasy.
  5. **Stony Brook (`positive` → `negative`).** Kadr i rozkład jasności różnią się od pozostałych zdjęć. Jasny obszar u dołu oraz słabo widoczne zarysy pól płucnych mogły wpłynąć na wynik modelu opartego na stałych pozycjach pikseli.

  Wszystkie trzy pokazane błędy fałszywie pozytywne pochodzą z RSNA. W tak małej próbce trudno ustalić, czy większe znaczenie miały cechy poszczególnych zdjęć, czy cechy wspólne dla tego źródła.
* Porównanie według źródła: Oba modele oceniono na tych samych zdjęciach w obrębie każdej kolekcji walidacyjnej. Regresja logistyczna uzyskała wyższe macro-F1 niż `DummyClassifier` we wszystkich trzech kolekcjach z obiema klasami: `actmed` (0,1604 wobec 0,0606), `bimcv` (0,5046 wobec 0,4803) i `cohen` (0,4157 wobec 0,1652). Wynik dla `actmed` należy interpretować ostrożnie, ponieważ obejmuje tylko dwa zdjęcia pozytywne. Dla kolekcji z jedną klasą raportowano odsetek poprawnych predykcji dla tej klasy.

## 03 Wpis: Zamrożony ResNet-50 i regresja logistyczna

* Data: 19.12.2026
* Zadanie: 3
* Poziom (A, B albo C): B
* Cel albo hipoteza: Sprawdzenie, czy cechy z zamrożonego ResNet-50 pozwalają regresji logistycznej uzyskać wyższe macro-F1 niż reprezentacja pikselowa 64 × 64 z Zadania 2.
* Model pretrained: Użyto konwolucyjnego encodera ResNet-50 V1.5 z wagami `ResNet50_Weights.IMAGENET1K_V2`. Celem pretrainingu była nadzorowana klasyfikacja obrazów ImageNet-1K do 1000 kategorii. Dokumentacja TorchVision nie podaje odrębnej licencji dla tego checkpointu. [Dokumentacja wag](https://docs.pytorch.org/vision/stable/models/generated/torchvision.models.resnet50.html)
* Reprezentacja i preprocessing: Zdjęcia konwertowano do RGB, skalowano krótszy bok do 232 pikseli i wycinano centralny kadr 224 × 224. Piksele przeskalowano do przedziału [0, 1] i znormalizowano według stałych ImageNet. Warstwę `fc` zastąpiono przez `Identity()`, uzyskując wektor 2048 cech po globalnym uśrednieniu map cech. Rozmiar 224 × 224 wynika z transformacji użytej w eksperymencie. Dokumentacja wag nie określa maksymalnego rozmiaru wejścia architektury.
* Model i hiperparametry: `Pipeline` z `StandardScaler()` i `LogisticRegression(C=1.0, solver="lbfgs", max_iter=5000, random_state=42)`.
* Co jest zamrożone, a co trenowane: Wagi encodera i statystyki BatchNorm pozostały zamrożone. Encoder pracował w trybie `eval()`. Statystyki `StandardScaler` oraz współczynniki i wyraz wolny regresji logistycznej dopasowano wyłącznie na train.
* Sposób wyboru hiperparametrów: Uruchomiono jedną konfigurację, z tymi samymi hiperparametrami regresji logistycznej co w baseline. Validation posłużył do oceny.
* Seed: 42, przekazany jako `random_state` regresji logistycznej.
* Wynik na validation (8451 zdjęć): Macro-F1 = 0,873318, accuracy = 87,45%, precision klasy `positive` = 81,38%, recall klasy `positive` = 97,06%. Na tych samych zdjęciach baseline uzyskał macro-F1 = 0,670495. Różnica wyniosła +20,28 p.p.
* Koszt (czas, sprzęt, pamięć): Ekstrakcja cech na NVIDIA GeForce RTX 4090 trwała 662.8 s s dla train i 89.8 s dla validation, łącznie 752,6 s. Szczytowa pamięć GPU zaalokowana przez PyTorch wyniosła 0,75 GiB. Dopasowanie `Pipeline` na CPU Intel Core i9-14900KF trwało 3,90 s. W Zadaniu 2 przygotowanie cech zajęło 325,5 s, a dopasowanie 67,68 s.
* Pliki z wynikami w `results/`: `validation/task3_by_source.csv` i `validation/task3_paired_errors.csv`.
* Commit: Tak.
* Analiza błędów: ResNet poprawił 1882 błędy baseline’u i wprowadził 314 nowych. Liczba wyników fałszywie pozytywnych spadła z 2320 do 937, a fałszywie negatywnych z 309 do 124. Największą poprawę odnotowano w RSNA, gdzie model poprawił 1565 błędów i wprowadził 164 nowe. W BIMCV popełnił o 157 błędów mniej dla klasy `positive` i o 11 więcej dla klasy `negative`.
* Porównanie według źródła: W zbiorach zawierających obie klasy macro-F1 wzrosło nieznacznie w BIMCV (0,5046 → 0,5059), a spadło w Cohen (0,4157 → 0,3640) i Actualmed (0,1604 → 0,1290). Actualmed zawierał tylko dwa zdjęcia pozytywne. W RSNA, które na validation zawierało wyłącznie zdjęcia `negative`, odsetek poprawnych predykcji wzrósł z 48,20% do 84,41%.
* Wnioski: Podejście pretrained uzyskało wyższe macro-F1 na zamrożonym validation. Na RSNA przypadło 1401 z 1568 błędów mniej, czyli około 89% całkowitej redukcji. Zależność między źródłem a etykietą ogranicza wnioski o generalizacji na nowe kolekcje RTG. Porównanie obejmuje łączny efekt zmiany reprezentacji i preprocessingu, ponieważ baseline używa całego zdjęcia w skali szarości 64 × 64, a ResNet centralnego kadru RGB 224 × 224.