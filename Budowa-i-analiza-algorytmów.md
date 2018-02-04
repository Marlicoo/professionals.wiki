Marlena Kuć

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
Zadany algorytm składa się z dwóch części:
1. Różnica zbiorów
2. ttt
Pierwszym z pytań przy budowe algorytmu było to czy lepszy efekt osiągnie się zaczynając od podprocedury `diff`, która przyjmuje na wejściu dwa parametry: `tablica_1` i `tablica_2`