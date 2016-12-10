_Se son moitos os ficheiros pensar a idea de [facer colecións](https://github.com/irocho/irocho.github.io/wiki/10-Crear-coleci%C3%B3ns)_

Teño uns ficherios de texto e quero publicalos en Jekyll sen ter que copiar e pegar. Podo importalos. Preciso facer:

1. Crear un plugin e a súa carpeta para poder chamar ficheiros 

2. Crear unha carpeta onde meter ficheiros de texto tipo _proba.txt_

3. Crear un ficheiro co formato de Jekyll onde sempre e engadirlle a liña {% markdown proba.txt %}

### Imos paseniño:

Cómpre fabricar a carpeta ``_include/``

Engadir alí os _proba.txt_ que nos pete. Vale que sexan textos sen cabeceira nen nada.
Chamalos dende un _2016-11-21-ficheiro.md_ que estea en ``_posts/``
A chamada faise:
```
---
layout: post
title: "Traio ficheiro de só texto"
date: 2016-11-24
plugin: markdown.rb
---

<div class="tab">
    {% capture my-include %}{% include test.md %}{% endcapture %}
    {{ my-include | markdownify }}
</div>

```
Para poder facer esta chamada teño que crear o directorio ``_plugins`` e meter nel un ficheiro chamado ``markdown.rb`` que ten o contido:
```
=begin
  Jekyll tag to include Markdown text from _includes directory preprocessing with Liquid.
  Usage:
    {% markdown <filename> %}
  Dependency:
    - kramdown
=end
module Jekyll
  class MarkdownTag < Liquid::Tag
    def initialize(tag_name, text, tokens)
      super
      @text = text.strip
    end
    require "kramdown"
    def render(context)
      tmpl = File.read File.join Dir.pwd, "_includes", @text
      site = context.registers[:site]
      tmpl = (Liquid::Template.parse tmpl).render site.site_payload
      html = Kramdown::Document.new(tmpl).to_html
    end
  end
end
Liquid::Template.register_tag('markdown', Jekyll::MarkdownTag)
```

