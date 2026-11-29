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
* Koszt (czas, sprzęt, pamięć): `fit()` trwał 0,013 s. CPU Intel Core i9-14900KF, 63,8 GiB dostępnej pamięci RAM.
* Pliki z wynikami w `results/`: Tak.
* Commit: Do uzupełnienia po zapisaniu zmian w Git.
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
* Commit: Do uzupełnienia po zapisaniu zmian w Git.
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