Suxerencia: fago un push na _master_ e resulta que Travis peta. Podo fabricar unha nova póla, facer alí os cambios:
```
git checkout -b travis-peta
git add -A
git commit -m "Vou modificando"
git push -u origin travis-peta
```
Así varias veces, cando parece que Travis deixa de dar a lata e non hai erros mesturo o da nova póla _travis-peta_ coa _master_