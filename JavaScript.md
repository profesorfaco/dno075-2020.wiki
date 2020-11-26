Javascript es un lenguaje de programación. Con JavaScript se pueden escribir secuencias de instrucciones con lo que una computadora realiza una tarea determinada. En la realización de esta tareas las computadoras procesan datos que deben ser almacenados. Para almacenar datos, los lenguajes de programación usan variables:

Las variables son conceptos abstractos que permiten almacenar y recuperar datos sin tener que recordar los números de las posiciones de memoria.

- Las variable están asociadas con un nombre, una dirección, un tipo, un valor, un alcance y un tiempo de vida.

- A las variables se les puede declarar, inicializar, asignar valores y transferir valores de otras variables.

- Las inicializaciones de las variables pueden ser parte de la misma instrucción que las declara.

- Los nombre de las variables deben ser significativos para mejorar la legibilidad de los programas. Además, deben evitar llamarse con palabras reservadas que tienen significados especiales en los programas y normalmente usar un primer carácter numérico.

En JavaScript podemos tener variables que se vean como las siguientes: 

```
var a = true;

var b = 1;

var c = "uno";

var d = ["u","n","o"];

var e = {primera:"u", segunda:"n", tercera:"o"};
```

Además de la declarar las variables con un `var` antes del nombre de cada variable (`a`, `b`, `c`, `d` y `e` en ejemplo), en JavaScript se pueden utilizar `let` y `const`. Para saber dónde, cuándo y por qué usarlas, revisa este artículo: https://medium.com/@tatymolys/var-let-y-const-donde-cuando-y-por-qu%C3%A9-d4a0ee66883b

- - - - - - - - - - 

Javascript es un lenguaje de programación que, originalmente, se ejecuta del <a href="https://es.wikipedia.org/wiki/Lado_del_cliente">lado del cliente</a> para aportar interactividad y dinamismo a las páginas web.

Cuando [JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide) se ejecuta **no modifica directamente el código fuente de la página web** sino que el [DOM](https://es.wikipedia.org/wiki/Document_Object_Model) de la misma. 

Nosotros podemos seguirle la pista a esta ejecución mediante la [Consola de JavaScript](https://transferwise.com/es/help/article/2247654/tecnico-navegador/como-abrir-la-consola-de-tu-navegador) que incluyen los navegadores.

- - - - - - - - - -
 
En el código fuente, que no modifica directamente, JavaScript puede ocupar distintos lugares. Se puede incluir dentro de un elemento HTML, como variable de un atributo: 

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
Cuando se vincula JavaScript como documento independiente, con extensión `.js`, puede verse así: 

```
<button onclick="dale()">Soy un botón</button>
<script src="vinculado.js"></script>
```

Y el documento `vinculado.js` se vería así:

```
function dale(){
alert("Soy una alerta");
}
```

- - - - - - - - - - - 

Que este botón puedan interactuar de modo específico también puede resolverse sin que se le agreguen atributos:

```
<button>Soy un botón</button>
<script>
function dale(){
alert("Soy una alerta");
}
document.getElementsByTagName("button")[0].addEventListener('click', dale);
</script>
```

Noten que el `<button></button>` ya no tiene un atributo `onClick`. También noten que desde JavaScript puedo tomar el primero de tales elementos en el documento (posición 0) y agregarle lo necesario para que sea el clic de tal botón, y no otro, el que despliegue la alerta.

Sin utilizar un [bucle](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Bucles_e_iteraci%C3%B3n) no podríamos tomar todos los botones en el documento, a menos que nos apoyemos en bibliotecas de JavaScript tales como [jQuery](https://jquery.com/):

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

La analogía del cocinar con ingredientes frescos y cocinar con comida en polvo puede ser útil para entender el sentido de las bibliotecas de JavaScript. Sin ser cocinero ni programador, pero con la ayuda de un sobre de comida en polvo o una biblioteca de JavaScript, puedes obtener un resultado específico, de calidad suficiente.

Y podemos estirar esta analogía para insistir en la especificidad, porque en el supermercado puedes encontrar jugo en polvo, jalea en polvo y sopas en polvo, pero no conviene preparar un jugo con jalea en polvo, ni podrás hacer jalea con sopa en polvo. Existen muchas bibliotecas y cada cual tiene su uso, por ejemplo: 

- [jQuery](https://jquery.com/) es una biblioteca de JavaScript que simplifica la manipulación del DOM y la definición de eventos, además del desarrollo animaciones y la interacción con AJAX.

- [D3.js](https://d3js.org/) es una biblioteca de JavaScript que integra SVG, HTML5, y CSS para simplificar la manipulación de documentos basados en datos.
   
- [p5.js](https://p5js.org/es/) es una biblioteca de JavaScript que hace accesible e inclusiva la programación creativa.

- - - - - - -

#### Para más información, se recomienda consultar:

- [Fundamentos de JavaScript](https://developer.mozilla.org/es/docs/Learn/Getting_started_with_the_web/JavaScript_basics)

- [JavaScript for Beginner](http://xahlee.info/js/js_basics_index.html)

- [JavaScript para Gatos](https://jsparagatos.com/)

- [JavaScripting.com - The Database of JavaScript Libraries](https://www.javascripting.com/)

- [jQuery Tutorial](https://www.w3schools.com/jquery/)