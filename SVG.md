SVG es Scalable Vector Graphics. 

Este dialecto ofrece una serie de elementos gráficos vectoriales, en los que se deben usar atributos para establecer sus características básicas, incluyendo su posición en un plano. 

Por ejemplo, puedo definir que quiero un círculo, cuyo centro esté en una coordenada horitonzal (cx) y otra vertical (cy), con cierto radio (r): `<circle cx="10" cy="10" r="10"/>`

Pero no corresponde confundir a un [`<circle/>`](https://developer.mozilla.org/es/docs/Web/SVG/Element/circle) con una [`<ellipse/>`](https://developer.mozilla.org/es/docs/Web/SVG/Element/ellipse), porque la segunda tiene dos radios posibles, uno horizontal y otro vertical: `<ellipse cx="10" cy="10" rx="5" ry="10" />`  

Lo que sí se puede confundir es un cuadrado con una rectángulo, porque para ambos casos corresponde definir como [`<rect/>`](https://developer.mozilla.org/es/docs/Web/SVG/Element/rect), por ejemplo: `<rect x="10" y="10" width="100" height="100" />`

Además de los elementos predefinidos que ya se han mencionado, existen: [`<line/>`](https://developer.mozilla.org/es/docs/Web/SVG/Element/line), [`<polyline/>`](https://developer.mozilla.org/es/docs/Web/SVG/Element/polyline), [`<polygon/>`](https://developer.mozilla.org/es/docs/Web/SVG/Element/polygon) y [`<path/>`](https://developer.mozilla.org/es/docs/Web/SVG/Element/path). También está la `<image/>`. Noten que en todos los casos el cierre exige un `/>`, esto porque SVG define los gráficos en [XML](https://developer.mozilla.org/es/docs/Web/XML/Introducci%C3%B3n_a_XML), y ese cierre le da [validez a las declaraciones de elementos vacíos](https://es.wikipedia.org/wiki/Extensible_Markup_Language#Documentos_XML_bien_formados_y_control_de_errores) en este lenguaje de marcado que es similar a [HTML](https://github.com/profesorfaco/dno075-2020/wiki/HTML).

Un elemento lleno se puede ver de otra manera: `<text x="10" y="10">I LOVE SVG</text>`.

Ahora bien, un elemento vacío puede llenarse para incluir una animación:

```
<svg x="0px" y="0px" viewBox="0 0 240 100" xmlns="http://www.w3.org/2000/svg">
	<rect x="10" y="10" width="100" height="100" />
	<rect x="120" y="10" width="100" height="100">
		<animate attributeType="CSS" attributeName="opacity" from="1" to="0" dur="5s" />
	</rect>
</svg>
```

Como pueden ver en el ejemplo recién presentado, una animación en SVG puede aprovechar la propiedad [opacity](https://www.w3schools.com/cssref/css3_pr_opacity.asp) de [CSS](https://github.com/profesorfaco/dno075-2020/wiki/CSS). Lo que insinúa otra posibilidad:

```
<svg x="0px" y="0px" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
	<style type="text/css">
		.uno{fill:#FF0000;}
		.dos{fill:#FFFFFF;}
	</style>
	<g x="10" y="10">
		<rect class="uno" width="80" height="80"/>
		<text transform="matrix(1 0 0 1 40 40)" text-anchor="middle" class="dos">I &#10084; SVG</text>
	</g>
</svg>
```

Dentro del SVG podemos agregar [CSS](https://github.com/profesorfaco/dno075-2020/wiki/CSS); y podemos afectar los elementos de un SVG desde un CSS aplicado a la página HTML que lo contiene.

Si ya conoces [CSS](https://github.com/profesorfaco/dno075-2020/wiki/CSS), tu primera idea podría ser: ¡Voy a modificar bordes y fondos con propiedades `border` y `background`, tal como hago con los elementos en [HTML](https://github.com/profesorfaco/dno075-2020/wiki/HTML)! Pero las propiedades que corresponde usar cuando se trata de gráficos en SVG son `stroke` y `fill`; 
[SVG tiene su propio conjunto de elementos, atributos y propiedades](https://css-tricks.com/svg-properties-and-css/).

- - - - - - - - -

Para más información, se recomienda consultar:

- [Introducción de SVG](http://gcoch.github.io/D3-tutorial/intro-svg.html)
- [Referencia de Elementos SVG](https://developer.mozilla.org/es/docs/Web/SVG/Element#Elementos_SVG)
- [SVG Attribute reference](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute)
- **[SVG cheat sheet](https://learn-the-web.algonquindesign.ca/topics/svg-cheat-sheet/)**
- [Scalable Vector Graphics (SVG) 1.1 (Second Edition) - W3C Recommendation](https://www.w3.org/TR/SVG11/)
- [Trabajar con formato SVG en Illustrator](https://helpx.adobe.com/es/illustrator/using/svg.html)