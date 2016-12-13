![Pólas en git](https://styde.net/wp-content/uploads/2015/04/ramificaciones-git.png)
[Biblia de git](https://git-scm.com/book/es/v2/Ramificaciones-en-Git-Procedimientos-B%C3%A1sicos-para-Ramificar-y-Fusionar)

Para saber a póla na que estou:
```
 git branch
```

Fabricar a póla _ramita_
```
git branch ramita
```
Ir a _ramita_
```
git checkout ramita
```
Versión abreviada dos dous pasos anteriores:
```
git checkout -b ramita
```

Para ver as modificacións que vou facendo:
```
git status
```
Volver a _master_
```
git checkout master
```
Traer a _master_ os cambios que fixen en _ramita_
```
git merge ramita
```
Subir o merge:
```
git push origin master
```






