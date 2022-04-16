# ¿Encriptador?
Si bien el sprint 1 se titula "Construye un encriptador de texto con javascript", realmente el proyecto no es un encriptador.
El sprint 1 realmente esbosa un codificador/decodificador.

El conjunto de reglas para está codificación viene dado por:
  -  `'e'` => `'enter'`
  -  `'i'` => `'imes'`
  -  `'a'` => `'ai'`
  -  `'o'` => `'ober'`
  -  `'u'` => `'ufat'`

# Codificador
Primera observación: todas las reglas de la codificación tienen una longitud igual a 1, es decir <code>MAX(|R<small>i</small>|) = 1</code>, por lo tanto nuestro codificador necesita analizar a lo sumo un caracter para saber qué regla debe aplicar.

Sgunda observación: no es difícil demostrar que para una cadena <code>S = S<small>0</small>, S<small>1</small>, S<small>2</small>, ..., S<small>n-1</small></code>, su codificación es la cadena<code>S' = Cod(S<small>0</small>), Cod(S<small>1</small>), Cod(S<small>2</small>), ..., Cod(S<small>n-1</small>)</code> En otras palabras, la codificación de una cadena viene dada por la codificación individual de sus caracteres.

Entonces, el algoritmo para codificar una cadena _S_ viene dado por:

<ol>
<li>hacer que <em>R</em> sea el resultado de codificar la cadena <em>S</em></li>
<li>hacer que <em>R</em> sea inicialmente la cadena vacía <code>''</code></li>
<li>para cada caracter <em>C</em> de <em>S</em> hacer: 
  <ul>
  <li>a. concatenar <em>R</em> con el resultado de <code>Cod(C)</code></li>
  <li>b. hacer que <em>R</em> sea el resultado de la concatenación anterior</li>
  </ul>
</li>
<li>devolver <em>R</em> como resultado</li>
</ol>

Donde la función `Cod(x)` viene definida como:
<table>
<tr>  
  <td><code>'enter'</code></td>
  <td> si <code>x = 'e'</code></td>
</tr>
<tr> 
  <td><code>'imes'</code></td>
  <td> si <code>x = 'i'</code></td>
</tr>
<tr> 
  <td><code>'ai'</code></td>
  <td> si <code>x = 'a'</code></td>
</tr>
<tr> 
  <td><code>'ober'</code></td>
  <td> si <code>x = 'o'</code></td>
</tr>
<tr> 
  <td><code>'ufat'</code></td>
  <td> si <code>x = 'u'</code></td>
</tr>
<tr> 
  <td><code>x</code></td>
  <td>caso contrario</td>
</tr>
</table>

```js
function Cod(x) {
  switch(x) {
  case 'e':
    return 'enter';
  case 'i':
    return 'imes';
  case 'a':
    return 'ai';
  case 'o':
    return 'ober';
  case 'u':
    return 'ufat';
  default:
    return x
  }
}

function codificar(s) {
  var r = ''
  for (const c of s) {
      r += Cod(c)
  }
  return r
}
```


