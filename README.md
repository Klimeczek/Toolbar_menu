# Toolbar Menu
## Autor: Filip Klimek
Klasa 5P
 
### 1. Co się stanie po zamianie `app:showAsAction` na `android:showAsAction`?
 
`AppCompatActivity` czyta atrybut tylko z przestrzeni `app:`. Wersja z `android:` jest ignorowana, więc pozycja dostaje wartość domyślną `never` i ikona ląduje pod trzema kropkami zamiast na pasku. Android Studio dodatkowo wyświetli ostrzeżenie lintu.
 
Sprawdzone w praktyce: (tu wklej zrzut „przed" i zrzut „po").
 
### 2. Dlaczego na końcu jest `return super.onOptionsItemSelected(item)`, a nie `return false`?
 
`false` znaczy tylko „nie obsłużyłem". `super` przekazuje kliknięcie do domyślnej obsługi klasy bazowej, która np. obsługuje strzałkę powrotu (`android.R.id.home`) przez `parentActivityName`. Dzięki temu nic nie ginie po drodze.
