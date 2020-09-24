<p>Javascript es un lenguaje de programación que, originalmente, se ejecuta del <a href="https://es.wikipedia.org/wiki/Lado_del_cliente">lado del cliente</a> para aportar interactividad y dinamismo a las páginas web.

Cuando [JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide) se ejecuta no modifica directamente el código fuente de la página web sino que el [DOM](https://es.wikipedia.org/wiki/Document_Object_Model) de la misma. 

Nosotros podemos seguirle la pista a esta ejecución mediante la [Consola de JavaScript](https://transferwise.com/es/help/article/2247654/tecnico-navegador/como-abrir-la-consola-de-tu-navegador) que incluyen los navegadores.

JavaScript se puede incluir dentro de un elemento HTML, como variable de un atributo: 

```
<button onclick="alert('Soy una alerta');">Soy un botón</button>
```

También se puede agregar o vincular entre <code>&lt;script&gt;&lt;/script&gt;</code>. 

Cuando se le agrega, puede verse así: 

```
<button onclick="dale()">Soy un botón</button>
<script>
function dale(){
alert("Soy una alerta");
}
</script>
```

Cuando se le vincula un JavaScript como documento independiente, con extensión `.js`, puede verse así: 

```
<button onclick="dale()">Soy un botón</button>
<script src="vinculado.js"></script>
```

Ahora bien, esto también podría resolverse sin agregar atributos al elemento HTML:

```
<button>Soy un botón</button>
<script>
function dale(){
alert("Soy una alerta");
}
document.getElementsByTagName("button")[0].addEventListener('click', dale);
</script>
```

Noten que el `<button></button>` no tiene un atributo `onClick`. Desde JavaScript podríamos tomar el primer botón en el documento (posición 0) y agregarle lo necesario para sea el clic de tal botón, y no otro, el que despliegue la alerta.

Pero no podríamos tomar de modo directo todos los botones en el documento, a menos que nos apoyemos en bibliotecas de JavaScript tales como [jQuery](https://jquery.com/):

```
<button>Soy un botón</button>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
<script>
function dale(){
alert("Soy una alerta");
}
$("button").click(dale);
</script>
```
Noten que se agrega una línea que está vinculando a la biblioteca correspondiente (una versión *minificada* de [jQuery](https://jquery.com/)), y lo que sigue se simplifica tanto como se puede simplificar la preparación de un almuerzo con Sopas MAGGI®. 

- - - - - - -

#### Para más información, se recomienda consultar:

- [Fundamentos de JavaScript](https://developer.mozilla.org/es/docs/Learn/Getting_started_with_the_web/JavaScript_basics)

- [JavaScript for Beginner](http://xahlee.info/js/js_basics_index.html)

- [JavaScript para Gatos](https://jsparagatos.com/)

- [JavaScript Tutorial](https://www.w3schools.com/js/)