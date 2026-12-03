# Regex to DFA

Convertor Python de la expresii regulate la automate finite deterministe. Acceptă concatenarea, alternarea (`|`), repetarea (`*`, `+`) și elementele opționale (`?`).

## Exemplu

Primul caz inclus verifică patru șiruri pentru `a*`:

```text
Regex: a*
Postfix: a*
Running 4 tests for regex: 'a*'
  Test 1: Input: '' Expected: True Got: True [PASS]
  Test 2: Input: 'a' Expected: True Got: True [PASS]
  Test 3: Input: 'aaaa' Expected: True Got: True [PASS]
  Test 4: Input: 'b' Expected: False Got: False [PASS]
```

## Rulare

Rulează cu Python 3.6 sau mai nou, din directorul proiectului.

```sh
python3 src/main.py
```

Comanda parcurge [cazurile de test](tests/testcase.json) și verifică dacă automatul acceptă sau respinge fiecare șir conform așteptărilor.

## Etapele conversiei

1. [Expresie regulată → notație postfixată](src/regex_parser.py). Introduce concatenările explicite și ordonează operatorii.
2. [Notație postfixată → NFA](src/postfix_to_nfa.py). Construiește un automat finit nedeterminist prin construcția Thompson.
3. [NFA → DFA](src/nfa_to_dfa.py). Construiește automatul finit determinist folosind metoda submulțimilor.
