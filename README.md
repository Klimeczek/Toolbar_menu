# Toolbar Menu
## Autor: Filip Klimek
Klasa 5P
 
### 1. Co się stanie po zamianie `app:showAsAction` na `android:showAsAction`?
 
`AppCompatActivity` czyta atrybut tylko z przestrzeni `app:`. Wersja z `android:` jest ignorowana, więc pozycja dostaje wartość domyślną `never` i ikona ląduje pod trzema kropkami zamiast na pasku. Android Studio dodatkowo wyświetli ostrzeżenie lintu.
 
Sprawdzone w praktyce: (tu wklej zrzut „przed" i zrzut „po").
 
### 2. Dlaczego na końcu jest `return super.onOptionsItemSelected(item)`, a nie `return false`?
 
`false` znaczy tylko „nie obsłużyłem". `super` przekazuje kliknięcie do domyślnej obsługi klasy bazowej, która np. obsługuje strzałkę powrotu (`android.R.id.home`) przez `parentActivityName`. Dzięki temu nic nie ginie po drodze.

# Zadanie 2: pasek we własnej aplikacji

## Czym różni się ActionBar od Toolbar i skąd wiem, który mam?

ActionBar dostarcza motyw: system sam wstawia go na górę okna i nie da się go ruszyć z miejsca. Toolbar to zwykły widok w pliku layoutu, który można ustawić gdziekolwiek, ale trzeba go zgłosić przez `setSupportActionBar(toolbar)`.

W moim projekcie mam Toolbar, bo motyw w `themes.xml` ma rodzica `Theme.Material3.DayNight.NoActionBar`, a w layoutach jest `androidx.appcompat.widget.Toolbar`. Gdyby motyw nie miał `.NoActionBar`, aplikacja wyrzuciłaby błąd `This Activity already has an action bar`.

## Zrzuty ekranu
(ekran główny z menu, ekran „Zamówienie: pizza" ze strzałką, ekran „O aplikacji")
