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


## Implementación en Javascript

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

## Ejemplo 1: codificar la cadena _S_ = 'hola a todos'

Los pasos aplicados se pueden resumir en la siguiente tabla. Donde: _i_ es el paso actual, _R_ el resultado de la codificación, _C_ el caracter que se consumió de la entrada, _S'_ lo que queda por consumir de la cadena

|_i_|_R_|_C_|Regla aplicada|_S'_|
|---|---|---|--------------|----|
||`''`|||`'hola a todos'`|
|0|`'h'`|`'h'`||`'ola a todos'`|
|1|`'hober'`|`'o'`|'o' => 'ober'|`'la a todos'`|
|2|`'hoberl'`|`'l'`||`'a a todos'`|
|3|`'hoberlai'`|`'a'`|'a' => 'ai'|`' a todos'`|
|4|`'hoberlai '`|`' '`||`'a todos'`|
|5|`'hoberlai ai'`|`'a'`|'a' => 'ai'|`' todos'`|
|6|`'hoberlai ai '`|`' '`||`'todos'`|
|7|`'hoberlai ai t'`|`'t'`||`'odos'`|
|8|`'hoberlai ai tober'`|`'o'`|'o' => 'ober'|`'dos'`|
|9|`'hoberlai ai toberd'`|`'d'`||`'os'`|
|10|`'hoberlai ai toberdober'`|`'o'`|'o' => 'ober'|`'s'`|
|11|`'hoberlai ai toberdobers'`|`'s'`||`''`|

Por lo tanto la codificación de _S_ = `'hola a todos'` es la cadena _S'_ = `'hoberlai ai toberdobers'`

## Ejemplo 2: codificar la cadena _S_ = 'programar es lo maximo'

Los pasos aplicados se pueden resumir en la siguiente tabla. Donde: _i_ es el paso actual, _R_ el resultado de la codificación, _C_ el caracter que se consumió de la entrada, _S'_ lo que queda por consumir de la cadena

|_i_|_R_|_C_|Regla aplicada|_S'_|
|---|---|---|--------------|----|
||`''`|||`'programar es lo maximo'`|
|0|`'p'`|`'p'`||`'rogramar es lo maximo'`|
|1|`'pr'`|`'r'`||`'ogramar es lo maximo'`|
|2|`'prober'`|`'o'`|'o' => 'ober'|`'gramar es lo maximo'`|
|3|`'proberg'`|`'g'`||`'ramar es lo maximo'`|
|4|`'probergr'`|`'r'`||`'amar es lo maximo'`|
|5|`'probergrai'`|`'a'`|'a' => 'ai'|`'mar es lo maximo'`|
|6|`'probergraim'`|`'m'`||`'ar es lo maximo'`|
|7|`'probergraimai'`|`'a'`|'a' => 'ai'|`'r es lo maximo'`|
|8|`'probergraimair'`|`'r'`||`' es lo maximo'`|
|9|`'probergraimair '`|`' '`||`'es lo maximo'`|
|10|`'probergraimair enter'`|`'e'`|'e' => 'enter'|`'s lo maximo'`|
|11|`'probergraimair enters'`|`'s'`||`' lo maximo'`|
|12|`'probergraimair enters '`|`' '`||`'lo maximo'`|
|13|`'probergraimair enters l'`|`'l'`||`'o maximo'`|
|14|`'probergraimair enters lober'`|`'o'`|'o' => 'ober'|`' maximo'`|
|15|`'probergraimair enters lober '`|`' '`||`'maximo'`|
|16|`'probergraimair enters lober m'`|`'m'`||`'aximo'`|
|17|`'probergraimair enters lober mai'`|`'a'`|'a' => 'ai'|`'ximo'`|
|18|`'probergraimair enters lober maix'`|`'x'`||`'imo'`|
|19|`'probergraimair enters lober maiximes'`|`'i'`|'i' => 'imes'|`'mo'`|
|20|`'probergraimair enters lober maiximesm'`|`'m'`||`'o'`|
|21|`'probergraimair enters lober maiximesmober'`|`'o'`|'o' => 'ober'|`''`|

Por lo tanto la codificación de _S_ = `'programar es lo maximo'` es la cadena _S'_ = `'probergraimair enters lober maiximesmober'` 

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

## Implementación en Javascript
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

## Ejemplo 1: decodificar la cadena _S_ = _'menternsaijenter sentercrentertober'_
Los pasos necesarios se pueden resumir en la siguiente tabla, donde: _i_ es el paso actual, _j_ la posición que se está analizando, _Cj_ el caracter en la posición _j_, _n_ la cantidad de caracteres que se deben consumir de _S'_, _S'_ los caracteres que aún quedan por consumir. 

|i| R      |j|Cj|n| Regla a invertir  | S'          |
|-|--------|-|--|-|------------------|-------------|
||`''`|||||`'menternsaijenter sentercrentertober'`|
|0|`'m'`|0|`'m'`|1||`'enternsaijenter sentercrentertober'`|
|1|`'me'`|1|`'e'`|5|'e' => 'enter'|`'nsaijenter sentercrentertober'`|
|2|`'men'`|6|`'n'`|1||`'saijenter sentercrentertober'`|
|3|`'mens'`|7|`'s'`|1||`'aijenter sentercrentertober'`|
|4|`'mensa'`|8|`'a'`|2|'a' => 'ai'|`'jenter sentercrentertober'`|
|5|`'mensaj'`|10|`'j'`|1||`'enter sentercrentertober'`|
|6|`'mensaje'`|11|`'e'`|5|'e' => 'enter'|`' sentercrentertober'`|
|7|`'mensaje '`|16|`' '`|1||`'sentercrentertober'`|
|8|`'mensaje s'`|17|`'s'`|1||`'entercrentertober'`|
|9|`'mensaje se'`|18|`'e'`|5|'e' => 'enter'|`'crentertober'`|
|10|`'mensaje sec'`|23|`'c'`|1||`'rentertober'`|
|11|`'mensaje secr'`|24|`'r'`|1||`'entertober'`|
|12|`'mensaje secre'`|25|`'e'`|5|'e' => 'enter'|`'tober'`|
|13|`'mensaje secret'`|30|`'t'`|1||`'ober'`|
|14|`'mensaje secreto'`|31|`'o'`|4|'o' => 'ober'|`''`|

Así el resultado de decodificar la cadena _S_ = `'menternsaijenter sentercrentertober'` es la cadena _S'_ = `'mensaje secreto'`

## Ejemplo 2: decodificar la cadena _S_ = _'ailufatrai enters lober menterjoberr'_
Los pasos necesarios se pueden resumir en la siguiente tabla, donde: _i_ es el paso actual, _j_ la posición que se está analizando, _Cj_ el caracter en la posición _j_, _n_ la cantidad de caracteres que se deben consumir de _S'_, _S'_ los caracteres que aún quedan por consumir. 

|i| R      |j|Cj|n| Regla a invertir  | S'          |
|-|--------|-|--|-|------------------|-------------|
||`''`|||||`'ailufatrai enters lober menterjoberr'`|
|0|`'a'`|0|`'a'`|2|'a' => 'ai'|`'lufatrai enters lober menterjoberr'`|
|1|`'al'`|2|`'l'`|1||`'ufatrai enters lober menterjoberr'`|
|2|`'alu'`|3|`'u'`|4|'u' => 'ufat'|`'rai enters lober menterjoberr'`|
|3|`'alur'`|7|`'r'`|1||`'ai enters lober menterjoberr'`|
|4|`'alura'`|8|`'a'`|2|'a' => 'ai'|`' enters lober menterjoberr'`|
|5|`'alura '`|10|`' '`|1||`'enters lober menterjoberr'`|
|6|`'alura e'`|11|`'e'`|5|'e' => 'enter'|`'s lober menterjoberr'`|
|7|`'alura es'`|16|`'s'`|1||`' lober menterjoberr'`|
|8|`'alura es '`|17|`' '`|1||`'lober menterjoberr'`|
|9|`'alura es l'`|18|`'l'`|1||`'ober menterjoberr'`|
|10|`'alura es lo'`|19|`'o'`|4|'o' => 'ober'|`' menterjoberr'`|
|11|`'alura es lo '`|23|`' '`|1||`'menterjoberr'`|
|12|`'alura es lo m'`|24|`'m'`|1||`'enterjoberr'`|
|13|`'alura es lo me'`|25|`'e'`|5|'e' => 'enter'|`'joberr'`|
|14|`'alura es lo mej'`|30|`'j'`|1||`'oberr'`|
|15|`'alura es lo mejo'`|31|`'o'`|4|'o' => 'ober'|`'r'`|
|16|`'alura es lo mejor'`|35|`'r'`|1||`''`|

Así el resultado de decodificar la cadena _S_ = `'ailufatrai enters lober menterjoberr'` es la cadena _S'_ = `'alura es lo mejor'`
