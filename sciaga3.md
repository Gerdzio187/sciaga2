# Ściąga 3 — Bash 7.2: funkcje, kody wyjścia, rekurencja

Źródło: `7-2-zadania.pdf` (32 strony). Zawiera skrót teorii, odpowiedzi do ćwiczeń oraz rozwiązania kroków 8–20.

**Szybkie szukanie (Ctrl+F):** case, return, exit, local, source, shift, rekurencja, ticket_label, file_kind, is_postcode, draw_bar, stats, gross, disk_status, digital_root, tiles, show, bilet, zlicz, licz_pliki.

## 1. Najważniejsza składnia (teoria, strony 1–11)

| Zapis | Znaczenie |
|---|---|
| `#!/bin/bash` | interpreter skryptu |
| `chmod +x skrypt.sh` | nadaje prawo wykonania |
| `./skrypt.sh a b` | uruchamia skrypt z argumentami |
| `$1`, `$2` | pierwszy i drugi argument aktualnej funkcji/skryptu |
| `$#` | liczba argumentów |
| `"$@"` | wszystkie argumenty osobno, zachowuje spacje |
| `shift` | usuwa pierwszy argument i przesuwa pozostałe |
| `local x=$1` | zmienna lokalna funkcji |
| `$(polecenie)` | przechwytuje stdout jako tekst (podpowłoka) |
| `$((a+b))` | obliczenia całkowite |
| `return N` | kończy funkcję kodem N (0–255) |
| `exit N` | kończy cały skrypt kodem N |
| `$?` | kod ostatniego polecenia, odczytuj od razu |
| `a && b` | wykonaj b, jeśli a zwróci 0 |
| `a \|\| b` | wykonaj b, jeśli a zwróci kod różny od 0 |
| `source ./lib.sh` | wczytaj definicje do bieżącej powłoki |
| `bash -x skrypt.sh` | śledzenie wykonywanych poleceń, stderr |
| `2>&1` | dołącz stderr do stdout |
| `[ -f "$p" ]` | zwykły plik |
| `[ -d "$p" ]` | katalog |
| `[ -z "$x" ]` / `[ -n "$x" ]` | tekst pusty / niepusty |
| `-eq -ne -lt -le -gt -ge` | =, ≠, <, ≤, >, ≥ dla liczb |
| `declare -A memo` | tablica asocjacyjna |

### case — wybór według wzorca

```bash
case "$1" in
    y|yes) echo agree ;;
    n|no) echo disagree ;;
    [0-9]) echo 'one digit' ;;
    [0-9][0-9]) echo 'two digits' ;;
    *) echo unknown ;;
esac
```

`*` oznacza dowolny ciąg znaków, `?` dokładnie jeden znak, `[0-9]` jedną cyfrę. `|` rozdziela alternatywy. Wygrywa pierwsza pasująca gałąź; wzorzec obejmuje cały napis. `[0-9]*` oznacza napis zaczynający się cyfrą, a niekoniecznie samą liczbę.

### Funkcje: wynik i kod wyjścia to dwie różne rzeczy

```bash
square() {
    local n=$1
    echo $((n*n))
}

is_even() {
    [ $(($1 % 2)) -eq 0 ]
}

x=$(square 4)          # x=16
if is_even 4; then
    echo 'parzysta'
fi
```

- Definicję umieść przed wywołaniem. Wywołanie: `square 4`, nie `square(4)`.
- `return 8` NIE wypisuje liczby 8. `x=$(funkcja)` przechwytuje tylko stdout.
- Funkcja bez jawnego `return` zwraca kod ostatniego polecenia.
- Kod 0 = sukces/prawda; niezerowy = niepowodzenie/fałsz.
- `local i` chroni licznik zewnętrznej pętli. Bash ma dynamiczny zakres zmiennych lokalnych.
- `$(...)` uruchamia podpowłokę: zmiany zmiennych i tablic nie wrócą do rodzica. Do zachowania globalnego `RESULT` wywołaj funkcję bez `$()`.
- `source` wykonuje plik w bieżącej powłoce; ścieżka względna jest względem bieżącego katalogu, nie położenia skryptu.

### Rekurencja — funkcja woła samą siebie

Zawsze potrzebujesz warunku stopu i zmniejszenia problemu.

```bash
fact() {
    if [ "$1" -le 1 ]; then
        echo 1
        return
    fi
    local rest
    rest=$(fact $(($1-1)))
    echo $(($1*rest))
}
fact 4  # 24
```

Rekurencja po argumentach (bez pętli):

```bash
show_all() {
    if [ "$#" -eq 0 ]; then return; fi
    echo "Item: $1"
    shift
    show_all "$@"
}
show_all red 'dark blue'
```

Fibonacci: F(0)=0, F(1)=1, F(n)=F(n-1)+F(n-2). Bez pamięci `fib(20)=6765` wymaga 21891 wywołań; z memoizacją według PDF tylko 39. `fib(90)=2880067194370816120`. Wzorzec memoizacji znajdziesz w zadaniu **tiles** niżej (inne wartości bazowe).

Przejście katalogów: pętla `for entry in "$1"/*` oraz rekurencja dla katalogu (`-d`). Zawsze cytuj ścieżki. Przy braku dopasowań glob pozostaje tekstem, więc sprawdzaj istnienie pliku/katalogu albo włącz `shopt -s nullglob`. Wcięcie można wypisać przez `printf '%*s' "$((2*depth))" ''`.

## 2. Odpowiedzi do kroków 2–7 (strony 11–15)

**Krok 2:** 15 znaków `x` (1+2+4+8; wypisywanie przed warunkiem stopu).

**Krok 3 — tabelaryczne:** a.txt istnieje, b.txt nie istnieje.

| Polecenie | Wynik |
|---|---|
| `[ -f a.txt ] && echo A` | A |
| `[ -f b.txt ] && echo A` | nic |
| `[ -f b.txt ] \|\| echo B` | B |
| `[ -f a.txt ] \|\| echo B` | nic |
| `[ -f b.txt ] && echo A; echo B` | B |

**Krok 4:** `number` — `2024.txt` pasuje do pierwszego wzorca `[0-9]*`.

**Krok 5:** kolejność `in 3`, `in 2`, `in 1`, `out 1`, `out 2`, `out 3`. W kolejności wierszy tabeli PDF wpisz: 4, 2, 6, 1, 5, 3.

**Krok 6:** brak treści zadania w PDF; nie można podać odpowiedzi.

**Krok 7 — quiz:** 1 C, 2 A, 3 D, 4 B, 5 A, 6 B, 7 C.

1. Wywołanie przed definicją powoduje `command not found`, ale zwykły Bash kontynuuje i wypisze `Hello, Ann`.
2. Argumenty funkcji są osobne: `[]`, `[blue]`.
3. `$(count)` przechwytuje obie linie; wewnętrzny znak nowej linii zostaje w cudzysłowie.
4. `return 8` nie daje stdout, więc `[]`.
5. Ślad `bash -x` idzie na stderr; plik ma tylko `a.txt exists`.
6. Najpierw `++ echo a b c`, potem `+ words='a b c'`, `+ echo 'Words: a b c'`, `Words: a b c`.
7. Po zakończeniu gałęzi `notes/art/old` następuje `notes/math`.

## 3. Zadania programistyczne 8–17 — gotowe funkcje

**WAŻNE:** w zadaniach 8–17 platforma sama dokleja program główny. Wklej tylko kod funkcji z odpowiedniego kroku (oraz deklarację memo dla tiles, jeśli nie ma jej już w kodzie startowym). Nie dodawaj własnego `read`, komunikatów testowych ani programu głównego. W krokach 15–17 pętle `for`, `while`, `until`, `select` są zakazane.

### Krok 8 — ticket_label (etykieta zgłoszenia)

```bash
ticket_label() {
    printf '#%s (%s)\n' "$1" "$2"
}
```

Test: `ticket_label 7 'ops team'` → `#7 (ops team)`. Cytowanie zachowuje wielokrotne spacje. Niecytowane rozwinięcie w zwykłym poleceniu może je rozdzielić na argumenty.

### Krok 9 — file_kind (rozszerzenia plików)

```bash
file_kind() {
    case "$1" in
        *.tar.gz|*.tgz|*.zip) echo archive ;;
        *.jpg|*.jpeg|*.png|*.gif) echo image ;;
        *.txt|*.md|*.pdf) echo document ;;
        *.sh|*.py) echo script ;;
        *) echo other ;;
    esac
}
```

`backup.tar.gz` → archive; `notes.txt.sh` → script; `PHOTO.JPG` → other. Wzorzec `*.txt` musi pasować do końca całej nazwy. Nazwę i dwukropek wypisuje platforma, nie funkcja.

### Krok 10 — is_postcode (kod pocztowy dd-ddd)

```bash
is_postcode() {
    case "$1" in
        [0-9][0-9]-[0-9][0-9][0-9]) return 0 ;;
        *) return 1 ;;
    esac
}
```

`80-123` i `00-950` → kod 0; `80123`, `80-1234` i pusty napis → kod 1. Funkcja nic nie wypisuje. `if is_postcode "$code"` sprawdza kod wyjścia bez `[ ]`.

### Krok 11 — draw_bar (słupek obciążenia)

```bash
draw_bar() {
    local name=$1 value=$2 i
    printf '%s |' "$name"
    for ((i=0; i<value/10; i++)); do
        printf '#'
    done
    printf ' %s%%\n' "$value"
}
```

`draw_bar web1 47` → `web1 |#### 47%`; `draw_bar db 5` → `db | 5%`. Bez `local i` zewnętrzna pętla może przeskoczyć wiersze lub działać błędnie: jeśli funkcja zostawi i=4, kolejny obrót zacznie od i=5.

### Krok 12 — stats (liczba, minimum, maksimum)

```bash
stats() {
    if [ "$#" -eq 0 ]; then
        echo 0
        return
    fi
    local min=$1 max=$1 x
    for x in "$@"; do
        if [ "$x" -lt "$min" ]; then min=$x; fi
        if [ "$x" -gt "$max" ]; then max=$x; fi
    done
    echo "$# $min $max"
}
```

`stats 4 -2 7` → `3 -2 7`; `stats` → `0`; `stats -5 -3` → `2 -5 -3`. Start maksimum od 0 dałby błędny wynik dla samych liczb ujemnych.

### Krok 13 — gross, money, invoice_line (faktura)

```bash
gross() {
    echo $(( ($1*(100+$2)+50)/100 ))
}

money() {
    printf '%d.%02d\n' "$(($1/100))" "$(($1%100))"
}

invoice_line() {
    local name=$1 qty=$2 net=$3 vat=$4 unit total
    unit=$(gross "$net" "$vat")
    total=$((qty*unit))
    printf '%s %s x %s = %s\n' "$name" "$qty" "$(money "$unit")" "$(money "$total")"
}
```

`invoice_line pen 3 1999 23` → `pen 3 x 24.59 = 73.77`.
`invoice_line bread 2 450 5` → `bread 2 x 4.73 = 9.46`.
Dodanie 50 przed dzieleniem przez 100 zaokrągla dodatnią cenę do grosza. Wartość pozycji wynika z już zaokrąglonej ceny sztuki; zaokrąglenie całej pozycji mogłoby dać inny wynik. `%02d` wymusza dwie cyfry groszy.

### Krok 14 — disk_status (kody stanu dysku)

```bash
disk_status() {
    local used=$1 total=$2 percent
    if [ "$total" -eq 0 ]; then return 3; fi
    percent=$((used*100/total))
    if [ "$percent" -lt 80 ]; then
        return 0
    elif [ "$percent" -lt 95 ]; then
        return 1
    else
        return 2
    fi
}
```

0 = OK (<80%), 1 = WARNING (80–94%), 2 = CRITICAL (>=95%), 3 = INVALID (pojemność 0). Najpierw sprawdź zero, żeby nie dzielić przez zero. Funkcja nic nie wypisuje. Odczyt `$?` natychmiast po wywołaniu, bo kolejne polecenie zmienia kod.

### Krok 15 — digital_root + digit_sum (rekurencja bez pętli)

```bash
digit_sum() {
    local n=$1 rest
    if [ "$n" -lt 10 ]; then
        echo "$n"
        return
    fi
    rest=$(digit_sum "$((n/10))")
    echo $((n%10+rest))
}

digital_root() {
    local n=$1 steps=$2 sum
    if [ "$n" -lt 10 ]; then
        echo "$n $steps"
        return
    fi
    sum=$(digit_sum "$n")
    digital_root "$sum" "$((steps+1))"
}
```

`digital_root 9875 0` → `2 3` (9875 → 29 → 11 → 2). `digital_root 7 0` → `7 0`; `digital_root 199 0` → `1 3`. W tej wersji digit_sum dla 9875 ma 4 zagnieżdżone wywołania (9875, 987, 98, 9).

### Krok 16 — tiles (rekurencja z memoizacją, globalny RESULT)

```bash
declare -A memo

tiles() {
    local n=$1 first
    if [ "$n" -le 1 ]; then
        RESULT=1
        return
    fi
    if [ -n "${memo[$n]}" ]; then
        RESULT=${memo[$n]}
        return
    fi
    tiles "$((n-1))"
    first=$RESULT
    tiles "$((n-2))"
    RESULT=$((first+RESULT))
    memo[$n]=$RESULT
}
```

Test lokalny: `tiles 4; echo "$RESULT"` → 5; dla 10 → 89; dla 90 → 4660046610375530309. Warunki stopu: tiles(0)=tiles(1)=1. Nie używaj `$(tiles ...)` — zmiany memo i RESULT znikną. `first` musi być lokalne, bo kolejne wywołanie nadpisuje RESULT. Funkcja nic nie wypisuje, platforma wypisuje n i RESULT.

### Krok 17 — show (drzewo zespołów, rekurencja bez pętli)

```bash
team_size() {
    local person=$1 sub
    # Celowo bez cudzysłowu: lista imion ma się rozdzielić.
    sub=$(sum_teams ${children[$person]})
    echo $((1+sub))
}

sum_teams() {
    if [ "$#" -eq 0 ]; then
        echo 0
        return
    fi
    local first rest
    first=$(team_size "$1")
    shift
    rest=$(sum_teams "$@")
    echo $((first+rest))
}

show_children() {
    local depth=$1
    shift
    if [ "$#" -eq 0 ]; then return; fi
    show "$1" "$depth"
    shift
    show_children "$depth" "$@"
}

show() {
    local person=$1 depth=$2 size
    size=$(team_size "$person")
    printf '%*s%s (%s)\n' "$((depth*2))" '' "$person" "$size"
    show_children "$((depth+1))" ${children[$person]}
}
```

Tablicę `children` deklaruje i wypełnia platforma. Nie dodawaj własnego programu głównego. Każda osoba liczy się do własnego zespołu. Kolejność to osoba, a następnie całe poddrzewa jej pracowników w kolejności z wejścia. Rozdzielanie listy bez cudzysłowu jest tu zamierzone (imiona w danych to pojedyncze słowa); dla dowolnych imion zawierających znaki glob można wyłączyć globbing przez `set -f` w środowisku testowym.

Przykład wyniku:

```text
ceo (5)
  cto (3)
    dev1 (1)
    dev2 (1)
  cfo (1)
```

Jeśli show liczy zespół każdej osoby od nowa, liść na głębokości d jest liczony d+1 razy (raz dla każdego przodka i dla siebie).

## 4. Zadania Linux 18–20 (strony 31–32)

Tu pisz pełne skrypty w konkretnych ścieżkach. Najpierw w terminalu:

```bash
mkdir -p /home/student/Lab07
cd /home/student/Lab07
```

`nano nazwa.sh`: wklej kod, Ctrl+O, Enter, Ctrl+X. Potem `chmod +x nazwa.sh`. Możesz też uruchamiać `bash nazwa.sh ...`.

### Krok 18 — bilet.sh

Plik `/home/student/Lab07/bilet.sh`:

```bash
#!/bin/bash
if [ "$#" -eq 0 ]; then
    echo 'Podaj rodzaj biletu'
    exit 2
fi
case "$1" in
    normalny) echo 'Bilet normalny: 28 zl' ;;
    ulgowy|student) echo 'Bilet ulgowy: 19 zl' ;;
    senior) echo 'Bilet senior: 16 zl' ;;
    grupa*) echo 'Bilet grupowy: 15 zl' ;;
    *) echo "Nieznany rodzaj biletu: $1"; exit 1 ;;
esac
exit 0
```

Test `./bilet.sh student` → `Bilet ulgowy: 19 zl` (kod 0). `./bilet.sh vip` → `Nieznany rodzaj biletu: vip` (kod 1). Bez argumentu kod 2. Dwa kolejne `echo $?` po vip dadzą 1 i 0, bo pierwsze echo też jest poleceniem i się udało.

### Krok 19 — narzedzia.sh + zlicz.sh (source, grep, kod wyjścia)

Plik `/home/student/Lab07/narzedzia.sh` (biblioteka, nic nie wypisuje przy source):

```bash
#!/bin/bash
policz_wystapienia() {
    if [ -z "$1" ]; then
        echo 'Pusty wzorzec'
        return 1
    fi
    if [ ! -f "$2" ]; then
        echo "Brak pliku: $2"
        return 2
    fi
    grep -c -- "$1" "$2"
    return 0
}
```

Plik `/home/student/Lab07/zlicz.sh`:

```bash
#!/bin/bash
source /home/student/Lab07/narzedzia.sh
wynik=$(policz_wystapienia "$1" "$2")
kod=$?
if [ "$kod" -eq 0 ]; then
    echo "$2 -> $wynik wystapien"
else
    echo "$wynik"
fi
exit "$kod"
```

`grep -c` liczy **linie** zawierające wzorzec, nie każde wystąpienie słowa. Przy braku dopasowań wypisuje 0, ale zwraca 1, dlatego funkcja jawnie kończy się kodem 0. Użyto zwykłych wzorców grep (wyrażeń regularnych), zgodnie z przykładem z PDF. Kod dla konkretnego pliku z serwisu zależy od zawartości tego pliku (nie ma jej w PDF). Ścieżka `source` jest pełna, żeby skrypt działał z każdego katalogu. `--` chroni przed interpretacją wzorca zaczynającego się od myślnika jako opcji.

### Krok 20 — licz_pliki.sh (rekurencyjne liczenie plików)

Plik `/home/student/Lab07/licz_pliki.sh`:

```bash
#!/bin/bash
zlicz_pliki() {
    local entry count=0 sub
    for entry in "$1"/*; do
        if [ -f "$entry" ]; then
            count=$((count+1))
        elif [ -d "$entry" ]; then
            sub=$(zlicz_pliki "$entry")
            count=$((count+sub))
        fi
    done
    echo "$count"
}

if [ ! -d "$1" ]; then
    echo "Brak katalogu: $1"
    exit 1
fi
n=$(zlicz_pliki "$1")
echo "Plikow: $n"
if [ "$n" -le 100 ]; then
    echo 'Katalog lekki'
else
    echo 'Uwaga: ponad 100 plikow'
fi
exit 0
```

Nie używamy find, ls -R, tree ani du. Zwykłe pliki liczą się na każdej głębokości, katalogi nie. Pusty katalog daje 0. Nazwy ze spacjami działają dzięki cudzysłowom. Kod jest przeznaczony dla zwykłego drzewa katalogów bez cyklicznych dowiązań; ukrytych plików nie ma w danych sprawdzarki.

Po zapisaniu wszystkich plików:

```bash
chmod +x /home/student/Lab07/{bilet,zlicz,licz_pliki}.sh
/home/student/Lab07/licz_pliki.sh /home/student/studio
/home/student/Lab07/licz_pliki.sh /home/student/archiwum
```

Według PDF studio ma 9 plików → `Katalog lekki`, archiwum 104 → `Uwaga: ponad 100 plikow`. Liczba wywołań funkcji to liczba odwiedzonych katalogów wraz z korzeniem; nie wynika z samej liczby plików. Aby sprawdzić konkretny katalog, można wykonać lokalnie `bash -x /home/student/Lab07/licz_pliki.sh /home/student/studio` i prześledzić wywołania.

## 5. Ostatnie przypomnienie

- `echo` / `printf` = tekst wyniku; `return` = status funkcji; `exit` = status całego skryptu.
- Zawsze `local` dla liczników i pomocniczych zmiennych; `"$@"` dla listy argumentów.
- `case` kończy się `esac`, gałąź `;;`; `if` kończy się `fi`; pętla `done`.
- W `[ ... ]` muszą być spacje. Przypisanie `x=5` nie ma spacji przy `=`.
- Minimum i maksimum zaczynaj od pierwszej liczby, nie od zera.
- Rekurencja: warunek stopu, mniejszy problem, wynik. Memoizacja: globalna tablica i bez podpowłoki przy jej modyfikowaniu.
- W zadaniach 8–17 wklej tylko funkcje. W 15–17 żadnych pętli. W 18–20 pełny skrypt z shebangiem i właściwa ścieżka.
