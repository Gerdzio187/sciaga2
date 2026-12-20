#!/bin/bash

godziny=(2 1 2 1)
minuty=(0 45 5 70)

# Zadanie 1
najdluzszy() {
    local max=0
    local i t

    for ((i=0; i<${#godziny[@]}; i++)); do
        if (( minuty[i] > 59 )); then
            continue
        fi

        t=$((60 * godziny[i] + minuty[i]))

        if (( t > max )); then
            max=$t
        fi
    done

    printf "%d:%02d\n" "$((max / 60))" "$((max % 60))"
}

# Zadanie 2
sprawdz() {
    local i=0

    while (( i < ${#minuty[@]} )); do
        if (( minuty[i] > 59 )); then
            echo "Znaleziono niepoprawny czas"
            return
        fi
        ((i++))
    done

    echo "Wszystkie czasy są poprawne"
}

# Zadanie 3
if (( ${#godziny[@]} > 0 &&
      ${#minuty[@]} > 0 &&
      ${#godziny[@]} == ${#minuty[@]} )); then

    najdluzszy
    sprawdz

else
    echo "Błąd: tablice są puste lub mają różne długości"
    exit 1
fi