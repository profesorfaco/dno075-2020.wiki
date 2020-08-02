<p>Javascript es un lenguaje de programación que, originalmente, se ejecuta del <a href="https://es.wikipedia.org/wiki/Lado_del_cliente">lado del cliente</a> para crear interactividad dinámica en páginas web. 

Cuando [JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide) se ejecuta, no modifica directamente el código fuente de la página web sino que el [DOM](https://es.wikipedia.org/wiki/Document_Object_Model) de la misma. Nosotros podemos seguirle la pista a esta ejecución mediante la [Consola de JavaScript](https://transferwise.com/es/help/article/2247654/tecnico-navegador/como-abrir-la-consola-de-tu-navegador) que incluyen los navegadores.

JavaScript se puede incluir en los elementos HTML, como variable de un atributo: 

```
<button onclick="alert('Soy una alerta');">Soy un botón</button>
```

También se puede incluir o vincular entre <code>&lt;script&gt;&lt;/script&gt;</code>. En el primer caso:

```
<button onclick="esto()">Soy un botón</button>
<script>
	function esto(){
		alert("Soy una alerta");
	}
</script>
```

Y en el segundo caso: 

```
<button onclick="esto()">Soy un botón</button>
<script src="vinculado.js"></script>
```

Una vez incluido en la página web, con este lenguaje, redactado con la "ortografía" y "gramática" correspondientes, podemos crear programas que serán ejecutados en el navegador en el que se visualice la página.

- - - - - - -

#### Para más información, se recomienda consultar:

- [Fundamentos de JavaScript](https://developer.mozilla.org/es/docs/Learn/Getting_started_with_the_web/JavaScript_basics)

- [JavaScript for Beginner](http://xahlee.info/js/js_basics_index.html)

- [JavaScript para Gatos](https://jsparagatos.com/)

- [JavaScript Tutorial](https://www.w3schools.com/js/)