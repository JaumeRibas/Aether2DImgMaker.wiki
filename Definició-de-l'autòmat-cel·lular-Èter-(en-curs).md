<h1>Èter</h1>
<p>Autòmat cel·lular en el qual cada cel·la de la quadrícula té un valor numèric enter. Aquest valor es transfereix entre cel·les veïnes seguint un conjunt de regles. El valor total de la quadrícula sempre es conserva.</p>

<h2>Definició:</h2>
<p>A cada pas, les següents accions s'executen per a cada cel·la:</p>
<ol>
	<li>Fer una llista de les cel·les veïnes, del veïnatge de von Neumann, amb valor menor al de la cel·la actual. Si cap cel·la compleix aquesta condició, no executar cap més acció.</li>
	<li>Crear un valor temporal per a cada cel·la de la llista anterior, inicialitzat a zero.</li>
	<li>Comparar el valor de la cel·la actual amb el major valor d'entre totes les cel·les de la llista.</li>
	<li>Prendre la diferència entre aquests dos valors, restar-la del valor de la cel·la actual i dividir-la, amb divisió entera, entre totes les cel·les de la llista i la cel·la actual. El residu de la divisió es retorna al valor de la cel·la actual.</li>
	<li>Sumar el quocient de la divisió anterior als valors temporals de cada cel·la de la llista.</li>
	<li>També sumar aquest quocient al valor de la cel·la actual.</li>
	<li>Transferir a la cel·la, o cel·les, de la llista, amb valor igual al valor més gran d'entre totes les cel·les de la llista, el seu valor temporal corresponent. I treure-les de la llista.</li>
	<li>Si la llista no ha quedat buida, tornar a l'acció 3. Cal destacar que el valor de la cel·la actual pot haver-se reduït, mentre que el valor de les cel·les que queden a la llista no ha canviat. Només els seus valors temporals poden haver augmentat.</li>
</ol>
<p>Els valors de les cel·les de la quadrícula, en el següent pas del model, són el resultat de sumar al valor restant de cadascuna, els valors que els han transferit les seves cel·les veïnes.</p>
<p>Ja que el valor que una cel·la transfereix a una de les seves veïnes depèn dels valors de les seves altres veïnes, no n'hi ha prou amb només conèixer el valor d'una cel·la i el seu veïnatge de von Neumann, en un pas donat, per a calcular el valor que aquesta cel·la tindrà en el següent pas.</p>

<h2>Exemple en 2D:</h2>

<h3>Pas 0</h3>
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
<p>
Comença amb una quadrícula infinita on totes les cel·les tenen valor 0, excepte una cel·la que té valor 101.</p>
<h4>Executar les accions per a la cel·la amb valor 101:</h4>
<ol>
	<li>
		<p>
Fer una llista de les cel·les veïnes, del veïnatge de von Neumann, amb valor menor al de la cel·la actual. En aquest exemple, les quatre veïnes tenen un valor menor (<strong>0</strong>):</p>
		<table>
			<thead>
				<tr><th>Veïna</th><th>Valor</th></tr>
			</thead>
			<tbody>
				<tr><td>DALT</td><td>0</td></tr>
				<tr><td>BAIX</td><td>0</td></tr>
				<tr><td>ESQUERRA</td><td>0</td></tr>
				<tr><td>DRETA</td><td>0</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>Crear valors temporals:</p>
		<table>
			<thead>
				<tr><th>Veïna</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td>DALT</td><td>0</td><td>0</td></tr>
				<tr><td>BAIX</td><td>0</td><td>0</td></tr>
				<tr><td>ESQUERRA</td><td>0</td><td>0</td></tr>
				<tr><td>DRETA</td><td>0</td><td>0</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>Comparar el valor de la cel·la actual (<strong>101</strong>) amb el valor més gran d'entre totes les cel·les de la llista (<strong>0</strong>):</p>
		<p><strong>101 - 0 = 101</strong></p>
	</li>
	<li>
		<p>Prendre la diferència entre aquests dos valors i restar-la del valor de la cel·la actual:</p>
		<p><strong>101 - 101 = 0</strong></p>
		<p>Dividir-la, amb divisió entera, entre totes les cel·les de la llista (<strong>4</strong>) i la cel·la actual:</p>
		<p><strong>101/(4 + 1) = 20</strong></p>
		<p>El residu de la divisió (<strong>1</strong>) es retorna al valor de la cel·la actual:</p>
		<p><strong>0 + 101%5 = 1</strong></p>
	</li>
	<li>
		<p>Sumar el quocient de la divisió anterior (<strong>20</strong>) als valors temporals de cada cel·la de la llista:</p>
		<table>
			<thead>
				<tr><th>Veïna</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td>DALT</td><td>0</td><td>20</td></tr>
				<tr><td>BAIX</td><td>0</td><td>20</td></tr>
				<tr><td>ESQUERRA</td><td>0</td><td>20</td></tr>
				<tr><td>DRETA</td><td>0</td><td>20</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>També sumar aquest quocient al valor de la cel·la actual:</p>
		<p><strong>1 + 20 = 21</strong></p>
	</li>
	<li>
		<p>Transferir a la cel·la, o cel·les, de la llista, amb valor igual al valor més gran d'entre totes les cel·les de la llista (<strong>0</strong>), el seu valor temporal corresponent:</p>
		<p><strong>DALT +20,
				<br/>BAIX +20,
				<br/>ESQUERRA +20,
				<br/>DRETA +20</strong></p>
		<p>I treure-les de la llista:</p>
		<table>
			<thead>
				<tr><th>Veïna</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td></td><td></td><td></td></tr>
			</tbody>
		</table>
	</li>
	<li>
La llista està buida.
	</li>
</ol>
<p>La configuració resultant és la següent:</p>

<h3>Pas 1</h3>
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
<p>Executar les accions de nou:</p>
<h4>Cel·la de dalt amb valor 20:</h4>
<ol>
	<li>
		<p>En aquest cas, només afegim tres cel·les veïnes a la llista, ja que l'altra veïna té un valor major que el de la cel·la actual (<strong>BAIX: 21</strong>):</p>
		<table>
			<thead>
				<tr><th>Veïna</th><th>Valor</th></tr>
			</thead>
			<tbody>
				<tr><td>DALT</td><td>0</td></tr>
				<tr><td>ESQUERRA</td><td>0</td></tr>
				<tr><td>DRETA</td><td>0</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>Crear valors temporals:</p>
		<table>
			<thead>
				<tr><th>Veïna</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td>DALT</td><td>0</td><td>0</td></tr>
				<tr><td>ESQUERRA</td><td>0</td><td>0</td></tr>
				<tr><td>DRETA</td><td>0</td><td>0</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>Comparar el valor de la cel·la actual (<strong>20</strong>) amb el valor més gran d'entre totes les cel·les de la llista (<strong>0</strong>):</p>
		<p><strong>20 - 0 = 20</strong></p>
	</li>
	<li>
		<p>Prendre la diferència entre aquests dos valors i restar-la del valor de la cel·la actual:</p>
		<p><strong>20 - 20 = 0</strong></p>
		<p>Dividir-la, amb divisió entera, entre totes les cel·les de la llista (<strong>3</strong>) i la cel·la actual:</p>
		<p><strong>20/(3 + 1) = 5</strong></p>
		<p>El residu de la divisió (<strong>0</strong>) es retorna al valor de la cel·la actual:</p>
		<p><strong>0 + 20%4 = 0</strong></p>
	</li>
	<li>
		<p>Sumar el quocient de la divisió anterior (<strong>5</strong>) als valors temporals de cada cel·la de la llista:</p>
		<table>
			<thead>
				<tr><th>Veïna</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td>DALT</td><td>0</td><td>5</td></tr>
				<tr><td>ESQUERRA</td><td>0</td><td>5</td></tr>
				<tr><td>DRETA</td><td>0</td><td>5</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>També sumar aquest quocient al valor de la cel·la actual:</p>
		<p><strong>0 + 5 = 5</strong></p>
	</li>
	<li>
		<p>Transferir a la cel·la, o cel·les, de la llista, amb valor igual al valor més gran d'entre totes les cel·les de la llista (<strong>0</strong>), el seu valor temporal corresponent:</p>
		<p><strong>DALT +5,
				<br/>ESQUERRA +5,
				<br/>DRETA +5</strong></p>
		<p>I treure-les de la llista:</p>
		<table>
			<thead>
				<tr><th>Veïna</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td></td><td></td><td></td></tr>
			</tbody>
		</table>
	</li>
	<li>La llista està buida.</li>
</ol>
<p>Per a totes les altres cel·les amb valor 20, les accions seran equivalents a les anteriors, només canviant les direccions de les veïnes.</p>
<h4>Cel·la central amb valor 21:</h4>
<ol>
	<li>
		<p>Fer una llista de les cel·les veïnes, del veïnatge de von Neumann, amb valor menor al de la cel·la actual:</p>
		<table>
			<thead>
				<tr><th>Veïna</th><th>Valor</th></tr>
			</thead>
			<tbody>
				<tr><td>DALT</td><td>20</td></tr>
				<tr><td>BAIX</td><td>20</td></tr>
				<tr><td>ESQUERRA</td><td>20</td></tr>
				<tr><td>DRETA</td><td>20</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>Crear valors temporals:</p>
		<table>
			<thead>
				<tr><th>Veïna</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td>DALT</td><td>20</td><td>0</td></tr>
				<tr><td>BAIX</td><td>20</td><td>0</td></tr>
				<tr><td>ESQUERRA</td><td>20</td><td>0</td></tr>
				<tr><td>DRETA</td><td>20</td><td>0</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>Comparar el valor de la cel·la actual (<strong>21</strong>) amb el valor més gran d'entre totes les cel·les de la llista (<strong>20</strong>):</p>
		<p><strong>21 - 20 = 1</strong></p>
	</li>
	<li>
		<p>Prendre la diferència entre aquests dos valors i restar-la del valor de la cel·la actual:</p>
		<p><strong>21 - 1 = 20</strong></p>
		<p>Dividir-la, amb divisió entera, entre totes les cel·les de la llista (<strong>4</strong>) i la cel·la actual:</p>
		<p><strong>1/(4 + 1) = 0</strong></p>
		<p>El residu de la divisió (<strong>1</strong>) es retorna al valor de la cel·la actual:</p>
		<p><strong>20 + 1%5 = 21</strong></p>
	</li>
	<li>
		<p>Sumar el quocient de la divisió anterior (<strong>0</strong>) als valors temporals de cada cel·la de la llista:</p>
		<table>
			<thead>
				<tr><th>Veïna</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td>DALT</td><td>20</td><td>0</td></tr>
				<tr><td>BAIX</td><td>20</td><td>0</td></tr>
				<tr><td>ESQUERRA</td><td>20</td><td>0</td></tr>
				<tr><td>DRETA</td><td>20</td><td>0</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>També sumar aquest quocient al valor de la cel·la actual:</p>
		<p><strong>21 + 0 = 21</strong></p>
	</li>
	<li>
		<p>Transferir a la cel·la, o cel·les, de la llista, amb valor igual al valor més gran d'entre totes les cel·les de la llista (<strong>0</strong>), el seu valor temporal corresponent:</p>
		<p><strong>DALT +0,
				<br/>BAIX +0,
				<br/>ESQUERRA +0,
				<br/>DRETA +0</strong></p>
		<p>I treure-les de la llista:</p>
		<table>
			<thead>
				<tr><th>Veïna</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td></td><td></td><td></td></tr>
			</tbody>
		</table>
	</li>
	<li>La llista està buida.</li>
</ol>
<p>En este caso, las acciones no surten ningún efecto.</p>
<p>La configuració resultant és la següent:</p>

<h3>Pas 2</h3>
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
<p>Executar les accions de nou:</p>
<h4>Celda de la esquina superior izquierda con valor 10:</h4>
<ol>
	<li>
		<p>En este caso, todas las vecinas tienen menor valor pero con dos valores distintos:</p>
		<table>
			<thead>
				<tr><th>Veïna</th><th>Valor</th></tr>
			</thead>
			<tbody>
				<tr><td>DALT</td><td>0</td></tr>
				<tr><td>BAIX</td><td>5</td></tr>
				<tr><td>ESQUERRA</td><td>0</td></tr>
				<tr><td>DRETA</td><td>5</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>Crear valors temporals:</p>
		<table>
			<thead>
				<tr><th>Veïna</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td>DALT</td><td>0</td><td>0</td></tr>
				<tr><td>BAIX</td><td>5</td><td>0</td></tr>
				<tr><td>ESQUERRA</td><td>0</td><td>0</td></tr>
				<tr><td>DRETA</td><td>5</td><td>0</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>Comparar el valor de la cel·la actual (<strong>10</strong>) amb el valor més gran d'entre totes les cel·les de la llista (<strong>5</strong>):</p>
		<p><strong>10 - 5 = 5</strong></p>
	</li>
	<li>
		<p>Prendre la diferència entre aquests dos valors i restar-la del valor de la cel·la actual:</p>
		<p><strong>10 - 5 = 5</strong></p>
		<p>Dividir-la, amb divisió entera, entre totes les cel·les de la llista (<strong>4</strong>) i la cel·la actual:</p>
		<p><strong>5/(4 + 1) = 1</strong></p>
		<p>El residu de la divisió (<strong>0</strong>) es retorna al valor de la cel·la actual:</p>
		<p><strong>5 + 5%5 = 5</strong></p>
	</li>
	<li>
		<p>Sumar el quocient de la divisió anterior (<strong>1</strong>) als valors temporals de cada cel·la de la llista:</p>
		<table>
			<thead>
				<tr><th>Veïna</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td>DALT</td><td>0</td><td>1</td></tr>
				<tr><td>BAIX</td><td>5</td><td>1</td></tr>
				<tr><td>ESQUERRA</td><td>0</td><td>1</td></tr>
				<tr><td>DRETA</td><td>5</td><td>1</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>També sumar aquest quocient al valor de la cel·la actual:</p>
		<p><strong>5 + 1 = 6</strong></p>
	</li>
	<li>
		<p>Transferir a la cel·la, o cel·les, de la llista, amb valor igual al valor més gran d'entre totes les cel·les de la llista (<strong>5</strong>), el seu valor temporal corresponent:</p>
		<p><strong>BAIX +1,
				<br/>DRETA +1</strong></p>
		<p>I treure-les de la llista:</p>
		<table>
			<thead>
				<tr><th>Veïna</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td>DALT</td><td>0</td><td>1</td></tr>
				<tr><td>ESQUERRA</td><td>0</td><td>1</td></tr>
			</tbody>
		</table>
	</li>
	<li>
En este caso, la lista no ha quedado vacía, así que se vuelve a la acción 3.
	</li>
</ol>
<ol start='3'>
	<li>
		<p>Comparar el valor que queda en la celda actual (<strong>6</strong>) amb el valor més gran d'entre totes les cel·les de la llista (<strong>0</strong>):</p>
		<p><strong>6 - 0 = 6</strong></p>
	</li>
	<li>
		<p>Prendre la diferència entre aquests dos valors i restar-la del valor de la cel·la actual:</p>
		<p><strong>6 - 6 = 0</strong></p>
		<p>Dividir-la, amb divisió entera, entre totes les cel·les de la llista (<strong>2</strong>) i la cel·la actual:</p>
		<p><strong>6/(2 + 1) = 2</strong></p>
		<p>El residu de la divisió (<strong>0</strong>) es retorna al valor de la cel·la actual:</p>
		<p><strong>0 + 6%3 = 0</strong></p>
	</li>
	<li>
		<p>Sumar el quocient de la divisió anterior (<strong>2</strong>) als valors temporals de cada cel·la de la llista:</p>
		<table>
			<thead>
				<tr><th>Veïna</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td>DALT</td><td>0</td><td>3</td></tr>
				<tr><td>ESQUERRA</td><td>0</td><td>3</td></tr>
			</tbody>
		</table>
	</li>
	<li>
		<p>També sumar aquest quocient al valor de la cel·la actual:</p>
		<p><strong>0 + 2 = 2</strong></p>
	</li>
	<li>
		<p>Transferir a la cel·la, o cel·les, de la llista, amb valor igual al valor més gran d'entre totes les cel·les de la llista (<strong>0</strong>), el seu valor temporal corresponent:</p>
		<p><strong>DALT +3,
				<br/>ESQUERRA +3</strong></p>
		<p>I treure-les de la llista</p>
		<table>
			<thead>
				<tr><th>Veïna</th><th>Valor</th><th>Valor temporal</th></tr>
			</thead>
			<tbody>
				<tr><td></td><td></td><td></td></tr>
			</tbody>
		</table>
	</li>
	<li>La llista està buida.</li>
</ol>
<p>Ejecutar las acciones para el resto de celdas para obtener la configuración del siguiente paso:</p>

<h3>Pas 3</h3>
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

<h3>Pas 4</h3>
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

<h3>Pas 5</h3>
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

<h3>Pas 6</h3>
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


<h3>Pas 7</h3>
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