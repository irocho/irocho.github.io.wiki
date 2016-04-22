O noso blog é tan chulo que calquera vaise querer subscribir a el e empregar o seu agregador de RSS favorito. Eu uso [feedly](https://feedly.com/i/welcome)

### Paseniño

* Creamos na carpeta `blog/`un ficheiro chamado `atom.xml` co código:
```
---
layout: feed
---
<?xml version="1.0" encoding="utf-8"?>
<feed xmlns="http://www.w3.org/2005/Atom">

	<title>RSS para o blog de i-rochiño</title>
	<link href="http://irocho.github.io/blog/atom.xml" rel="self"/>
	<link href="http://irocho.github.io/blog"/>
	<updated>{{ site.time | date_to_xmlschema }}</updated>
	<id>http://irocho.github.io/blog</id>
	<author>
		<name>i-rochiño</name>
		<email>irocho.profe@gmail.com</email>
	</author>

	{% for post in site.posts %}
		<entry>
			<title>{{ post.title }}</title>
			<link href="http://irocho.github.io{{ post.url }}"/>
			<updated>{{ post.date | date_to_xmlschema }}</updated>
			<id>http://irocho.github.io/{{ post.id }}</id>
			<content type="html">{{ post.content | xml_escape }}</content>
		</entry>
	{% endfor %}

</feed>

```


* Na plantilla que está carpeta `_layouts` temos o ficheiro `defaults.html`. Se lembrades [[era o que chamamos o esquelete|2 Preparar a infraestructura para traballar con Jekyll]] dos nosos posts. Imos engadir no pe de páxina unha ligazón para quen queira subscribirse ó noso blog. Debería quedar algo así:

```
<footer>
    		<ul>
        		<li><a href="mailto:irocho.profe@gmail.com">correo electrónico</a></li>
        		<li><a href="https://github.com/irocho">github</a></li>
        		<li><a href="http://irocho.github.io/blog/atom.xml">Subscribirse con RSS</a></li>
			</ul>
		</footer>
``` 