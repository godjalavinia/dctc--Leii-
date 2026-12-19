---
layout: default
title: Numere prime
---

# Numere prime

**Echipa Leii** — Hales Roberto Adrian, Godja Lavinia, Chiuzbăian David și Cîmpean Roxana Nicoleta · Matematică informatică și Informatică, anul I · UTCN CUNBM

## Întrebarea studiului

Cum putem identifica numerele prime și analiza distribuția lor într-un interval de numere naturale?

## Datele

Am generat datele în notebook-ul echipei folosind ciurul lui Eratostene. Pentru valori ale lui x între 100 și 300, am calculat câte numere prime sunt mai mici sau egale cu x și am comparat rezultatele cu estimările x/ln(x) și Li(x). [Datele generate (CSV)](https://github.com/godjalavinia/dctc--Leii-/blob/main/data/date-generate.csv)

## Rezultatul principal

![Comparația numărului de prime cu cele două estimări la x = 100, 200 și 300](figura-1.png)

Graficul arată că există 25 de numere prime până la 100, 46 până la 200 și 62 până la 300. Dintre cele două estimări, Li(x) este mai apropiată de valoarea exactă la x = 200 și x = 300, iar x/ln(x) este mai apropiată la x = 100. Comparația se limitează la cele trei valori din grafic.

## Materiale

- [Raportul (PDF)](https://github.com/godjalavinia/dctc--Leii-/blob/main/report/raport.pdf)
- [Notebook-ul reproductibil în Colab](https://colab.research.google.com/github/godjalavinia/dctc--Leii-/blob/main/notebooks/analiza.ipynb)
- [Depozitul GitHub](https://github.com/godjalavinia/dctc--Leii-)

## Contribuții

### Hales Roberto Adrian

Am lucrat la notebook-ul de explorare pentru proiectul Numere Prime. Am rulat analiza în Colab și am încărcat notebook-ul în depozitul echipei..

### Godja Lavinia

Am revizuit modificările aduse notebook-ului comun și paginii proiectului Numere Prime. Am aprobat și am îmbinat în ramura main pull request-urile pentru notebook și pentru pagina T6.

### Chiuzbăian David

Am reformulat întrebarea studiului în README pentru a preciza că proiectul urmărește identificarea numerelor prime și analiza distribuției lor într-un interval de numere naturale.De asemenea, în calitate de responsabil de raport, am coordonat structurarea documentației și am integrat în repository rezultatele și modificările propuse de echipă prin pull request-uri.


### Cîmpean Roxana Nicoleta

Am organizat prima întâlnire a echipei și am creat subfolderele depozitului. Pentru proiectul Numere Prime, am pregătit notebook-ul comun și am adăugat graficele și datele generate. Am completat și pagina proiectului pentru T6.
