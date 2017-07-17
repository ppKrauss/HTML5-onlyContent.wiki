Welcome to the HTML5-onlyContent wiki!

Lembretes:

* Semantic format: https://stackoverflow.com/a/45149806/287948

* Dom trees in JSON: https://azaslavsky.github.io/domJSON/

* [developers.google.com/guides/intro-structured-data](https://developers.google.com/search/docs/guides/intro-structured-data?visit_id=1-636359020156972259-3536854888&hl=en&rd=1)


* ...


---

Tags selected from [xhtml-print], 

> The XHTML-Print document type is defined as a set of XHTML modules. All XHTML modules are defined in the Modularization of XHTML specification [XHTMLMOD].

* Structure Module: `body`, `head`, `html`, `title`.

* Text Module: `abbr`, `acronym`, `address`, `blockquote`, `br`, `cite`, `code`, `dfn`, `div`, `em`, `h1`, `h2`, `h3`, `h4`, `h5`, `h6`, `kbd`, `p`, `pre`, `q`, `samp`, `span`, `strong`, `var`.

* Hypertext Module:  `a`

* List Module: `dl`, `dt`, `dd`, `ol`, `ul`, `li`.

* Text Extension Module - Presentation: `b`, `big`, `hr`, `i`, `small`, `sub`, `sup`, `tt`

* Basic Tables Module: `caption`, `table`, `td`, `th`, `tr`

* Image Module: `img`

* Metainformation Module: `meta`

* Base Module: `base`

## HTML5 

Ver  https://www.w3.org/TR/html5/infrastructure.html#conformance-classes

Authoring tools and markup generators must generate conforming documents. Conformance criteria that apply to authors also apply to authoring tools, where appropriate.

MUST be a conforming documents https://www.w3.org/TR/html5/infrastructure.html#conforming-documents
as defined "2.2.1 Conformance classes".

Conformance checkers

To put it another way, there are three types of conformance criteria:

1. Criteria that can be expressed in a DTD.
2. Criteria that cannot be expressed by a DTD, but can still be checked by a machine.
3. Criteria that can only be checked by a human.

A conformance checker must check for the first two. A simple DTD-based validator only checks for the first class of errors and is therefore not a conforming conformance checker according to this specification.

## Estilos em outra norma

O HTML5-onlyContent é só uma especificação de filtragem e acomodação dos conteúdos. A seguir algumas demandas que não cabem aqui, seriam tema de definições de estilo (ou DTDs) mais específicas:

* não usar tag SVG fora de figure. ... SVG só pode vir dentro de https://www.w3.org/TR/html5/grouping-content.html#the-figure-element

* usar CSS apenas em documentos finais ... O que todavia pode demandar acréscimo de atributos, divs e spans na estrutura, para acomodação do css-break de diagramação na folha oficial... A folha oficial (ex. A4) é uma referência para documentos oficiais, não é de uso obrigatório.

* ...

### Metadados

Apesar do https://www.w3.org/TR/html-rdfa/


Ou usar quando possível 
```html
<head profile="http://dublincore.org/documents/dcq-html/">
   <title>John Smith's Fish of the World</title>
   <meta name="DC.title" content="Fish of the World"/>
   <meta name="DC.creator" content="John Smith"/>
</head>
```

Mas é preferível dizer

A nice thing about RDFa is that you can attach the properties to the document text instead:

```html
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:dc="http://purl.org/dc/elements/1.1/">
<head>
   <title>John Smith's Fish of the World</title>
</head>
<body>
   <h1 property="dc:title">Fish of the World</h1>
   <p>by <span property="dc:creator">John Smith</span></p>
```

-----

### Palpable e Flow content

This specification describes the conformance criteria for user agents (relevant to implementors) and documents (relevant to authors and authoring tool implementors).

All are "palpable" elements, https://www.w3.org/TR/html5/dom.html#palpable-content-0

The template element is used to declare fragments of HTML that can be cloned and inserted in the document by script.

...

1. Conformance with https://www.w3.org/TR/html5/infrastructure.html#common-microsyntaxes

2. Conformance with https://www.w3.org/TR/html5/dom.html#elements <br/> "Authors must not use elements, attributes, or attribute values for purposes other than their appropriate intended semantic purpose, as doing so prevents software from correctly processing the page".

3. Ver "3.2.4.1 Kinds of content", <br/>   "3.2.4.1.2 Flow content" https://www.w3.org/TR/html5/dom.html#flow-content-1 dentro tem subconjuntos "Sectioning content", "heading"



