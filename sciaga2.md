# Bash 6.2 – tablice i pętle

Źródło: `6-2-zadania.pdf` (28 stron). Skrót tutorialu + autorskie rozwiązania wszystkich kroków 2–20. To Bash, nie C.

## 1. Szybka składnia

### Tablice zwykłe

```bash
nums=(5 8 3)               # indeksy 0, 1, 2
echo "${nums[0]}"          # 5
echo "${nums[@]}"          # 5 8 3
echo "${#nums[@]}"         # liczba elementów: 3
echo "${!nums[@]}"         # indeksy: 0 1 2
nums+=(10)                 # dopisz element
nums[1]=9                  # zmień drugi element
fruits=("green apple" pear)
args=("$@")                # argumenty do tablicy
```

`nums+=10` bez nawiasów dokleja tekst do elementu 0! `"${nums[@]}"` zachowuje każdy element osobno, także ze spacjami. `$nums[1]` to nie odczyt indeksu: trzeba `${nums[1]}`. `${#a}` (bez `[@]`) oznacza długość napisu.

### Tablice asocjacyjne

```bash
declare -A color
color[apple]=red
color[kiwi]=green
echo "${color[kiwi]}"      # green
echo "${#color[@]}"        # liczba kluczy
declare -A count
count[cat]=$(( ${count[cat]} + 1 ))
```

Brakujący klucz ma pustą wartość (bez `set -u`), w arytmetyce jest traktowany jak 0. Kolejność kluczy `${!color[@]}` nie jest ustalona. Bez `declare -A` tekstowe klucze mogą być interpretowane jako indeksy liczbowe, np. 0.

### Pętle

```bash
for x in "${nums[@]}"; do
    echo "$x"
done

sum=0
for x in "${nums[@]}"; do
    sum=$((sum+x))
done

for ((i=0; i<${#nums[@]}; i++)); do
    echo "${nums[i]}"
done

for ((i=${#nums[@]}-1; i>=0; i--)); do
    echo "${nums[i]}"      # od końca
done

for i in {1..5}; do echo "$i"; done
# {0..10..2} -> 0 2 4 6 8 10
# {1..$n} nie tworzy zakresu! Użyj for ((i=1; i<=n; i++))

i=3
while [ "$i" -gt 0 ]; do
    echo "$i"
    i=$((i-1))
done

i=0
until [ "$i" -ge 3 ]; do
    echo "$i"
    i=$((i+1))
done
```

`while` działa, gdy warunek jest prawdziwy. `until` – gdy fałszywy. `break` kończy pętlę, `continue` pomija resztę aktualnego obrotu. `echo -n` nie dodaje końca linii. Pamiętaj o zmianie licznika.

### Wzorce plików (glob)

| Wzorzec | Znaczenie |
|---|---|
| `*.txt` | dowolna nazwa z końcówką .txt |
| `note?.md` | dokładnie jeden znak po note |
| `[ac].*` | a albo c, potem kropka i reszta |

```bash
for f in *.log; do
    [ -f "$f" ] || continue   # pomija też dosłowny wzorzec, gdy brak plików
    echo "$f"
done
```

Nie cytuj wzorca `*.log`, ale cytuj zmienną `"$f"`. Domyślnie brak dopasowań pozostawia wzorzec dosłownie; zwykle nie obejmuje ukrytych plików.

### Wczytywanie danych

```bash
# Cały plik (także ostatnia linia bez LF), każda linia osobnym elementem:
mapfile -t lines < plik.txt
# Dane ze standardowego wejścia:
mapfile -t nums
# Czytanie pliku po linii, również ostatniej bez LF:
while IFS= read -r line || [ -n "$line" ]; do
    echo "$line"
done < plik.txt
# Dwa pola ze standardowego wejścia:
while read -r name n || [ -n "$name" ]; do
    echo "$name: $n"
done
```

`IFS=` zachowuje początkowe i końcowe spacje; `-r` zachowuje backslashe. Bez `-t` w `mapfile` element zachowuje końcowy LF, jeśli był. Bez `|| [ -n "$line" ]` zwykłe `while read` pomija ostatnią linię bez LF. Kod wyjścia 0 = sukces/prawda. `done < plik` przekierowuje wejście całej pętli; przy potoku do pętli jej zmienne mogą nie przetrwać poza pętlą.

## 2. Odpowiedzi do zadań zamkniętych

- Krok 2: **6** linii (bez cudzysłowów: Nowy, Jork, Rzym, Rio, de, Janeiro).
- Krok 3: kolejno `2`, `6[1]`, `3`, `0 1 2`, `64 2 9`. W tabeli PDF indeksy zapisano jako `012`, lecz `echo` oddziela je spacjami.
- Krok 4: `1-C, 2-E, 3-F, 4-B, 5-A, 6-D`.
- Krok 5: kod poniżej.
- Krok 6: **D** (Praga; oba tekstowe indeksy wskazują 0, jeżeli nie zadeklarowano zmiennych pl/cz).
- Krok 7: `1-B, 2-A, 3-C, 4-D, 5-A, 6-C, 7-B`.

```bash
row=()
for ((i=1; i<=4; i++)); do
    row+=("$((i*3))")
done
echo "${row[@]}"
```

## 3. Zadania programistyczne 8–17

Każdy blok jest samodzielny. Wklej pod istniejącym `#!/bin/bash`. Bez dodatkowych komunikatów i pytań. Rozwiązania używają pętli i nie definiują funkcji, zgodnie z PDF.

### 8. Odliczanie (WHILE)

```bash
read n
while [ "$n" -gt 0 ]; do
    echo "$n"
    n=$((n-1))
done
echo "Restart"
```

Dla 3: 3, 2, 1, Restart. Warunek sprawdzany 4 razy, ciało 3 razy.

### 9. Liczba i suma zamówień

```bash
mapfile -t amounts
sum=0
for a in "${amounts[@]}"; do
    sum=$((sum+a))
done
echo "Zamowien: ${#amounts[@]}"
echo "Suma: $sum"
```

### 10. Liczby parzyste i nieparzyste

```bash
mapfile -t nums
lewa=0
prawa=0
for n in "${nums[@]}"; do
    if (( n % 2 == 0 )); then
        lewa=$((lewa+1))
    else
        prawa=$((prawa+1))
    fi
done
echo "Lewa strona (parzyste): $lewa"
echo "Prawa strona (nieparzyste): $prawa"
```

0 jest parzyste, bo 0 % 2 = 0.

### 11. Maksimum – najlepszy serwisant

```bash
max=-1
while read -r name n || [ -n "$name" ]; do
    if [ "$n" -gt "$max" ]; then
        max=$n
        best=$name
    fi
done
echo "Najwiecej zgloszen: $best ($max)"
```

Dane 0–1000, więc -1 jest bezpieczną wartością początkową. `-gt` zachowuje pierwszego przy remisie, `-ge` wybrałoby ostatniego.

### 12. Liczenie loginów w kolejności pierwszego wystąpienia

```bash
declare -A count
order=()
while IFS= read -r login || [ -n "$login" ]; do
    if [ -z "${count[$login]}" ]; then
        order+=("$login")
        count[$login]=0
    fi
    count[$login]=$(( ${count[$login]} + 1 ))
done
for login in "${order[@]}"; do
    echo "$login ${count[$login]}"
done
```

Oddzielna tablica `order` jest konieczna, bo klucze asocjacyjne nie mają gwarantowanej kolejności.

### 13. Rozkład autobusu – minuty na godziny

```bash
read pierwszy ostatni odstep
kursy=0
for ((t=pierwszy; t<=ostatni; t+=odstep)); do
    printf '%d:%02d\n' "$((t/60))" "$((t%60))"
    kursy=$((kursy+1))
done
echo "Kursow: $kursy"
```

365 minut = 6:05. `%02d` wymusza co najmniej dwie cyfry. Odstęp musi być dodatni, jak w zadaniu. `<=` uwzględnia ostatni kurs, jeśli wypada dokładnie na granicy.

### 14. Kiedy zamówienie będzie kompletne (BREAK)

```bash
read zamowienie
mapfile -t produkcja
suma=0
dzien=0
for n in "${produkcja[@]}"; do
    dzien=$((dzien+1))
    suma=$((suma+n))
    if [ "$suma" -ge "$zamowienie" ]; then
        break
    fi
done
if [ "$suma" -ge "$zamowienie" ]; then
    echo "Zamowienie kompletne w dniu $dzien"
else
    echo "Zamowienie niekompletne, brakuje $((zamowienie-suma))"
fi
```

### 15. Średnia poprawnych pomiarów (CONTINUE)

```bash
mapfile -t odczyty
n=0
e=0
suma=0
for x in "${odczyty[@]}"; do
    if [ "$x" = ERR ]; then
        e=$((e+1))
        continue
    fi
    n=$((n+1))
    suma=$((suma+x))
done
echo "Poprawnych: $n"
echo "Bledow: $e"
if [ "$n" -eq 0 ]; then
    echo "Srednia: brak"
else
    echo "Srednia: $((suma/n))"
fi
```

Nie dziel przez 0. Średnia całkowita jest obcinana w stronę zera.

### 16. Największy dodatni przyrost dzień do dnia

```bash
mapfile -t users
max=0
dzien=0
for ((i=1; i<${#users[@]}; i++)); do
    roznica=$((users[i]-users[i-1]))
    if (( roznica > max )); then
        max=$roznica
        dzien=$((i+1))
    fi
done
if (( max > 0 )); then
    echo "Najwiekszy przyrost: +$max w dniu $dzien"
else
    echo "Brak wzrostu"
fi
```

Indeks 1 to drugi dzień. `>` zachowuje wcześniejszy dzień przy remisie.

### 17. Okno przesuwne – największa suma k kolejnych minut

```bash
read k
mapfile -t wejscia
suma=0
for ((i=0; i<k; i++)); do
    suma=$((suma+wejscia[i]))
done
max=$suma
start=1
for ((i=k; i<${#wejscia[@]}; i++)); do
    suma=$((suma+wejscia[i]-wejscia[i-k]))
    if (( suma > max )); then
        max=$suma
        start=$((i-k+2))
    fi
done
echo "Szczyt: $max wejsc od minuty $start"
```

Dla k=3 i 1,5,2,8,1,9,0 wynik to 18 od minuty 4. Pierwsze okno licz raz; następne = poprzednie + nowy element − stary. Dla n=20000 i k=5000: 15001 okien; naiwne sumowanie od zera to 75 005 000 dodawań, przesuwne to 5000 dodawań + 15000 par dodawanie/odejmowanie = 35 000 operacji arytmetycznych aktualizujących sumę. Złożoność O(n), nie O(n*k).

## 4. Zadania Linux 18–20

Najpierw `mkdir -p /home/student/Lab06`. Każdy skrypt zapisz osobno, np. przez `nano`, i nadaj `chmod +x`.

### 18. `/home/student/Lab06/identyfikatory.sh`

```bash
#!/bin/bash
n=0
while IFS= read -r line || [ -n "$line" ]; do
    echo "Witaj, $line!"
    n=$((n+1))
done < "$1"
echo "Gosci: $n"
```

`chmod +x /home/student/Lab06/identyfikatory.sh`

### 19. `/home/student/Lab06/raport_logow.sh`

```bash
#!/bin/bash
k=0
s=0
for f in *.log; do
    [ -f "$f" ] || continue
    n=$(wc -l < "$f")
    echo "$f: $n"
    k=$((k+1))
    s=$((s+n))
done
echo "Plikow: $k, linii: $s"
```

`chmod +x /home/student/Lab06/raport_logow.sh`. Uruchom w katalogu z logami. Brak plików → `Plikow: 0, linii: 0`.

### 20. `/home/student/Lab06/sprawdz_etykiety.sh`

```bash
#!/bin/bash
args=("$@")
n=${#args[@]}
if [ "$n" -eq 0 ]; then
    echo "Brak argumentow"
    exit 0
fi
i=0
znalezione=0
for f in "${args[@]}"; do
    i=$((i+1))
    if [ -f "$f" ]; then
        echo "$i. $f: jest"
        znalezione=$((znalezione+1))
    else
        echo "$i. $f: brak"
    fi
done
echo "Znalezione: $znalezione z $n"
```

`chmod +x /home/student/Lab06/sprawdz_etykiety.sh`

## 5. Wzory do szybkiego wyszukania (Ctrl+F)

- suma: `sum=0` → `sum=$((sum+x))` w pętli
- licznik: `n=$((n+1))`
- maksimum: pierwszy element lub bezpieczny dolny limit, aktualizuj tylko przy większym
- minimum: pierwszy element, aktualizuj tylko przy mniejszym
- parzystość: `(( x % 2 == 0 ))`
- średnia: `sum/n` po sprawdzeniu n > 0
- czas: `h*60+m`, `t/60`, `t%60`, `printf '%d:%02d\n'`
- poprzedni element: `${nums[i-1]}`
- wczytanie wejścia: `mapfile -t nums`
- argumenty: `args=("$@")`
- przerywanie: `break`; pomijanie: `continue`
- warunki liczbowe: `-lt -le -gt -ge -eq -ne`; napisy: `= != -z -n`

Uwaga dodatkowa: w arytmetyce Bash liczby z wiodącym zerem mogą być traktowane jako ósemkowe. Przykładowe dane w PDF są zapisane zwyczajnie; przy innym formacie trzeba jawnie uwzględnić podstawę 10.
