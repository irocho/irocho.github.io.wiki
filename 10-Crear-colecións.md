Xa sabemos facer [páxinas soltas](https://github.com/irocho/irocho.github.io/wiki/1-P%C3%A1xinas-s%C3%B3-con-.html-e-.css) e tamén [montar un blog](https://github.com/irocho/irocho.github.io/wiki/3-Constru%C3%ADndo-o-blog-con-Jekyll).

Agora queremos ter nunha carpeta unha chea de ficheiros sobre un tema, un índice para visitar cada páxina e unha pinta semellante para todos. Precisamos **colecións**.

Estupenda [esta páxina con vídeo e todo](http://jekyll.tips/jekyll-casts/introduction-to-collections/)

### Paseniño:

Crear na carpeta `_layouts/` o ficheiro `_layouts/page.html` que teña o contido:
```
---
layout: default
---
<div class="container page">
	{{ content }}
</div>
```
Informamos ó `_config.yml` que imos crear unha coleción chamada *apartado*:
```
collections:
  apartado:
    output : true
    permalink : /apartado/:path/
```
### Olliño cos tabuladores!!!!

Crear na carpeta `_layouts/` o ficheiro `_layouts/apartado.html` co seguinte contido:

```
---
layout: page
---
<div class="apartado">
  <h2>{{ page.title }}</h2>

  <div class="blog-post spacing">
    {{ content }}
  </div>
</div>

```

Facer o índice da coleción: no directorio raíz fabrico a carpeta `apartado/`e meto dentro dela `index.html`que será:
```
---
layout: page
title: apartado
---
<span style="color: orange"><h2>Índice de anotacións de Sistemas Operativos Monoposto</h2> </span>

{% for apartado in site.apartado %}
	<div class="apartado">
	   <h2><a href="{{ apartado.url }}">{{ apartado.title }}</a></h2>
	</div>
{% endfor %}
```
Fabricar unha carpeta (con _ antes do nome) onde van ir os ficheiros, eu chameina `_apartado/`
Meter nela os ficheiros.md coa cabeceira:
```
---
layout: apartado
title: Introdución
published: true
---

Tal cual aquí vai o contido en markdown ou etiquetas html de cando en vez (remexido tamén cola).
```
Facer tantos ficheiros destes coma páxinas web.  
Facer un [git](https://github.com/irocho/irocho.github.io/wiki/9-Traballar-en-GitHub) e se tal levantar o [servidor local](https://github.com/irocho/irocho.github.io/wiki/8-Probas-en-local) ou ver en [http://irocho.github.io/som](http://irocho.github.io/som). _Nótese que non se pon o .html ó final_


Para acceder á coleción paga a pena poñer unha ligazón no `<nav>`dentro do `_layouts/default.html`para que saia en todas partes


