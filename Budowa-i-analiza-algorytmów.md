### Marlena Kuć

# Opis problemu

Proszę napisać algorytm: dane są dwa zbiory A i B ( n-elementowy i m-elementowy) o elementach będących liczbami naturalnymi oraz zadana wartość (liczna naturalna). Elementy tych zbiorów dane są za pomocą dwóch tablic uporządkowanych rosnąco. Proszę wyznacz liczbę elementów należących do zbioru A \ B (różnica zbiorów A-B) i mniejszych od zadanej wartości. Zalecana złożoność liniowa.
Np. A={1,2,3,5,8}, B={0,1,3,4,8,9,10} i zadana wartość to 3. A\B={2,5} ale istnieje jeden element mniejszy od 3. Jest to wartość 2.

# Rozwiązanie problemu

## Opis słowny

Zadany problem można rozwiązać na kilka sposobów. Bazowy algorytm przyjmuje trzy argumenty: 
```
array zbiór A 
array zbiór B
int n
```

Pierwsze proponowane rozwiązanie bazuje na jednej procedurze `test`, która na wejściu przyjmuje trzy powyższe parametry. Pierwszym krokiem jest określenie długości dwóch zbiorów. Algorytmy zwracające liczbę elementów tablicy stanowią część bibliotek standardowych we wszystkich językach programowania. 
Liczba elementów zbioru `A` przypisana zostaje do zmiennej pomocniczej `len_A`, natomiast liczba elementów zbioru `B` do zmiennej pomocniczej `len_B`. 
W procedurze należy też utworzyć dodatkowe dwie zmienne pomocnicze `i` oraz `j` ustawione na 0. Zmienne te będą wykorzystywane w pętli do ustawiania ideksów dwóch tablic otrzymanych na wejsciu. Zmienna `i` trzyma wartość aktualnego indeksu zbioru `A`, natomiast zmienna `j` wartość indeksu zbioru `B`. Pętlą wykorzystywaną do zwrócenia różnicy zbiorów mniejszych od zadanej liczby naturalnej jest pętla '`while`. Warunek w pętli zostaje określony następująco: dopóki indeks `i` jest mniejszy od `len_A` oraz indeks `j` jest mniejszy od `len_B` oraz wartość `A[i]` jest mniejsza od zadanej liczby naturalnej `n` wykonuj sprawdzenie:
jeżeli wartość `A[i]` jest mniejsza od wartości `B[i]` to przypisz do zmiennej `new_array` wartość `A[i]` oraz zwiększ wartość `i` o jeden. W innym przypadku, jeżeli wartość `A[i]` jest większa od wartości `B[i]` to zwiększ wartość `j` o jeden. Jeżeli żaden z warunków nie zachodzi, zwiększ indeks `i` oraz indeks `j` o jeden.
Procedura zwraca `new_array`, czy podzbiór, który zawiera różnice zbioru `A` i `B` i a wartość ostatniego elementu jest mniejsza od zadanej liczby naturalnej.

```python 
def symmDiff(arr1, arr2):
    # Traverse both arrays
    # simultaneously.
    n = len(arr1)
    m = len(arr2)

    i = 0
    j = 0
    tab = []
    while (i < n and j < m and arr1[i] < 3):

        # Print smaller element
        # and move ahead in
        # array with smaller
        # element
        if (arr1[i] < arr2[j]):

            print(arr1[i])
            tab.append(arr1[i])
            i += 1

        elif (arr2[j] < arr1[i]):

            j += 1

        # If both elements
        # same, move ahead
        # in both arrays.
        else:

            i += 1
            j += 1

    return tab
```

Powyższy algorytm jest jednym z możliwoch. Kolejne rozwiązanie wykorzystuje podprocedurę `diff`, która zwraca różnicę tablicę oraz podprocedurę `test2`:
1.  `diff`, która na wejściu przyjmuje dwa zbiory `A` i `B` a na wyjściu zwraca różnicę zbiorów - zbiór `C`
2. `tests2`, która na wejściu przyjmuje zbiór `C` oraz zadaną liczbę naturalną `n`, a na wyjściu zwraca podzbiór zbioru `C`, którego elementy są mniejsze od `n` 

### Podprocedura `diff`

Algorytm zwracający różnicę dwóch zbiorów jest w algorytmice tematem dobrze rozwinętym i w zadanym algorytmie wykorzystane zostanie istniejące rozwiązanie - zostanie wykorzystany algorytm Longest Common Subsequence, czyli Najdłuższy Wspólny Podciąg. 
LCS jest algorytmem pozwalającym na znalezienie najdłuższej wspólnej sekwencji w dwóch porównywanych łańcuchach. Na wyjściu zwracana jest podsekwencja/podzbiór, która pojawia się w sekwencjach, ale nie musi być ciągła. Przykładem może być ciąg znaków:
X = 'ACCDEK`
Y = 'AEKTX'
Najdłuższy wspólny podciąg to `AEK`

Implementacja LCS na potrzeby tego zadania wygląda następująco:
* procedura na wejściu przyjmuje dwa parametry `A` i `B`, tworzona jest też zmienna pomocnicza `a`, która będzie matrycą
* w pierwszym kroku wykonana zostanie pętla for, gdzie indeks `i` ma wartość początkową długość zbioru `A` - 1, z warunkiem, że `i` >= 0 oraz deinkrementacją `i` o 1
* kolejny krok to pętla wewnętrzna, indeks `j` ma wartość początkową długość zbioru `B` - 1, z warunkiem, że `j` >= 0 oraz deinkrementacją `j` o 1
* w pętli wewnętrznej sprawdzany jest warunek: 
   * jeżeli wartość `A[i]` jest równa  `B[j]`, to przypisz do matrycy a[i][j] wartość:
     * wykonywane jest kolejne sprawdzenie jeżeli jest ustawiona wartość w a[i + 1][j + 1] to dodaj do niej 1
     * jeżeli nie, to ustaw na 1  
   * jeżeli wartość `A[i]` nie jest równa  `B[j]` wartość matrycy  jest ustawiona z wykorzystaniem funkcji max, która porównuje dwie wartości, czyli następują dwa sprawdzenia. 
     * pierwsza wartość: jeżeli ustawiona jest wartość a[i + 1][j]), to przypisz tą wartość, jeżeli nie przypisz 0. 
     * druga wartość również wykorzystuje instrukcję warunkową - następuje sprawdzenie jeżeli ustawiona jest wartość a[i][j+1]), to przypisz tą wartość, jeżeli nie przypisz 0.
     * przypisz do `a[i][j]` wiekszą z otrzymanych dwóch powyższych liczb `a[i + 1][j]` `a[i][j + 1]`

Poniższy rysunek obrazuje zachowanie algorytmu dla danych wejściowych podanych w zadaniu i aktualnych indeksów `i` = 3 i `j` = 4
* `A[i]` = 5 a `B[j]` = 8: pierwszy warunek równości nie sostał spełniony, więc przechodzimy do instrukcji else. 
* wybieramy liczbę większą z dwóch następujących:
  * jeżeli ustawiona jest wartość a[3 + 1][4]), to przypisz tą wartość, jeżeli nie przypisz 0. Zgodnie z rysunkiem w matrycy `a[4][4]` ustawiona jest wartość 1, czyli szukana wartość to 1
  * jeżeli ustawiona jest wartość a[3][4 + 1]), to przypisz tą wartość, jeżeli nie przypisz 0. Zgodnie z rysunkiem w matrycy `a[3][5]` ustawiona jest wartość 0, czyli szukana wartość to 0
  * wybieramy większą z dwóch powyższych liczb i przypisujemy do `a[3][4]`, czyli jest to 1

[[img/imageedit_4_4490547917.png]]

Po wykonaniu się wszystkich iteracji otrzymamy poniższą matrycę - na czerwono oznaczone zostały punkty dopasowania. Jest ona zwracana na wyjściu.

[[img/imageedit_3_9636428400.png]] 

Dalsza część algorytmu bazuje na otrzymanej matrycy. Indeksy `i` oraz `j` zostają ustawione na 0. Tworzona jest też zmienna pomocnicza `toReturn`, która jest tablicą.
 * w pętli `while` dopóki indeks `i` jest mniejszy od zmiennej `m` i indeks `j` jest mniejszy od zmiennej `n` wykonuj
    * jeżeli wartość `A[i]` jest równa `B[j]` zwiększ `i` oraz `j` o 1
    * w przecinym razie, jeżeli jest ustawiona wartość w matrycy `a[i + 1][j]`, to ją weź, jeżeli nie to ustaw na 0 i porównaj z `a[i][j + 1]` - jeżeli nie jest ustawiona, to przypisz 0. Gdy `a[i + 1][j]` jest >= `a[i][`j + 1]` dodaj wartość `A[i]` do `toReturn` i zwiększ `i` o 1
    * jeżeli nie zachodzi żaden z powyższych warunków, to zwiększ `j` o 1
  * zwróć toReturn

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

[[img/imageedit_6_9307759050.png]]

Krok 4
  * pierwsze sprawdzenie czy `A[2]` jest równe `B[2]`, warunek zostaje spełniony, następuje zwiększenie `i` oraz `j` o 1

Krok 5
  * pierwsze sprawdzenie czy `A[3]` jest równe `B[3]`, warunek nie zostaje spełniony.
  * przejście do sprawdzenia elseif, czy `a[4][3]` jest większe bądź równe `a[3][4]`, warunek zostaje spełniony, do tablicy toReturn dodawana jest wartość z `A[i]`, a indeks `i` zwiększany jest o 1

Krok 6
  * pierwsze sprawdzenie czy `A[4]` jest równe `B[3]`, warunek nie zostaje spełniony, bo `A[0]` = 1, a `B[0]` = 0.
  * przejście do sprawdzenia elseif, czy `a[1][0]` jest większe bądź równe `a[0][1]`, warunek nie zostaje spełniony
  * przejście do else, czyli zwiekszenie `j` o 1

[[img/imageedit_7_9502733305.png]]

Krok 7
  * pierwsze sprawdzenie czy `A[4]` jest równe `B[4]`, warunek zostaje spełniony, następuje zwiększenie `i` oraz `j`.

[[img/imageedit_4_7841386325.png]]

Krok 8
  * pętla while kończy działanie indeks `i` = 5, czyli nie jest spełniony warunek `i` < `m`, bo `m` wynosi 4

Zadany algorytm składa się z dwóch części:
1. Różnica zbiorów `A` i `B` - return zbiór `C`
2. Return podzbior `C`, którego elementy są mniejsze od `n`

Pierwszym z pytań przy budowe algorytmu było to czy lepszy efekt osiągnie się zaczynając od podprocedury `diff`, która przyjmuje na wejściu dwa parametry: `tablica_1` i `tablica_2`