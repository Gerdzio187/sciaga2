# Bash 5.2 – zmienne, argumenty, warunki

Źródło: `5-2-zadania.pdf` (20 stron). Skrót tutorialu + autorskie rozwiązania wszystkich kroków 2–16. To Bash, nie C.

## 1. Szybka składnia

```bash
#!/bin/bash
# komentarz
x=10                      # bez spacji wokół =
imie=Ola
echo "Czesc, $imie"        # Czesc, Ola
echo 'Czesc, $imie'        # Czesc, $imie (dosłownie)
echo "$((x + 2))"         # obliczenie: 12
n=$(wc -l < plik.txt)      # wynik polecenia do zmiennej
read imie                 # jedna linia, wewnętrzne spacje zachowane
read a b                  # pierwsze słowo do a, reszta do b
read -p "Wiek: " wiek      # pytanie (nie stosuj w automatycznych zadaniach)
```

`$(( ))` liczy; `$( )` uruchamia polecenie. Operatory: `+ - * / %`. Dzielenie całkowite obcina ułamek w stronę zera: `7/3=2`, `7%3=1`.

### Argumenty i uruchomienie

| Zapis | Znaczenie |
|---|---|
| `$0` | nazwa skryptu |
| `$1`, `$2` | pierwszy, drugi argument |
| `$#` | liczba argumentów |
| `"$@"` | wszystkie argumenty osobno (zachowuje spacje) |

`./show.sh red "dark blue"` → `$#` = 2, `$2` = dark blue.

```bash
nano show.sh           # Ctrl+O, Enter, Ctrl+X
chmod +x show.sh
./show.sh red blue
bash show.sh red blue  # alternatywa bez chmod
printf 'Ola\n' | ./show.sh
```

### Warunki

```bash
if [ "$n" -lt 10 ]; then
    echo "male"
elif [ "$n" -eq 10 ]; then
    echo "dziesiec"
else
    echo "duze"
fi
```

| Liczby | Znaczenie | Pliki i tekst | Znaczenie |
|---|---|---|---|
| `-lt` | < | `-f "$plik"` | zwykły plik istnieje |
| `-le` | <= | `-s "$plik"` | istnieje i niepusty |
| `-gt` | > | `-z "$x"` | pusty tekst |
| `-ge` | >= | `-n "$x"` | niepusty tekst |
| `-eq` | = | `"$a" = "$b"` | równe teksty |
| `-ne` | != | `"$a" != "$b"` | różne teksty |

Negacja: `if [ ! -f "$plik" ]; then ...`. Łączenie: `[ warunek ] && [ warunek ]` (i), `||` (lub). **Spacje wokół `[` i `]` obowiązkowe!** Cytuj zmienne.

### Pliki, aliasy, terminal

```bash
bash --version | head -n 1
cd ~; pwd
ls -a                     # też ukryte pliki
alias hi='echo Hello'     # tymczasowo
echo "alias hi='echo Hello'" >> ~/.bashrc
source ~/.bashrc           # wczytaj zmiany
type hi
```

| Polecenie | Znaczenie |
|---|---|
| `touch plik` | utwórz pusty, jeśli nie istnieje |
| `cat plik` | pokaż zawartość |
| `echo "tekst" > plik` | nadpisz plik |
| `echo "tekst" >> plik` | dopisz na końcu |
| `cat > plik` | zapisz pozostałe standardowe wejście |
| `wc -l < plik` | liczba znaków nowej linii, bez nazwy pliku |
| `wc -w < plik` | liczba słów |
| `wc -c < plik` | liczba bajtów, również nowe linie |
| `tail -n 1 plik` | ostatnia linia |
| `whoami` | nazwa użytkownika |

Przykład z tutorialu: `read title` zabiera pierwszą linię, `cat > body.txt` zapisuje pozostałe, `echo "Title: $title" > note.txt`, `echo "Lines: $(wc -l < body.txt)" >> note.txt`, `cat note.txt`.

## 2. Odpowiedzi do zadań zamkniętych

- Krok 2: kolejno `2`, `1`, `4`, `21`, `ab`. W PDF ostatni wiersz to dosłownie `echo ab`, więc żadna z liczbowych opcji nie jest poprawna; gdyby chodziło o `echo $a$b`, wynik byłby `73`.
- Krok 3: `3` (argument `"b c"` jest jeden).
- Krok 4: `1-B, 2-D, 3-E, 4-C, 5-A, 6-F`.
- Krok 5: kod poniżej.
- Krok 6 (quiz): `1-C, 2-B, 3-B, 4-C, 5-B, 6-C`.

```bash
read -p "Wiek: " wiek
if [ "$wiek" -ge 18 ]; then
    echo "dorosly"
else
    echo "niepelnoletni"
fi
```

## 3. Zadania programistyczne 7–13

Każdy blok to osobne rozwiązanie. Jeśli platforma ma już `#!/bin/bash`, nie dodawaj go ponownie. Nie wypisuj własnych pytań ani dodatkowych komunikatów.

### 7. Powitanie

```bash
read imie
echo "Witaj, $imie!"
```

`Anna Maria` → `Witaj, Anna Maria!`. Apostrofy wypisałyby dosłownie `$imie`.

### 8. Kalkulator

```bash
read a
read b
echo "Suma: $((a+b))"
echo "Roznica: $((a-b))"
echo "Iloczyn: $((a*b))"
echo "Iloraz: $((a/b))"
```

### 9. Porównanie temperatur

```bash
read wczoraj
read dzis
if [ "$dzis" -gt "$wczoraj" ]; then
    echo "Cieplej o $((dzis-wczoraj))"
elif [ "$dzis" -lt "$wczoraj" ]; then
    echo "Zimniej o $((wczoraj-dzis))"
else
    echo "Bez zmian"
fi
```

### 10. Menu – liczba linii, słów, bajtów

```bash
read opcja
cat > dane.txt
if [ "$opcja" = 1 ]; then
    echo "Linie: $(wc -l < dane.txt)"
elif [ "$opcja" = 2 ]; then
    echo "Slowa: $(wc -w < dane.txt)"
elif [ "$opcja" = 3 ]; then
    echo "Znaki: $(wc -c < dane.txt)"
else
    echo "Nieznana opcja"
fi
```

### 11. Sprawdzenie hasła

```bash
read haslo
read powtorzenie
if [ -z "$haslo" ]; then
    echo "Haslo nie moze byc puste"
elif [ "$haslo" != "$powtorzenie" ]; then
    echo "Hasla sa rozne"
else
    echo "Haslo zmienione"
fi
```

### 12. Ocena temperatury do pliku

```bash
read temp
if [ "$temp" -lt 0 ]; then
    ocena=mroz
elif [ "$temp" -le 15 ]; then
    ocena=chlodno
else
    ocena=cieplo
fi
echo "$temp: $ocena" > ocena.txt
cat ocena.txt
```

### 13. Rok przestępny

```bash
read rok
if (( rok % 400 == 0 || (rok % 4 == 0 && rok % 100 != 0) )); then
    dni=29
else
    dni=28
fi
echo "Luty $rok: $dni dni"
```

2000 i 2024 → 29; 1900 i 2026 → 28.

## 4. Zadania Linux 14–16

### 14. Alias i powitanie w `.bashrc`

Polecenia w terminalu (dopisz tylko raz, nie nadpisuj ustawień IT):

```bash
echo "alias dfh='df -h'" >> /home/student/.bashrc
echo 'echo "Serwer mag-17: logi aplikacji w /var/log/magazyn"' >> /home/student/.bashrc
```

### 15. Sprawdź plik

`mkdir -p /home/student/Lab05`, `nano /home/student/Lab05/sprawdz_plik.sh`:

```bash
#!/bin/bash
if [ -f "$1" ]; then
    echo "Plik gotowy do wysylki, kod 417"
else
    echo "Brak pliku do wysylki, kod 417"
fi
```

`chmod +x /home/student/Lab05/sprawdz_plik.sh`

### 16. Analityk raportu

`nano /home/student/Lab05/analityk.sh`:

```bash
#!/bin/bash
if [ ! -f "$1" ]; then
    echo "Nie znaleziono raportu, import wstrzymany"
elif [ ! -s "$1" ]; then
    echo "Raport jest pusty, import wstrzymany"
else
    echo "Linie: $(wc -l < "$1")"
    echo "Slowa: $(wc -w < "$1")"
    echo "Znaki: $(wc -c < "$1")"
fi
```

`chmod +x /home/student/Lab05/analityk.sh`

Najpierw sprawdzaj istnienie, potem rozmiar: brakujący plik też nie spełnia `-s`. Nazwy w cudzysłowie obsługują spacje.

## 5. Najczęstsze błędy

`x = 10` zamiast `x=10`; `[-f plik]` zamiast `[ -f plik ]`; `echo '$x'` gdy potrzebna wartość; `>` zamiast `>>`; `-eq` dla tekstów; brak `fi`; dodatkowe komunikaty w rozwiązaniu automatycznym. `wc -l` liczy znaki nowej linii, niekoniecznie wszystkie rekordy bez końcowego LF.
