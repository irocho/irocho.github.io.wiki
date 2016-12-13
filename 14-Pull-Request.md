Un pull request é unha petición para integrar as nosas propostas ou cambios de código a un proyecto.


[Copio de aquí](https://styde.net/pull-request-en-github/)
Cuando trabajas en un proyecto propio tal vez te baste con crear una nueva rama en el repositorio, hacer algunos cambios y posteriormente hacer un `merge` de esta rama en la rama _master_, por ejemplo puedes trabajar en crear el home de tu aplicación en una rama llamada “front-page” y una vez terminado, puedes incluirla en la rama master con
```
git merge front-page
```
 If you’re following a GitHub workflow using pull requests this can be a great way to make sure that everything which goes into the master branch is already tested.

Ou sexa, fago un push no master e resulta que Travis peta. Podo fabricar unha nova póla, facer alí os cambios e cando Travis deixe de dar a lata mesturo o da nova póla coa _master_


Un pull request es una petición que el propietario de un fork de un repositorio hace al propietario del repositorio original para que este último incorpore los commits que están en el fork

```
git checkout -b travis-setup
git add -A
git commit -m "Added file"
git push -u origin travis-setup
```