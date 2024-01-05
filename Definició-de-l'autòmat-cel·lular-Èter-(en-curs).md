<h1>Èter</h1>
<p>Autòmat cel·lular en el qual cada cel·la de la quadrícula té un valor numèric enter. Aquest valor es transfereix entre cel·les veïnes seguint un conjunt de regles. El valor total de la quadrícula sempre es conserva.</p>

<h2>Definició:</h2>
<p>A cada pas, les següents accions s'executen per a cada cel·la:</p>
<ol>
	<li>Fer una llista de les cel·les veïnes, del veïnatge de von Neumann, el valor del qual sigui menor al de la cel·la actual. Si cap cel·la compleix aquesta condició, no executar cap més acció.</li>
	<li>Crear un valor temporal per a cada cel·la de la llista anterior, inicialitzat a zero.</li>
	<li>Comparar el valor de la cel·la actual amb el major valor d'entre totes les cel·les de la llista.</li>
	<li>Prendre la diferència entre aquests dos valors, restar-la del valor de la cel·la actual i dividir-la, amb divisió entera, entre totes les cel·les de la llista i la cel·la actual. El residu de la divisió es retorna al valor de la cel·la actual.</li>
	<li>Sumar el quocient de la divisió anterior als valors temporals de cada cel·la de la llista.</li>
	<li>També sumar aquest quocient al valor de la cel·la actual.</li>
	<li>Transferir a la cel·la, o cel·les, de la llista, el valor de les quals sigui el major d'entre totes les cel·les de la llista, el seu valor temporal corresponent. I treure-les de la llista.</li>
	<li>Si la llista no ha quedat buida, tornar a l'acció 3. Cal destacar que el valor de la cel·la actual pot haver-se reduït, mentre que el valor de les cel·les que queden a la llista no ha canviat. Només els seus valors temporals poden haver augmentat.</li>
</ol>
<p>Els valors de les cel·les de la quadrícula, en el següent pas del model, són el resultat de sumar al valor restant de cadascuna, els valors que els han transferit les seves cel·les veïnes.</p>
<p>Ja que el valor que una cel·la transfereix a una de les seves veïnes depèn dels valors de les seves altres veïnes, no n'hi ha prou amb només conèixer el valor d'una cel·la i el seu veïnatge de von Neumann, en un pas donat, per a calcular el valor que aquesta cel·la tindrà en el següent pas.</p>

<h2>Exemple en 2D:</h2>

<h3>Paso 0</h3>
<table class='three'>
	<tr>
		<td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>101</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</td>
	</tr>
</table>
<p>Empieza con una cuadrícula infinita dónde todas las celdas tienen valor 0, excepto una celda que tiene valor 101.</p>
<h4>Ejecutar las acciones para la celda con valor 101:</h4>
<ol>
	<li>
		<p>Hacer una lista de las celdas vecinas, de la vecindad de von Neumann, cuyo valor sea menor al de la celda actual. En este ejemplo, las cuatro vecinas tienen un valor menor (<strong>0</strong>):</p>
		<table>
			<thead>
				<tr><th>Vecina</th><th>Valor</th></tr>
			</thead>
			<tbody>
				<tr><td>ARRIBA</td><td>0</td></tr>
				<tr><td>ABAJO</td><td>0</td></tr>
				<tr><td>IZQUIERDA</td><td>0</td></tr>
				<tr><td>DERECHA</td><td>0</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>Crear valores temporales:</p>
		<table>
			<thead>
				<tr><th>Vecina</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td>ARRIBA</td><td>0</td><td>0</td></tr>
				<tr><td>ABAJO</td><td>0</td><td>0</td></tr>
				<tr><td>IZQUIERDA</td><td>0</td><td>0</td></tr>
				<tr><td>DERECHA</td><td>0</td><td>0</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>Comparar el valor de la celda actual (<strong>101</strong>) con el mayor valor de entre todas las celdas de la lista (<strong>0</strong>):</p>
		<p><strong>101 - 0 = 101</strong></p>
	</li>
	<li>
		<p>Tomar la diferencia entre estos dos valores y restarla del valor de la celda actual:</p>
		<p><strong>101 - 101 = 0</strong></p>
		<p>Dividirla, con división entera, entre todas las celdas de la lista (<strong>4</strong>) y la celda actual:</p>
		<p><strong>101/(4 + 1) = 20</strong></p>
		<p>El resto de la división (<strong>1</strong>) se devuelve al valor de la celda actual:</p>
		<p><strong>0 + 101%5 = 1</strong></p>
	</li>
	<li>
		<p>Sumar el cociente de la división anterior (<strong>20</strong>) a los valores temporales de cada celda de la lista:</p>
		<table>
			<thead>
				<tr><th>Vecina</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td>ARRIBA</td><td>0</td><td>20</td></tr>
				<tr><td>ABAJO</td><td>0</td><td>20</td></tr>
				<tr><td>IZQUIERDA</td><td>0</td><td>20</td></tr>
				<tr><td>DERECHA</td><td>0</td><td>20</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>También sumar este cociente al valor de la celda actual:</p>
		<p><strong>1 + 20 = 21</strong></p>
	</li>
	<li>
		<p>Transferir a la celda, o celdas, de la lista, cuyo valor sea el mayor de entre todas las celdas de la lista (<strong>0</strong>), su valor temporal correspondiente:</p>
		<p><strong>ARRIBA +20,
				<br/>ABAJO +20,
				<br/>IZQUIERDA +20,
				<br/>DERECHA +20</strong></p>
		<p>Y sacarlas de la lista:</p>
		<table>
			<thead>
				<tr><th>Vecina</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td></td><td></td><td></td></tr>
			</tbody>
		</table>
	</li>
	<li>
La lista está vacía.
	</li>
</ol>
<p>La configuración resultante es la siguiente:</p>

<h3>Paso 1</h3>
<table class='five'>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>20</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>20</td><td>21</td><td>20</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>20</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
</table>
<p>Ejecutar las acciones de nuevo:</p>
<h4>Celda superior con valor 20:</h4>
<ol>
	<li>
		<p>En este caso, solo añadimos tres celdas vecinas a la lista, ya que la otra vecina tiene un valor mayor que el de la celda actual (<strong>ABAJO: 21</strong>):</p>
		<table>
			<thead>
				<tr><th>Vecina</th><th>Valor</th></tr>
			</thead>
			<tbody>
				<tr><td>ARRIBA</td><td>0</td></tr>
				<tr><td>IZQUIERDA</td><td>0</td></tr>
				<tr><td>DERECHA</td><td>0</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>Crear valores temporales:</p>
		<table>
			<thead>
				<tr><th>Vecina</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td>ARRIBA</td><td>0</td><td>0</td></tr>
				<tr><td>IZQUIERDA</td><td>0</td><td>0</td></tr>
				<tr><td>DERECHA</td><td>0</td><td>0</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>Comparar el valor de la celda actual (<strong>20</strong>) con el mayor valor de entre todas las celdas de la lista (<strong>0</strong>):</p>
		<p><strong>20 - 0 = 20</strong></p>
	</li>
	<li>
		<p>Tomar la diferencia entre estos dos valores y restarla del valor de la celda actual:</p>
		<p><strong>20 - 20 = 0</strong></p>
		<p>Dividirla, con división entera, entre todas las celdas de la lista (<strong>3</strong>) y la celda actual:</p>
		<p><strong>20/(3 + 1) = 5</strong></p>
		<p>El resto de la división (<strong>0</strong>) se devuelve al valor de la celda actual:</p>
		<p><strong>0 + 20%4 = 0</strong></p>
	</li>
	<li>
		<p>Sumar el cociente de la división anterior (<strong>5</strong>) a los valores temporales de cada celda de la lista:</p>
		<table>
			<thead>
				<tr><th>Vecina</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td>ARRIBA</td><td>0</td><td>5</td></tr>
				<tr><td>IZQUIERDA</td><td>0</td><td>5</td></tr>
				<tr><td>DERECHA</td><td>0</td><td>5</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>También sumar este cociente al valor de la celda actual:</p>
		<p><strong>0 + 5 = 5</strong></p>
	</li>
	<li>
		<p>Transferir a la celda, o celdas, de la lista, cuyo valor sea el mayor de entre todas las celdas de la lista (<strong>0</strong>), su valor temporal correspondiente:</p>
		<p><strong>ARRIBA +5,
				<br/>IZQUIERDA +5,
				<br/>DERECHA +5</strong></p>
		<p>Y sacarlas de la lista:</p>
		<table>
			<thead>
				<tr><th>Vecina</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td></td><td></td><td></td></tr>
			</tbody>
		</table>
	</li>
	<li>
La lista está vacía.
	</li>
</ol>
<p>Para todas las demás celdas con valor 20, las acciones serán equivalentes a las anteriores, solo cambiando las direcciones de las vecinas.</p>
<h4>Celda central con valor 21:</h4>
<ol>
	<li>
		<p>Hacer una lista de las celdas vecinas, de la vecindad de von Neumann, cuyo valor sea menor al de la celda actual:</p>
		<table>
			<thead>
				<tr><th>Vecina</th><th>Valor</th></tr>
			</thead>
			<tbody>
				<tr><td>ARRIBA</td><td>20</td></tr>
				<tr><td>ABAJO</td><td>20</td></tr>
				<tr><td>IZQUIERDA</td><td>20</td></tr>
				<tr><td>DERECHA</td><td>20</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>Crear valores temporales:</p>
		<table>
			<thead>
				<tr><th>Vecina</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td>ARRIBA</td><td>20</td><td>0</td></tr>
				<tr><td>ABAJO</td><td>20</td><td>0</td></tr>
				<tr><td>IZQUIERDA</td><td>20</td><td>0</td></tr>
				<tr><td>DERECHA</td><td>20</td><td>0</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>Comparar el valor de la celda actual (<strong>21</strong>) con el mayor valor de entre todas las celdas de la lista (<strong>20</strong>):</p>
		<p><strong>21 - 20 = 1</strong></p>
	</li>
	<li>
		<p>Tomar la diferencia entre estos dos valores, restarla del valor de la celda actual:</p>
		<p><strong>21 - 1 = 20</strong></p>
		<p>Dividirla, con división entera, entre todas las celdas de la lista (<strong>4</strong>) y la celda actual:</p>
		<p><strong>1/(4 + 1) = 0</strong></p>
		<p>El resto de la división (<strong>1</strong>) se devuelve al valor de la celda actual:</p>
		<p><strong>20 + 1%5 = 21</strong></p>
	</li>
	<li>
		<p>Sumar el cociente de la división anterior (<strong>0</strong>) a los valores temporales de cada celda de la lista:</p>
		<table>
			<thead>
				<tr><th>Vecina</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td>ARRIBA</td><td>20</td><td>0</td></tr>
				<tr><td>ABAJO</td><td>20</td><td>0</td></tr>
				<tr><td>IZQUIERDA</td><td>20</td><td>0</td></tr>
				<tr><td>DERECHA</td><td>20</td><td>0</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>También sumar este cociente al valor de la celda actual:</p>
		<p><strong>21 + 0 = 21</strong></p>
	</li>
	<li>
		<p>Transferir a la celda, o celdas, de la lista, cuyo valor sea el mayor de entre todas las celdas de la lista (<strong>0</strong>), su valor temporal correspondiente:</p>
		<p><strong>ARRIBA +0,
				<br/>ABAJO +0,
				<br/>IZQUIERDA +0,
				<br/>DERECHA +0</strong></p>
		<p>Y sacarlas de la lista:</p>
		<table>
			<thead>
				<tr><th>Vecina</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td></td><td></td><td></td></tr>
			</tbody>
		</table>
	</li>
	<li>La lista está vacía.
	</li>
</ol>
<p>En este caso, las acciones no surten ningún efecto.</p>
<p>La configuración resultante es la siguiente:</p>

<h3>Paso 2</h3>
<table class='five'>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>5</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>10</td><td>5</td><td>10</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>5</td><td>5</td><td>21</td><td>5</td><td>5</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>10</td><td>5</td><td>10</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>5</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
</table>
<p>Cabe destacar que las celdas de las esquinas, con valor 10, han recibido 5 de dos de sus vecinas. Estos valores se suman para obtener el valor resultante.</p>
<p>Ejecutar las acciones de nuevo:</p>
<h4>Celda de la esquina superior izquierda con valor 10:</h4>
<ol>
	<li>
		<p>En este caso, todas las vecinas tienen menor valor pero con dos valores distintos:</p>
		<table>
			<thead>
				<tr><th>Vecina</th><th>Valor</th></tr>
			</thead>
			<tbody>
				<tr><td>ARRIBA</td><td>0</td></tr>
				<tr><td>ABAJO</td><td>5</td></tr>
				<tr><td>IZQUIERDA</td><td>0</td></tr>
				<tr><td>DERECHA</td><td>5</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>Crear valores temporales:</p>
		<table>
			<thead>
				<tr><th>Vecina</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td>ARRIBA</td><td>0</td><td>0</td></tr>
				<tr><td>ABAJO</td><td>5</td><td>0</td></tr>
				<tr><td>IZQUIERDA</td><td>0</td><td>0</td></tr>
				<tr><td>DERECHA</td><td>5</td><td>0</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>Comparar el valor de la celda actual (<strong>10</strong>) con el mayor valor de entre todas las celdas de la lista (<strong>5</strong>):</p>
		<p><strong>10 - 5 = 5</strong></p>
	</li>
	<li>
		<p>Tomar la diferencia entre estos dos valores y restarla del valor de la celda actual:</p>
		<p><strong>10 - 5 = 5</strong></p>
		<p>Dividirla, con división entera, entre todas las celdas de la lista (<strong>4</strong>) y la celda actual:</p>
		<p><strong>5/(4 + 1) = 1</strong></p>
		<p>El resto de la división (<strong>0</strong>) se devuelve al valor de la celda actual:</p>
		<p><strong>5 + 5%5 = 5</strong></p>
	</li>
	<li>
		<p>Sumar el cociente de la división anterior (<strong>1</strong>) a los valores temporales de cada celda de la lista:</p>
		<table>
			<thead>
				<tr><th>Vecina</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td>ARRIBA</td><td>0</td><td>1</td></tr>
				<tr><td>ABAJO</td><td>5</td><td>1</td></tr>
				<tr><td>IZQUIERDA</td><td>0</td><td>1</td></tr>
				<tr><td>DERECHA</td><td>5</td><td>1</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>También sumar este cociente al valor de la celda actual:</p>
		<p><strong>5 + 1 = 6</strong></p>
	</li>
	<li>
		<p>Transferir a la celda, o celdas, de la lista, cuyo valor sea el mayor de entre todas las celdas de la lista (<strong>5</strong>), su valor temporal correspondiente:</p>
		<p><strong>ABAJO +1,
				<br/>DERECHA +1</strong></p>
		<p>Y sacarlas de la lista:</p>
		<table>
			<thead>
				<tr><th>Vecina</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td>ARRIBA</td><td>0</td><td>1</td></tr>
				<tr><td>IZQUIERDA</td><td>0</td><td>1</td></tr>
			</tbody>
		</table>
	</li>
	<li>
En este caso, la lista no ha quedado vacía, así que se vuelve a la acción 3.
	</li>
</ol>
<ol start='3'>
	<li>
		<p>Comparar el valor que queda en la celda actual (<strong>6</strong>) con el mayor valor de entre todas las celdas de la lista (<strong>0</strong>):</p>
		<p><strong>6 - 0 = 6</strong></p>
	</li>
	<li>
		<p>Tomar la diferencia entre estos dos valores y restarla del valor de la celda actual:</p>
		<p><strong>6 - 6 = 0</strong></p>
		<p>Dividirla, con división entera, entre todas las celdas de la lista (<strong>2</strong>) y la celda actual:</p>
		<p><strong>6/(2 + 1) = 2</strong></p>
		<p>El resto de la división (<strong>0</strong>) se devuelve al valor de la celda actual:</p>
		<p><strong>0 + 6%3 = 0</strong></p>
	</li>
	<li>
		<p>Sumar el cociente de la división anterior (<strong>2</strong>) a los valores temporales de cada celda de la lista:</p>
		<table>
			<thead>
				<tr><th>Vecina</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td>ARRIBA</td><td>0</td><td>3</td></tr>
				<tr><td>IZQUIERDA</td><td>0</td><td>3</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>También sumar este cociente al valor de la celda actual:</p>
		<p><strong>0 + 2 = 2</strong></p>
	</li>
	<li>
		<p>Transferir a la celda, o celdas, de la lista, cuyo valor sea el mayor de entre todas las celdas de la lista (<strong>0</strong>), su valor temporal correspondiente:</p>
		<p><strong>ARRIBA +3,
				<br/>IZQUIERDA +3</strong></p>
		<p>Y sacarlas de la lista</p>
		<table>
			<thead>
				<tr><th>Vecina</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td></td><td></td><td></td></tr>
			</tbody>
		</table>
	</li>
	<li>La lista está vacía.
	</li>
</ol>
<p>Ejecutar las acciones para el resto de celdas para obtener la configuración del siguiente paso:</p>

<h3>Paso 3</h3>
<table class='seven'>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>1</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>4</td><td>2</td><td>4</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>4</td><td>2</td><td>10</td><td>2</td><td>4</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>1</td><td>2</td><td>10</td><td>9</td><td>10</td><td>2</td><td>1</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>4</td><td>2</td><td>10</td><td>2</td><td>4</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>4</td><td>2</td><td>4</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>1</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
</table>
<p>Continuar hasta que el valor esté tan repartido que las acciones no surtan ningún efecto.</p>

<h3>Paso 4</h3>
<table class='nine'>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>1</td><td>1</td><td>1</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>2</td><td>2</td><td>4</td><td>2</td><td>2</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>1</td><td>2</td><td>6</td><td>4</td><td>6</td><td>2</td><td>1</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>1</td><td>4</td><td>4</td><td>9</td><td>4</td><td>4</td><td>1</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>1</td><td>2</td><td>6</td><td>4</td><td>6</td><td>2</td><td>1</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>2</td><td>2</td><td>4</td><td>2</td><td>2</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>1</td><td>1</td><td>1</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
</table>

<h3>Paso 5</h3>
<table class='nine'>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>1</td><td>2</td><td>1</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>2</td><td>3</td><td>3</td><td>3</td><td>2</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>1</td><td>3</td><td>4</td><td>5</td><td>4</td><td>3</td><td>1</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>2</td><td>3</td><td>5</td><td>5</td><td>5</td><td>3</td><td>2</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>1</td><td>3</td><td>4</td><td>5</td><td>4</td><td>3</td><td>1</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>2</td><td>3</td><td>3</td><td>3</td><td>2</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>1</td><td>2</td><td>1</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
</table>

<h3>Paso 6</h3>
<table class='nine'>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>1</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>2</td><td>1</td><td>2</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>2</td><td>2</td><td>4</td><td>2</td><td>2</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>2</td><td>2</td><td>4</td><td>4</td><td>4</td><td>2</td><td>2</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>1</td><td>1</td><td>4</td><td>4</td><td>5</td><td>4</td><td>4</td><td>1</td><td>1</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>2</td><td>2</td><td>4</td><td>4</td><td>4</td><td>2</td><td>2</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>2</td><td>2</td><td>4</td><td>2</td><td>2</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>2</td><td>1</td><td>2</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>1</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
</table>


<h3>Paso 7</h3>
<table class='nine'>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>1</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>2</td><td>2</td><td>2</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>2</td><td>2</td><td>3</td><td>2</td><td>2</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>2</td><td>2</td><td>4</td><td>4</td><td>4</td><td>2</td><td>2</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>4</td><td>3</td><td>2</td><td>1</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>2</td><td>2</td><td>4</td><td>4</td><td>4</td><td>2</td><td>2</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>2</td><td>2</td><td>3</td><td>2</td><td>2</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>2</td><td>2</td><td>2</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
	<tr>
		<td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>1</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td>
	</tr>
</table>
<p>FIN</p>