<h1>Endless Aether</h1>
<p>Cellular automaton in which every cell in the grid has an numeric value. 
This value is transferred between neighboring cells following a set of rules. The total value of the grid is always conserved.</p>

<h2>Definition:</h2>
<p>Each step, the following actions are performed for every cell:</p>
<ol>
<li>Create a temporary value for each von Neumann neighbor of the cell, initialized to zero. This temporary value will be transfered to each neighbor at the last action.</li>
<li>Compare the value of the current cell with those of its von Neumann neighbors to see if there are any neighbors with smaller value. If there aren't any skip to the last action.</li>
<li>From the values of these neighbors, pick the greatest of them and get the difference between the current cell's value and this value.</li>
<li>Subtract this value difference from the current cell's value, and divide it evenly between the neighbors with smaller value and the current cell.</li>
<li>Add the quotient of this division to the temporary values of these neighbors and to the current cell's value, and jumb back to action two. Note that the value of the current cell has decreased, while the values of its neighbors has not changed. Only the temporary values of those with smaller value have increased.</li>
<li>Transfer to the neighbors their corresponding temporary values.</li>
</ol>
<p>The values of the cells at the next step result from adding to each cell's remaining value the value transferred to them by their neighbors.</p>
<p>Note that the value transferred to a neighbor depends on the values of the other neighbors. For this reason, it is not enough to know the value of a cell and its von Neumann neighborhood at a given step, to know the value this cell will have at the next step.</p>