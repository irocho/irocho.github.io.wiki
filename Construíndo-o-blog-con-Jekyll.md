Xa vimos como crear parte da infraestructura de Jekyll.
Definimos a pinta que vai ter o noso blog pero agora temos que teclear a chicha do asunto, é dicir onde metemos as entradas do blog? como chegar a elas?

Imos crear a carpeta onde ir metendo os nosos post e outra que sexa a encargada de facer un listado con eles e facer as ligazóns para ir dun ó outro, asi...en automático sen que nos enteremos.

### Paseniño:

* Creamos o arquivo `post.html` dentro da carpeta `_layouts` co seguinte código:
```
---
layout: default
---
<h1>{{ page.title }}</h1>
<p class="meta">{{ page.date | date_to_string }}</p>

<div class="post">
  {{ content }}
</div>
```
* Fabricamos o directorio `_posts/` que vai ser onde metamos o contido de cada entrada sen preocuparnos da pinta que teña

* Creamos un directorio que se chame `blog`  que vai facer de táboa de contidos.

* Metemos neste directorio o ficheiro `namedindex.html`  O que fai é crear unha lista cos post que temos en `_post/`

```
---
layout: default
title: Contido estático de i-rochiño
---
<h1>{{ page.title }}</h1>
<ul class="posts">
{% for post in site.posts %}
<li><span>{{ post.date | date_to_string }}</span> » <a href="{{ post.url }}" title="{{ post.title }}">{{ post.title }}</a></li>
{% endfor %}
</ul>
```