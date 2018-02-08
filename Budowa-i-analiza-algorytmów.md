### Marlena Kuć

# Opis problemu

Proszę napisać algorytm: dane są dwa zbiory `A` i `B` ( n-elementowy i m-elementowy) o elementach będących liczbami naturalnymi oraz zadana wartość (liczna naturalna). Elementy tych zbiorów dane są za pomocą dwóch tablic uporządkowanych rosnąco. Proszę wyznacz liczbę elementów należących do zbioru `A \ B` (różnica zbiorów A-B) i mniejszych od zadanej wartości. Zalecana złożoność liniowa.
Np. A={1,2,3,5,8}, B={0,1,3,4,8,9,10} i zadana wartość to 3. A\B={2,5} ale istnieje jeden element mniejszy od 3. Jest to wartość 2.

# Rozwiązanie problemu

## Opis słowny

Zadany problem można rozwiązać na kilka sposobów. W projekcie zaprezentowane zostaną trzy rozwiązania. Bazowa procedura `array_diff_with_limiter` przyjmuje na wejściu trzy argumenty: 
```
array  A 
array  B
int limiter
```

1. Rozwiązanie nr 1

Pierwszym krokiem jest ustawienie zmiennych pomocniczych:
```
int n  liczba elementów zbioru A
int m  liczba elementów zbioru B
int i  aktualny indeks zbioru A ustawiony na 0
int j  aktualny indeks zbioru B ustawiony na 0
array diff różnica zbiorów
```
   Następnie następuje sprawdzenie: jeżeli `m` lub `n` jest równe 0 zwróć `A`. W przypadku gdy tablica `A` lub `B` będzie pusta nie ma zasadności wykonywania pęli while. Na wyjściu otrzymamy wejściową tablicę `A`. Jeżeli warunek nie został spełniony przechodzimy do pętli while.
   Petla while będzie wykonywała się dopóki `i` będzie mniejsze od `n` i `j` będzie mniejsze od `m` oraz  `A[i]` będzie mniejsze od `limiter`. 
   Wewnątrz pętli następuje sprawdzenie:
   * jeżeli `A[i]` jest równe `B[j]`, to zwiększ `i` i `j` o jeden 
   * w przeciwnym razie, jeżeli `A[i]` jest większe od `B[j]`, to zwiększ `j` o jeden, ponieważ wartość `A[i]` wymaga dalszego porównania z kolejnymi (co najmniej jedną) wartościami w tablicy `B`
   * gdy żadne z powyższych nie jest spełnione to do tablicy diff przypisywana jest wartość `A[i]`; oznacza to, że wartość pod aktualnym indeksem nie wystąpiła w tablicy `B`
   Po wykonaniu się pętli while, która może zatrzymać się z trzech powodów, tj. wszystkie wartości w tablicy `A` zostały sprawdzone, co oznacza, że otrzymamy różnicę zbiorów już na tym etapie, lub wszytkie wartości w tablicy `B` zostały sprawdzone, co oznacza, że w tablicy `diff` nie muszą znajdować się wszystkie poszukiwane liczby, albo wartość `A[i]` jest mniejsza od zadanej liczby, co oznacza, że można zakończyć działanie algorytmu. Na ewentualność drugiego przypadku - a może on wystąpić, gdy długośc tablicy `B` będzie krótsza od tablicy `A` lub odległości pomiędzy wartościami `A` i `B` będą duże- należy dokonać sprawdzenia czy indeks 'j' jest równy `n` i aktualna wartość `i` jest mniejsza od `m` oraz wartość `A[i]` jest mniejsza od zmiennej `limiter`. Oznacza to, że pętla while zakończyła działanie z powodu drugiego przypadku. W takiej sytuacji należy wykonać dodatkową pętlę while, która będzie iterować po tablicy `A` od momentu zakończenia wywoływania się poprzedniej pętli - zmienna `i` ma wartość ostatniego sprawdzanego indeksu do momentu kiedy `i` będzie mniejsze od `m` i `A[i]` będzie mniejsze od zadanej liczby. Wewnątrz pętli do zmiennej `diff` przypisywane są wartości `A[i]`. Po wykonaniu się pętli zwracana zostaje `diff`. Gdy drugi przypadek nie zachodzi, to po wykonaiu się petli zwracana zostaje tablica `diff`

2. Rozwiązanie nr 2

Kolejne rozwiązanie wykorzystuje w procedurze `array_diff_with_limiter` podprocedurę `lcs` opartą o algorytm Longest Common Subsequence, czyli Najdłuższy Wspólny Podciąg. LCS jest algorytmem pozwalającym na znalezienie najdłuższej wspólnej sekwencji w dwóch porównywanych łańcuchach. Na wyjściu zwracana jest podsekwencja/podzbiór, która pojawia się w sekwencjach, ale nie musi być ciągła. 
Pierwszym krokiem jest ustawienie zmiennych pomocniczych:
```
int n  liczba elementów zbioru A
int m  liczba elementów zbioru B
int i  aktualny indeks zbioru A ustawiony na 0
int j  aktualny indeks zbioru B ustawiony na 0
array diff różnica zbiorów
```
Następnie sprawdzenie: jeżeli `m` lub `n` jest równe 0 zwróć `A` i zakończ. W przeciwny razie przypisz do zmiennej `matrix` wynik działania podprocedury `lcs`.

### Podprocedura `lcs`

Procedura `lcs` na wejściu przyjmuje dwa parametry:
```
array  A 
array  B
```

Pierwszym krokiem jest ustawienie zmiennych pomocniczych:
```
int n  liczba elementów zbioru A
int m  liczba elementów zbioru B
int i  aktualny indeks zbioru A ustawiony na 0
int j  aktualny indeks zbioru B ustawiony na 0
array matrix 
```
* w pierwszym kroku wykonana zostanie pętla for, gdzie indeks `i` ma ustawioną wartość początkową na `m` - 1, z warunkiem, że `i` >= 0 oraz deinkrementacją `i` o 1
* kolejny krok to pętla wewnętrzna, indeks `j` ma wartość początkową `n` - 1, z warunkiem, że `j` >= 0 oraz deinkrementacją `j` o 1
* w pętli wewnętrznej sprawdzany jest warunek: 
   * jeżeli wartość `A[i]` jest równa  `B[j]`, to przypisz do matrycy `matrix[i][j]` wartość:
     * wykonywane jest kolejne sprawdzenie jeżeli jest ustawiona wartość w `matrix[i + 1][j + 1]` to dodaj do niej 1
     * jeżeli nie, to ustaw na 1  
   * jeżeli wartość `A[i]` nie jest równa  `B[j]` wartość matrycy  jest ustawiona z wykorzystaniem funkcji max, która porównuje dwie wartości, czyli następują dwa sprawdzenia. 
     * pierwsza wartość: jeżeli ustawiona jest wartość `matrix[i + 1][j]`, to przypisz tą wartość, jeżeli nie przypisz 0. 
     * druga wartość również wykorzystuje instrukcję warunkową - następuje sprawdzenie jeżeli ustawiona jest wartość `matrix[i][j+1]`, to przypisz tą wartość, jeżeli nie ustaw 0.
     * przypisz do `matrix[i][j]` wiekszą z otrzymanych liczb `a[i + 1][j]` `a[i][j + 1]`
* po wykonaniu się iteracji zwrócona zostaje matryca `matrix` i algorytm kończy działanie
---
Dalsza część algorytmu bazuje na otrzymanej matrycy. 
 * w pętli `while` dopóki indeks `i` jest mniejszy od zmiennej `m` i indeks `j` jest mniejszy od zmiennej `n`, oraz `A[i]` jest mniejsza od zmiennej `limiter` wykonuj
    * jeżeli wartość `A[i]` jest równa `B[j]` zwiększ `i` oraz `j` o 1
    * w przecinym razie, jeżeli jest ustawiona wartość w matrycy `matrix[i + 1][j]`, to ją weź, jeżeli nie to ustaw na 0 i porównaj z `matrix[i][j + 1]` - jeżeli nie jest ustawiona, to przypisz 0. Gdy `matrix[i + 1][j]` jest >= `matrix[i][j + 1]` dodaj wartość `A[i]` do `diff` i zwiększ `i` o 1
    * jeżeli nie zachodzi żaden z powyższych warunków, to zwiększ `j` o 1
  * zwróć `diff` i zakończ działanie algorytmu


3. Rozwiązanie nr 3 

Ostatnia propozycja bazuje na  wbudowanych w biblioteki standardowe funkcjach `diff`. Implementacja funkcji oparta jest  na algorytmie Myers\`a. Pierwszy krok to sprawdzenie czy tablice `A` lub `B` nie są puste, jeżeli warunek jest spełniony zwróć `A` i zakończ. W przeciwny razie stwórz zmienną `new_array` i przypisz do niej wynik działania funkcji `diff`. W wyniku działania funkcji otrzymamy wszystkie liczby występujące w tablicy `A` a nie występujące w tablicy `B`. 
Kolejny krok to uzyskanie tablicy, w której będą liczby mniejsze od zmiennej `limiter`. Wykonana zostanie pętla `while`. Ustawiamy wartość `i` na 0, warunek wykonywania na `new_arraj[$]` mniejsze od `limiter` i `i` mniejsze od liczby elementów tablicy. Tworzymy również zmienną pomocniczą `diff` do której będą przypisywane wartości spełniające warunek. W pętli po dodaniu do tablicy `diff` aktualnej wartości zwiększamy `i` o 1.
Po wykonaniu pętli procedura zwraca tablicę `diff`.

## Diagram

1. Rozwiązanie nr 1
2. Rozwiązanie nr 2
3. Rozwiązanie nr 3

## Symulacja działania

2. Rozwiązanie nr 2

Poniższy rysunek obrazuje zachowanie algorytmu dla danych wejściowych podanych w zadaniu i aktualnych indeksów `i` = 3 i `j` = 4

* `A[i]` = 5 oraz `B[j]` = 8: pierwszy warunek równości nie sostał spełniony, więc przechodzimy do instrukcji else. 
* wybieramy liczbę większą z dwóch następujących:
  * jeżeli ustawiona jest wartość a[3 + 1][4]), to przypisz tą wartość, jeżeli nie przypisz 0. Zgodnie z rysunkiem w matrycy `a[4][4]` ustawiona jest wartość 1, czyli szukana wartość to 1
  * jeżeli ustawiona jest wartość a[3][4 + 1]), to przypisz tą wartość, jeżeli nie przypisz 0. Zgodnie z rysunkiem w matrycy `a[3][5]` ustawiona jest wartość 0, czyli szukana wartość to 0
  * wybieramy większą z dwóch powyższych liczb i przypisujemy do `a[3][4]`, czyli jest to 1

&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;

Po wykonaniu się wszystkich iteracji otrzymamy poniższą matrycę - na czerwono oznaczone zostały punkty dopasowania. Jest ona zwracana na wyjściu.

&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;


Działanie pętli while algorytmu na przykładzie danych wejściowych :

Krok 1
  * pierwsze sprawdzenie czy `A[0]` jest równe `B[0]`, warunek nie zostaje spełniony, bo `A[0]` = 1, a `B[0]` = 0.
  * przejście do sprawdzenia elseif, czy `a[1][0]` jest większe bądź równe `a[0][1]`, warunek nie zostaje spełniony
  * przejście do else, czyli zwiekszenie `j` o 1

Krok 2 
  * pierwsze sprawdzenie czy `A[0]` jest równe `B[1]`, warunek zostaje spełniony, następuje zwiększenie `i` oraz `j` o  1
  
Krok 3
  * pierwsze sprawdzenie czy `A[1]` jest równe `B[2]`, warunek nie zostaje spełniony, bo `A[1]` = 1, a `B[2]` = 3.
  * przejście do sprawdzenia elseif, czy `a[2][2]` jest większe bądź równe `a[1][3]`, warunek zostaje spełniony, do tablicy toReturn dodawana jest wartość z `A[i]`, a indeks `i` zwiększany jest o 1
 
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;

Krok 4
  * pierwsze sprawdzenie czy `A[2]` jest równe `B[2]`, warunek zostaje spełniony, następuje zwiększenie `i` oraz `j` o 1

Krok 5
  * pierwsze sprawdzenie czy `A[3]` jest równe `B[3]`, warunek nie zostaje spełniony.
  * przejście do sprawdzenia elseif, czy `a[4][3]` jest większe bądź równe `a[3][4]`, warunek zostaje spełniony, do tablicy toReturn dodawana jest wartość z `A[i]`, a indeks `i` zwiększany jest o 1

Krok 6
  * pierwsze sprawdzenie czy `A[4]` jest równe `B[3]`, warunek nie zostaje spełniony, bo `A[0]` = 1, a `B[0]` = 0.
  * przejście do sprawdzenia elseif, czy `a[1][0]` jest większe bądź równe `a[0][1]`, warunek nie zostaje spełniony
  * przejście do else, czyli zwiekszenie `j` o 1

&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;

Krok 7
  * pierwsze sprawdzenie czy `A[4]` jest równe `B[4]`, warunek zostaje spełniony, następuje zwiększenie `i` oraz `j`.

&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;

Krok 8
  * pętla while kończy działanie indeks `i` = 5, czyli nie jest spełniony warunek `i` < `m`, bo `m` wynosi 4

Zadany algorytm składa się z dwóch części:
1. Różnica zbiorów `A` i `B` - return zbiór `C`
2. Return podzbior `C`, którego elementy są mniejsze od `n`

Pierwszym z pytań przy budowe algorytmu było to czy lepszy efekt osiągnie się zaczynając od podprocedury `diff`, która przyjmuje na wejściu dwa parametry: `tablica_1` i `tablica_2`
