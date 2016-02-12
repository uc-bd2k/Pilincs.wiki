<pre>Input matrix is:

 A    5    4    3
 B    NA   1    4
 C    NA   4    6
 D    4    2    8


 After NA replacement with column average:

 A    5    4    3
 B    4.5  1    4
 C    4.5  4    6
 D    4    2    8

Ranks are:

 A    iv   iii   i
 B    ii   i     ii
 C    ii   iii   iii
 D    i    ii    iv

 After ordering we have a temporary matrix,

 A    4     1   3
 B    4.5   2   4
 C    4.5   4   6
 D    5     4   8

 from which we can calculate row-wide averages, see how duplicates are dealt with.

 A (4 1 3)/3 = 2.66 = rank i
 B (4.5 2 4)/3 = 3.5 = rank ii
 C (4.5 4 6)/3 = 4.83 = rank iii
 D (5 4 8)/3 = 5.66 = rank iv

 Normalized matrix is:

 A    5.66      4.83    2.66
 B    3.5       2.66    3.5
 C    3.5       4.83    4.83
 D    2.66      3.5     5.66
</pre>
In the normalized matrix we should have similar moments for each column.