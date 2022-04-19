# Validación
En un apartado se solicita al estudiante que valide que el usuario ingrese únicamente letras minúsculas y sin tildes. Normalmente, esto se haría utilizando alguna expresión regular como `const permitido = /[a-z ]/`. La expresion regular anterior acepta únicamente letras minúsculas y el espacio. Por ende, para validar la entrada, bastaría validar carácter por carácter y ver si alguno es inválido.

```js
function validarEntrada(cadena) {
  const permitido = /[a-z ]/;
  var valido = true;
  for (const caracter of cadena) {
    if (!permitido.test(caracter)) {
      valido = false;
      break;
    }
  }
  return valido;
}
```

O bien, en lugar de ver si un caracter es válido, es mejor buscar los carácteres inválidos `const noPermitido = /[^a-z ]/;` nótese el carácter _^_ el cuál niega, así la expresion `[^a-z ]` significa "todo caracter distinto a las letras minusculas y el espacio". Entonces el código se simplifica a

```js
function validarEntrada(cadena) {
  const noPermitido = /[^a-z ]/;
  return !noPermitido.test(cadena);
}
```

Lo malo, es que aún no hemos visto cómo usar/crear expresiones regulares, y lastimosamente las expresiones regulares son un tema avanzado ya que se tocan en un curso de automatas y lenguajes formales. En su lugar, vamos a ver cómo podemos validar la entrada nosotros mismos.

# Validar entrada sin expresiones regulares
## ANSI y UNICODE
Javascript utiliza UTF-16 para codificar las cadenas (strings). Por nuestra suerte, dicha codificación coincide con ANSI para los carácteres contenindos en el rango `U+0000` - `U+00FF`

<table style="vertical-align:top">
<tr>
<td>

|No.|Caracter|
|-:|:-:|
|32|`' '`|
|...||
|97|`'a'`|
|98|`'b'`|
|99|`'c'`|
|100|`'d'`|
|101|`'e'`|
|102|`'f'`|
|103|`'g'`|
|104|`'h'`|
|105|`'i'`|
|106|`'j'`|
|107|`'k'`|
|108|`'l'`|

</td>
<td>

|No.|Caracter|
|-:|:-:|
|109|`'m'`|
|110|`'n'`|
|111|`'o'`|
|112|`'p'`|
|113|`'q'`|
|114|`'r'`|
|115|`'s'`|
|116|`'t'`|
|117|`'u'`|
|118|`'v'`|
|119|`'w'`|
|120|`'x'`|
|121|`'y'`|
|122|`'z'`|

</td>
</tr>
</table>

Así, el carácter `'a'` se representa a través del número `97`, y el carácter `'z'` como el número `122`, Por ende, podemos validar la entrada con un simple if, validando que el caracter se encuentre en el rango [97, 122], es decir,  `97 <= caracter <= 122`, o bien, `caracter = 32` (para aceptar el espacio)


Entonces, para validar la entrada sin utilizar expresiones regulares, podemos hacer:

```js
function esValido(c) {
  c = c.charCodeAt(0);
  return (c >= 97 && c <= 122) || (c == 32); // [a-z ]
}

function validarEntrada(cadena) {
  var valido = true;
  for (var caracter of cadena) {
    if (!esValido(caracter)) {
      valido = false;
      break;
    }
  }
  return valido;
}

```

## Ejemplo html

Puedes ver un ejemplo de aplicación aquí
```html
<textarea id="entrada" placeholder="texto a validar" oninput="validarTextarea(this)"></textarea>
<style>
  textarea.invalido {
    outline: solid 2px red;
  }
</style>
<script>
function esValido(c) {
  c = c.charCodeAt(0);
  return (c >= 97 && c <= 122) || (c == 32);
}

function validarEntrada(cadena) {
  var valido = true;
  for (var caracter of cadena) {
    if (!esValido(caracter)) {
      valido = false;
      break;
    }
  }
  return valido;
}

function validarTextarea(elem) {
  var txt = elem.value;
  if (!validarEntrada(txt)) {
    elem.classList.add('invalido');
  } else {
    elem.classList.remove('invalido');
  }
}
</script>



```