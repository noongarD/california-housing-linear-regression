# Regresja liniowa - California Housing

Anonimowy projekt porównujący regresję liniową wykorzystującą wszystkie cechy
zbioru California Housing z modelami opartymi na pojedynczych zmiennych.

## Uruchomienie

```bash
python -m pip install -r requirements.txt
jupyter notebook regresja_liniowa.ipynb
```

Przy pierwszym uruchomieniu `scikit-learn` pobierze publiczny zbiór California
Housing.

## Zawartość

- `regresja_liniowa.ipynb` - notebook z analizą i wynikami,
- `raport_regresja_liniowa.pdf` - anonimowy raport z kodem i wykresami.

## Zakres analizy

- podział danych na zbiory uczący i testowy,
- wielowymiarowa regresja liniowa wykorzystująca osiem cech,
- obliczenie metryk MAE i MSE,
- jednowymiarowe modele dla każdej cechy,
- wykresy danych i prostych regresji,
- porównanie jakości modeli oraz wnioski.
