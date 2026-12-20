# Zadanie ze screenów – C (godziny i minuty)

## Treść odtworzona z rozmowy

1. Utwórz dwie tablice: godziny i minuty. Napisz funkcję z `for`, która przelicza każdy czas na minuty i znajduje największy.
2. Napisz funkcję z `while`, która sprawdza poprawność minut (czy przekraczają 59).
3. Wywołaj obie funkcje w `main()`.

Nie znamy oryginalnego polecenia, rozmiaru tablic ani wymaganych komunikatów. Przyjąłem przykładowe dane, a sprawdzanie minut interpretuję jako wykrywanie wartości poza 0–59. Wariant poprawiania minut jest niżej.

## Gotowy program (czysty C)

```c
#include <stdio.h>

int najwiekszyCzas(int godziny[], int minuty[], int n)
{
    int maks = godziny[0] * 60 + minuty[0];
    for (int i = 1; i < n; i++)
    {
        int czas = godziny[i] * 60 + minuty[i];
        if (czas > maks)
            maks = czas;
    }
    return maks;
}

void sprawdzMinuty(int minuty[], int n)
{
    int i = 0;
    int bledy = 0;
    while (i < n)
    {
        if (minuty[i] > 59 || minuty[i] < 0)
        {
            printf("Bledne minuty: %d (indeks %d)\n", minuty[i], i);
            bledy++;
        }
        i++;
    }
    if (bledy == 0)
        printf("Wszystkie minuty sa poprawne\n");
}

int main(void)
{
    int godziny[] = {2, 1, 3, 0};
    int minuty[] = {75, 30, 20, 125};
    int n = sizeof(godziny) / sizeof(godziny[0]);

    int maks = najwiekszyCzas(godziny, minuty, n);
    printf("Najwiekszy czas: %d minut\n", maks);
    printf("Najwiekszy czas: %d:%02d\n", maks / 60, maks % 60);
    sprawdzMinuty(minuty, n);

    return 0;
}
```

Wynik:

```text
Najwiekszy czas: 200 minut
Najwiekszy czas: 3:20
Bledne minuty: 75 (indeks 0)
Bledne minuty: 125 (indeks 3)
```

Tablice muszą mieć tyle samo elementów, co najmniej jeden; przyjmujemy małe, nieujemne czasy (ujemne minuty są wykrywane jako błąd). Maksimum porównuje całkowitą liczbę minut, także dla minut >59. Jeżeli polecenie wymaga pomijania błędnych rekordów, trzeba je odfiltrować przed porównaniem.

## Alternatywa: WHILE ma poprawiać minuty

Jeśli polecenie mówi o zamianie 2 h 75 min na 3 h 15 min, zastąp funkcję `sprawdzMinuty` poniższą (dla nieujemnych minut):

```c
void poprawMinuty(int godziny[], int minuty[], int n)
{
    int i = 0;
    while (i < n)
    {
        while (minuty[i] > 59)
        {
            minuty[i] -= 60;
            godziny[i]++;
        }
        i++;
    }
}
```

W `main()` zamiast `sprawdzMinuty(minuty, n);` wpisz:

```c
poprawMinuty(godziny, minuty, n);
for (int i = 0; i < n; i++)
    printf("%d:%02d\n", godziny[i], minuty[i]);
```

Wynik poprawiania: 3:15, 1:30, 3:20, 2:05. Łączna liczba minut się nie zmienia.

## Wzory i pułapki

- `h * 60 + m` – łączny czas w minutach.
- `czas / 60` – pełne godziny, `czas % 60` – pozostałe minuty.
- `printf("%d:%02d\n", h, m)` – np. 2:05.
- `for (int i = 0; i < n; i++)` – wszystkie indeksy od 0 do n−1.
- `while (i < n)` – pamiętaj o `i++` wewnątrz.
- `int` jako typ funkcji zwraca liczbę, `void` niczego nie zwraca.
- `sizeof(tablica) / sizeof(tablica[0])` działa w miejscu deklaracji tablicy, nie w funkcji przyjmującej tablicę jako parametr.
- Maksimum inicjalizuj pierwszym elementem, nie arbitralnym 0.
- `=` przypisanie, `==` porównanie, `||` lub, `&&` i.

Jeżeli trzeba wczytać 5 par godzin i minut, zamiast przykładowych tablic w `main()`:

```c
int godziny[5], minuty[5];
int n = 5;
for (int i = 0; i < n; i++)
    if (scanf("%d %d", &godziny[i], &minuty[i]) != 2)
        return 1;
```

## Uruchomienie

Skopiuj pierwszy pełny blok do `program.c`. W terminalu: `gcc -std=c99 -Wall -Wextra program.c -o program`, potem `./program` (Windows: `program.exe`).
