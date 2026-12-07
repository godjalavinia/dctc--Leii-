# Date generate – Numere Prime

Datele sunt generate de notebook-ul echipei prin apelul `prime(N, N_MIN)`.

## Parametri

- `TEMA = "prime"` – selectează generatorul pentru numere prime.
- `N_MIN = 100` – prima valoare din intervalul analizat.
- `N = 300` – limita superioară până la care sunt căutate numerele prime.

## Metoda de generare

Notebook-ul folosește ciurul lui Eratostene pentru a determina numerele
prime până la 300. Pentru fiecare valoare `x` selectată între 100 și 300,
calculează câte numere prime sunt mai mici sau egale cu `x` și compară
acest număr cu `x / ln(x)` și cu `Li(x)`.

Valorile lui `x` sunt alese pornind de la 200 de puncte distribuite
geometric. Se adaugă puterile lui 10 din interval și se elimină valorile
duplicate. Tabelul rezultat are 173 de rânduri.

## Coloane

| Coloană | Semnificație |
|---|---|
| `x` | Valoarea la care se face comparația |
| `pi` | Numărul de numere prime mai mici sau egale cu `x` |
| `x_ln_x` | Valoarea expresiei `x / ln(x)` |
| `Li` | Valoarea integralei logaritmice, aproximată prin regula trapezelor |
