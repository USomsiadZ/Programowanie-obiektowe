# System dla restauracji

Konsolowa aplikacja w C#: przyjmuje gości, składa zamówienie, wysyła je do kuchni i liczy rachunek z rabatem. Projekt zespołowy na Programowanie obiektowe.

<p align="center"><img src="img/restauracja.gif" width="760" alt="Obsługa zamówienia w terminalu: wybór kelnera, dodanie dań, kuchnia, podanie i rachunek"></p>

## Co potrafi

- **Zamówienia:** wiele pozycji i stany od nowego do zakończonego.
- **Sala:** stoliki wolne, zajęte, zarezerwowane i brudne. Aplikacja sama szuka stolika dla podanej liczby osób.
- **Pracownicy:** zatrudnianie i zwalnianie kelnerów oraz kucharzy.
- **Rabaty:** procentowy albo 15% za zestaw co najmniej trzech pozycji.

## Uruchomienie

Potrzebny jest .NET 10 SDK.

```bash
cd main
dotnet run
```

## Budowa

![Diagram klas UML](UML.png)

| Mechanizm | Gdzie |
| --- | --- |
| Klasy abstrakcyjne i dziedziczenie | `Produkt` → `Danie`, `Napoj`; `Pracownik` → `Kelner`, `Kucharz` |
| Interfejs | `Rabat` → `ProcentowyRabat`, `ZestawRabat` |
| Polimorfizm | `Cena()`, `Pracuj()`, `Oblicz()` |
| Klasa częściowa | `Menu` podzielone na pliki według tematu |

Pełny opis: [Dokumentacja.pdf](Dokumentacja.pdf). Autorzy: [lista osób w repozytorium](https://github.com/USomsiadZ/Programowanie-obiektowe/graphs/contributors).
