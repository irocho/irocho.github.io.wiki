

* Crear un arquivo novo que se ten que chamar  `.gitignore`  e contén esta cutre liña:

`_site/`

* Crear un arquivo novo que se ten que chamar `_config.yml` que vai ser:

```
name: i-rochiño
markdown kramdown
```

* Fabricar o directorio chamado `_layouts` e meter dentro o ficheiro `default.html` que vén sendo o que van ter en común todas as páxinas do blog:

```
<!DOCTYPE  html>
<html>
<head>
    <title>{{ page.title }}</title>
    <!-- link to main stylesheet -->
    <link rel="stylesheet" type="text/css" href="/css/main.css">
</head>
<body>
<nav>
<ul>
<li><a href="irocho.wordpress.com">Páxina principal de i-rochiño </a></li>
<li><a href="https://medium.com/irocho-en-frances">Páxina de francés</a></li>
<li><a href="/cv">CV</a></li>
<li><a href="/blog">Blog</a></li>
</ul>
</nav>
<div class="container">

{{ content }}

</div><!-- /.container -->
<footer>
<ul>
<li><a href="mailto:irocho.profe@gmail.com">correo electrónico</a></li>
<li><a href="https://github.com/irocho">github</a></li>
</ul>
</footer>
</body>
</html>
````
* Podemos empregar o esquelete anterior e modificar index.html de tal xeito que teña só o seu contido propio:
```
---
layout: default
title: index de i-rochiño
---

<div class="blurb">
<h1>Benvidos </h1>
<p>Proba de organización da loxística de i-rochiño</p>
<p>Polo de agora temos as páxinas que vedes arriba </p>
seguindo a <a href="http://jmcglone.com/guides/github-pages/"> http://jmcglone.com/guides/github-pages/</a>
</div><!-- /.blurb -->
Every time you commit a file that specifies layout: default at the top, Jekyll will magically generate the full HTML document by replacing
{{ content}}
 in_layouts/default.html with the contents of the committed file. Awesome!
```