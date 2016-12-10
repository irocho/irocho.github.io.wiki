Supoñendo que sabemos algo de etiquetas de html podemos abrir un repositorio novo que se ten que chamar coma o noso nome de usuario (vai ti saber a razón) e despois crear dentro os ficheiros .html que nos pete.
Eso si... non queda outra que enlazalos a pelo poñendo ligazóns duns ós outros.

### Paseniño:

* Abrir conta en github e poñer un nome de usuario p.e. `irocho`
* crear repositorio que ten que ter o nome `irocho.github.io`
* se tal describir de que vai
* fabricar un README
* crear un ficheiro `index.html`
* Engadir código html, ver [[nota exemplo|exemplo para index.html sen jekyll ]] para `index.html`
* Commit changes
* Mellorar con CSS
* Crear ficheiro `css/main.css` ver [[nota exemplo|exemplo de main.css]] de `main.css`
* Commit changes
* Para que o .html use o .css cómpre engadir na cabeceira do `index.html`:

``` 
<!DOCTYPE html>
<html>
 <head>
  <title>i-rochiño no título da xanela</title>
  <!-- para que esta páxina empregue o ficheiro main.css -->
  <link rel="stylesheet" type="text/css" href="/css/main.css">
 </head>
 <body>
```

Xa teño a portada!!! momento de cotillear no navegador en:

`https://irocho.github.io`

 Fixen consultando esta [páxina estupenda](http://jmcglone.com/guides/github-pages/)