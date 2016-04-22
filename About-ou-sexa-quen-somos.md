A tradición di que un debe presentarse nos blogs tendo unha  páxina que se chame _About_ ou a súa tradución.
### Paseniño

* Facemos unha carpeta chamada `about` 
 
* Metemos un ficheiro `index.html` co código algo así como:
```
---
layout: default
title: Que é eso de i-rochiño?
---
		<div class="about">
			<h1>Quen somos</h1>
			<p>i-rochiño é unha proposta de traballo para a aula
			<ul class="contacts">
				<li><a href="">@irocho_</a></li>
				<li><a href="https://irocho.wordpress.com">Páxina principal en wordpress</a></li>
				<li><a href="https://medium.com/@irocho">Aprendendo francés</a></li>
				</ul>
		</div>
 ```
* Para que esta páxina estea no esquelete e saia sempre abonda con poñer no ficheiro `default.html`da carpeta `_layouts` alá onde `<footer>`
```
<li><a href="/about">Quen somos</a></li>
 ```
e xa localiza que o que ten que mostrar é o que hai nesa carpeta
