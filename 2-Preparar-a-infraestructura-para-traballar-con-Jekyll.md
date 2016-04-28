Comezamos pola pinta xeral que van ter todas as páxinas do blog.

###Ingredientes:
* ficheiro _config.yml
* directorio _layouts
* ficheiro defaults.html
* index.html do blog
* ficheiro .gitignore

### Moi paseniño: 

* Crear un arquivo novo que se ten que chamar `_config.yml` que vai ser:

```
name: i-rochiño
markdown kramdown
```

* Fabricar o directorio chamado `_layouts` e meter dentro o ficheiro `default.html` Aquí determinamos o que van ter en común todas as páxinas do blog: unha liña a modo de barra de navegación e un pe de páxina:

```
<!DOCTYPE html>
<html>
	<head>
	<title>{{ page.title }}</title>
		<!-- link to main stylesheet -->
		<link rel="stylesheet" type="text/css" href="/css/main.css">
	</head>
	<body>
		<img src="/imaxes/logo.png" alt="" />
		<hr>
		<nav>
    		<ul>
        		<li><a href="irocho.wordpress.com">Páxina principal de i-rochiño </a></li>
	        	<li><a href="https://medium.com/irocho-en-frances">Páxina de francés</a></li>
        		<li><a href="/cv">CV</a></li>
        		</ul>
		</nav>
		<hr>
		<div class="container">

    	{{ content }}
		<br>
		</div><!-- /.container -->
		<footer>
    		<ul>
        		<li><a href="https://github.com/irocho/irocho.github.io/wiki">wiki</a></li>
        		<li><a href="https://github.com/irocho">github</a></li>
        		<li><a href="http://irocho.github.io/blog/atom.xml">Subscribirse con RSS</a></li>
        		<li><a href="/about">Quen somos</a></li>
			<li><a href="mailto:irocho.profe@gmail.com">correo electrónico</a></li>
			<li><a href="/blog">Blog estático en Jekyll</a></li>
			</ul>
		</footer>
	</body>
</html>

```
Esto é o que vai ir sempre, o esquelete do blog. O que aporta cada páxina vai ir xusto aí onde pon `{{ content }}`

* Xogamos para empregar o esquelete anterior e facer un `index.html` de tal xeito que teña só o seu contido propio, abonda con teclear:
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
* Crear un arquivo novo que se ten que chamar  `.gitignore`  e contén esta cutre liña:

`_site/`

Por suposto que queremos ver no navegador a pinta que ten:

`http://irocho.github.io/index.html`

![previo]( http://irocho.github.io/imaxes/Captura de pantalla de 2016-04-21 09:14:42.png )

