# ¿Encriptador?
Si bien el sprint 1 se titula "Construye un encriptador de texto con javascript", realmente el proyecto no es un encriptador.Sino, un codificador/decodificador.

El conjunto de reglas para esta codificación son:

  -  `'e'` => `'enter'`
  -  `'i'` => `'imes'`
  -  `'a'` => `'ai'`
  -  `'o'` => `'ober'`
  -  `'u'` => `'ufat'`

# Codificador
Primera observación: todas las reglas de la codificación tienen una longitud igual a 1, es decir <code>MAX(|R<small>i</small>|) = 1</code>, por lo tanto, nuestro codificador necesita analizar a lo sumo un caracter para saber qué regla debe aplicar.

Segunda observación: no es difícil demostrar que para una cadena <code>S = S<small>0</small>, S<small>1</small>, S<small>2</small>, ..., S<small>n-1</small></code>, su codificación es la cadena<code>S' = Cod(S<small>0</small>), Cod(S<small>1</small>), Cod(S<small>2</small>), ..., Cod(S<small>n-1</small>)</code> En otras palabras, la codificación de una cadena viene dada por la codificación individual de sus caracteres.

Entonces, un algoritmo para codificar una cadena _S_ es:

<ol>
<li>Hacer que <em>R</em> sea el resultado de codificar la cadena <em>S</em></li>
<li>Hacer que <em>R</em> sea inicialmente la cadena vacía <code>''</code></li>
<li>Para cada caracter <em>C</em> de <em>S</em> hacer: 
  <ul>
  <li>a. Hacer que <em>R</em> sea el resultado de concatenar <em>R</em> con <em>Cod(C)</em></li>
  </ul>
</li>
<li>Devolver <em>R</em> como resultado</li>
</ol>

Donde la función _Cod(x)_ viene definida como:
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
<hr />

## Ejemplo1: codificar la cadena _S_ = _'hola mundo'_

Los pasos aplicados se pueden resumir en la siguiente tabla. Donde: _i_ es el paso actual, _R_ el resultado de la codificación, _C_ el caracter reemplazado, _S'_ lo que queda por analizar de la cadena

|_i_ | _R_                      | _C_ | Regla aplicada     |     _S'_      |
|----|--------------------------|-----|--------------------|---------------|
|    |`''`                      |     |                    | `'hola mundo'`|
| 0  |`'h'`                     |`'h'`|                    | `'ola mundo'` |
| 1  | `'hober'`                |`'o'`| `'o'` =>  `'ober'` | `'la mundo'`  |
| 2  | `'hoberl'`               |`'l'`|                    | `'a mundo'`   |
| 3  | `'hoberlai'`             |`'a'`| `'a'` =>  `'ai'`   | `' mundo'`    |           
| 4  | `'hoberlai '`            |`' '`|                    | `'mundo'`     |           
| 5  | `'hoberlai m'`           |`'m'`|                    | `'undo'`      |           
| 6  | `'hoberlai mufat'`       |`'u'`| `'u'` =>  `'ufat'` | `'ndo'`       |           
| 7  | `'hoberlai mufatn'`      |`'n'`|                    | `'do'`        |           
| 8  | `'hoberlai mufatnd'`     |`'d'`|                    | `'o' `        |           
| 9  | `'hoberlai mufatndober'` |`'o'`| `'o'` =>  `'ober'` | `'' `         |

Por lo tanto la codificación de _S_ = `'hola mundo'` es la cadena _S'_ = `'hoberlai mufatndober'` 


## Javascript

```js
function Cod(x) {
  switch(x) {
  case 'e': return 'enter';
  case 'i': return 'imes';
  case 'a': return 'ai';
  case 'o': return 'ober';
  case 'u': return 'ufat';
  default : return x;
  }
}

function codificar(s) {
  var r = '';
  for (const c of s) {
      r += Cod(c);
  }
  return r;
}
```

# Decodificador
Primera observación: notemos que las reglas reemplazan únicamente vocales, y el reemplazo inicia con el mismo caracter reemplazado, por ejemplo, la regla `'o' => 'ober'` indica que `'o'` se debe reemplazar por `'ober'`, no obstante, `'ober'` inicia con `'o'` (esto es invariante en todas las reglas).

Segunda observación: podemos revertir una regla simplemente observando el carácter inicial de la regla, y el carácter final de la regla (por validación). La observación anterior se puede resumir en la siguiente tabla, donde: _regla_ es la regla aplicada, _CI_ el caracter inicial, _CF_ el caracter final, _L_ la longitud de la regla

| Regla   | CI | CF | L |
| ------  |----|----|---|
| 'enter' | e  | r  | 5 |
| 'imes'  | i  | s  | 4 |
| 'ai'    | a  | i  | 2 |
| 'ober'  | o  | r  | 4 |
| 'ufat'  | u  | t  | 4 |


Por lo tanto, un algoritmo para decodificar una cadena _S'_ es el siguiente:
<ol>
<li>Hacer que <em>R</em> sea el resultado de decodificar la cadena <em>S'</em></li>
<li>Hacer que <em>R</em> sea inicialmente la cadena vacía <code>''</code></li>
<li>Para cada caracter <code>Cj</code> de <em>S'</em> hacer 
<ul>
  <li>a. Si <code>Cj</code> coincide con algún <em>CI</em> de la tabla anterior entonces:
  <ul>
     <li>i. Para <em>Cj</em> interpretar <em>CI</em>, <em>CF</em> y <em>L</em> como en la tabla anterior</li>
     <li>ii. Verificar que el caracter <em>S'(j + L - 1)</em> sea igual al caracter <em>CF</em> sino devolver un error</li>
     <li>iii. Hacer que <em>R</em> sea el resultado de concatenar <em>R</em> con <em>CI</em></li>
     <li>iv. Saltarse <em>L</em> caracteres de <em>S'</em></li>      
  </ul>
  </li>
  <li> b. Sino:
  <ul> 
     <li>i. Hacer que <em>R</em> sea el resultado de concatenar <em>R</em> con <code>Cj</code></li>
  <ul>       
  </li>
</ul>
</li>
<li>Devolver <em>R</em> como resultado</li>
</ol>
<hr />


```js
function decodificar(s) {
  var r = '';
  for (var j = 0; j < s.length;) {
    switch(s[j]) {
    case 'e': 
      if (s[j + 4] === 'r') { r += s[j]; j += 5; }
      else { return false; }
      break;
    case 'i': 
      if (s[j + 3] === 's') { r += s[j]; j += 4; }
      else { return false; }
      break;
    case 'a': 
      if (s[j + 1] === 'i') { r += s[j]; j += 2; }
      else { return false; }
      break;
    case 'o': 
      if (s[j + 3] === 'r') { r += s[j]; j += 4; }
      else { return false; }
      break;
    case 'u': 
      if (s[j + 3] === 't') { r += s[j]; j += 4; }
      else { return false; }
      break;
    default:
      r += s[j++];
    }
  }
  return r;
}

```