
Parece que xa vai tendo boa pinta, captura do meu repositorio ata agora:

![]( http://irocho.github.io/imaxes/fin.png )

Xa teño montado toda a infraestructura. O que me cómpre facer é ir á capeta *posts/*  e engadir ficheiros .md para que aparezan no índice do blog automaticamente:
* Lembrar o nome de ficheiro *YYYY-MM-DD-ficheiroEstupendo.md*
* Lembrar o YALM ou sexa que ten que comezar por:
```
---
layout: post
title: "Non esquecer a data correcta"
date: 2016-04-21
---
```
Como son masoca  busco a carpeta irocho.github.io/ e entro nela. Cada vez que queira gardar unha versión tecleo no terminal:

```
git add *
git commit -m "versión estupenda"
git push
git status
```