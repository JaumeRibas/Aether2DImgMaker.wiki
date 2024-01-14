<h1>Girasol</h1>
<p>Autómata celular que reparte un valor entero por una cuadrícula.</p>

<h2>Definición:</h2>
<p>En cada paso, el valor de cada celda se divide entre ella misma y sus vecinas de la vecindad de von Neumann. Se divide mediante división entera, y el resto de la división se queda en la misma celda.
Los valores que van a parar a la misma celda se suman. El proceso termina una vez todas las celdas tienen un valor demasiado pequeño para dividirlo.</p>

<h2>Ejemplo en 2D:</h2>

<h3>Paso 0</h3>
<table class='five'>
<tr><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td></tr>
<tr><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td></tr>
<tr><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>32</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td></tr>
<tr><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td></tr>
<tr><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td></tr>
</table>

<p>Empieza con una cuadrícula infinita con todas las celdas con valor 0, excepto una celda con valor 32.</p>
<h3>Paso 1</h3>
<table class='five'>
<tr><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td></tr>
<tr><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td><td>6</td><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td></tr>
<tr><td>&nbsp;&nbsp;</td><td>6</td><td>8</td><td>6</td><td>&nbsp;&nbsp;</td></tr>
<tr><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td><td>6</td><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td></tr>
<tr><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td></tr>
</table>

<p>Dividir el 32 entre su celda y sus celdas vecinas (arriba, abajo, izquierda, derecha y centro):</p>
<p>32/5 = 6</p>
<p>Colocar el resultado en cada celda, y sumar el 2 restante a la celda central:</p>
<p>6 + 2 = 8</p>

<h3>Paso 2</h3>
<table class='five'>
<tr><td>&nbsp;</td><td>&nbsp;</td><td>1</td><td>&nbsp;</td><td>&nbsp;</td></tr>
<tr><td>&nbsp;</td><td>2</td><td>3</td><td>2</td><td>&nbsp;</td></tr>
<tr><td>1</td><td>3</td><td>8</td><td>3</td><td>1</td></tr>
<tr><td>&nbsp;</td><td>2</td><td>3</td><td>2</td><td>&nbsp;</td></tr>
<tr><td>&nbsp;</td><td>&nbsp;</td><td>1</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>

<p>Repetir el proceso para cada celda, sumando los valores que van a parar a la misma celda.</p>
<p>El nuevo valor de una celda dada es el resultado de sumar el cociente de la división de sus cuatro vecinas, el cociente de su propia división y el resto de su propia división.
Por ejemplo, para la celda central:</p> 
<p>4×6/5 + 8/5 + 8%5 = 4 + 1 + 3 = 8</p>
<p>En este paso todos los valores, excepto el 8 central, son menores a 5.</p>

<h3>Paso 3</h3>
<table class='five'>
<tr><td>&nbsp;</td><td>&nbsp;</td><td>1</td><td>&nbsp;</td><td>&nbsp;</td></tr>
<tr><td>&nbsp;</td><td>2</td><td>4</td><td>2</td><td>&nbsp;</td></tr>
<tr><td>1</td><td>4</td><td>4</td><td>4</td><td>1</td></tr>
<tr><td>&nbsp;</td><td>2</td><td>4</td><td>2</td><td>&nbsp;</td></tr>
<tr><td>&nbsp;</td><td>&nbsp;</td><td>1</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>

<p>Para terminar, dividir el 8 central. Sumar el 1 resultante a sus vecinas y dejar el 3 restante más un 1 en el centro.</p>
<p>Dado que ahora todas las celdas tienen un valor menor a 5, se considera que este es el último paso.
</p>