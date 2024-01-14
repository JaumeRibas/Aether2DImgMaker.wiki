<h1>Gira-sol</h1>
<p>Autòmat cel·lular que reparteix un valor enter per una quadrícula.</p>

<h2>Definició:</h2>
<p>A cada pas, el valor de cada cel·la es divideix entre ella mateixa i les seves veïnes del veïnatge de von Neumann. Es divideix mitjançant divisió entera, i el residu de la divisió es queda en la mateixa cel·la. Els valors que acaben a la mateixa cel·la se sumen. El procés acaba una vegada totes les cel·les tenen un valor massa petit per a dividir-lo.</p>

<h2>Exemple en 2D:</h2>

<h3>Pas 0</h3>
<table class='five'>
<tr><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td></tr>
<tr><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td></tr>
<tr><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>32</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td></tr>
<tr><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td></tr>
<tr><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td><td>&nbsp;&nbsp;&nbsp;</td></tr>
</table>

<p>Comença amb una quadrícula infinita amb totes les cel·les amb valor 0, excepte una cel·la amb valor 32.</p>
<h3>Pas 1</h3>
<table class='five'>
<tr><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td></tr>
<tr><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td><td>6</td><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td></tr>
<tr><td>&nbsp;&nbsp;</td><td>6</td><td>8</td><td>6</td><td>&nbsp;&nbsp;</td></tr>
<tr><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td><td>6</td><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td></tr>
<tr><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td><td>&nbsp;&nbsp;</td></tr>
</table>

<p>Dividir el 32 entre la seva cel·la i les seves cel·les veïnes (dalt, baix, esquerra, dreta i centre):</p>
<p>32/5 = 6</p>
<p>Col·locar el resultat a cada cel·la, i sumar el residu (2) a la cel·la central:</p>
<p>6 + 2 = 8</p>

<h3>Pas 2</h3>
<table class='five'>
<tr><td>&nbsp;</td><td>&nbsp;</td><td>1</td><td>&nbsp;</td><td>&nbsp;</td></tr>
<tr><td>&nbsp;</td><td>2</td><td>3</td><td>2</td><td>&nbsp;</td></tr>
<tr><td>1</td><td>3</td><td>8</td><td>3</td><td>1</td></tr>
<tr><td>&nbsp;</td><td>2</td><td>3</td><td>2</td><td>&nbsp;</td></tr>
<tr><td>&nbsp;</td><td>&nbsp;</td><td>1</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>

<p>Repetir el procés per a cada cel·la, sumant els valors que acaben a la mateixa cel·la.</p>
<p>El nou valor d'una cel·la donada és el resultat de sumar el quocient de la divisió de les seves quatre veïnes, el quocient de la seva pròpia divisió i el residu de la seva pròpia divisió. Per exemple, per a la cel·la central:</p> 
<p>4×6/5 + 8/5 + 8%5 = 4 + 1 + 3 = 8</p>
<p>En aquest pas tots els valors, excepte el 8 central, són menors a 5.</p>

<h3>Pas 3</h3>
<table class='five'>
<tr><td>&nbsp;</td><td>&nbsp;</td><td>1</td><td>&nbsp;</td><td>&nbsp;</td></tr>
<tr><td>&nbsp;</td><td>2</td><td>4</td><td>2</td><td>&nbsp;</td></tr>
<tr><td>1</td><td>4</td><td>4</td><td>4</td><td>1</td></tr>
<tr><td>&nbsp;</td><td>2</td><td>4</td><td>2</td><td>&nbsp;</td></tr>
<tr><td>&nbsp;</td><td>&nbsp;</td><td>1</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>

<p>Per a acabar, dividir el 8 central. Sumar l'1 resultant a les seves veïnes i deixar el 3 restant més un 1 al centre.</p>
<p>Atès que ara totes les cel·les tenen un valor menor a 5, es considera que aquest és l'últim pas.
</p>