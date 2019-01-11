### A MILP equations example and how to convert it to cplex parameters:
 
object equation:
* maximize 9 x0 + 5 x1 + 6 x2 + 4 x3

subject equations:
* 6 x0 + 3 x1 + 5 x2 + 2 x3 ≤ 10
* 1 x2 + 1 x3 ≤ 1
* −1 x0 + 1 x3 ≤ 0
* −1 x1 + 1 x3 ≤ 0

Bounds:
* 0 ≤ x0 ≤ 1
* 0 ≤ x1 ≤ 1
* 0 ≤ x2 ≤ 1
* 0 ≤ x3 ≤ 1


first of all we will create a new object equation:<br>
&emsp; maximize x4<br>
&emsp; 0 ≤ x4 < infinity<br>


and we will add new subject equation:<br>
&emsp; 9 x0 + 5 x1 + 6 x2 + 4 x3 + -1 x4 = 0 <br>


to run the cplex Properly we need to use 11 parameters:
1. obj - list that represents object equation coefficients
2. ub - list that represents x's UB
3. lb - list that represents x's LB
4. ctype - string that represents x's type: <br>
'C' - float <br>
'I' - integer <br>
'B' - boolean
5. colnames - list that represents columns name
6. rhs - list that represents the right side of the subject equations
7. rownames - list that represents rows name
8. sense - string that represents subject equations type: <br>
'>=' - 'G' <br>
'=' - 'E' <br>
'<=' - 'L'
9. rows - list that represents the rows number
10. cols - list that represents the column number
11. vals - list that represents the coefficients at the (row,column) for subject equations
<br> <br>

now we need to initialize our parameters: <br>
1. obj = [0, 0, 0, 0, 1] <br>
maximize x4 <br>

2. ub = [1, 1, 1, 1, cplex.infinity] <br>
0 ≤ x0 ≤ *1* <br>
0 ≤ x1 ≤ *1* <br>
0 ≤ x2 ≤ *1* <br>
0 ≤ x3 ≤ *1* <br>
0 ≤ x4 < *infinity* <br>

3. lb = [0, 0, 0, 0, 0] <br>
*0* ≤ x0 <= 1 <br>
*0* ≤ x1 <= 1 <br>
*0* ≤ x2 <= 1 <br>
*0* ≤ x3 <= 1 <br>
*0* < x4 < infinity <br>

4. ctype = "CCCCC" <br>
x0,x1,x2,x3,x4 - float <br>

5. colnames = ["x0", "x1", "x2", "x3", "x4"] <br>
name of the variables <br>

6. rhs = [0, 10, 1, 0, 0] <br>
9 x0 + 5 x1 + 6 x2 + 4 x3 + -1 x4 = *0* <br>
6 x0 + 3 x1 + 5 x2 + 2 x3 ≤ *10* <br>
1 x2 + 1 x3 ≤ *1* <br>
−1 x0 + 1 x3 ≤ *0* <br>
-1 x1 + 1 x3 ≤ *0* <br>

7. rownames = ["r0","r1", "r2", "r3", "r4"] <br>
name of the rows <br>

8. sense = "ELLLL" <br>
9 x0 + 5 x1 + 6 x2 + 4 x3 + -1 x4 *=* 0 <br>
6 x0 + 3 x1 + 5 x2 + 2 x3 *≤* 10 <br>
1 x2 + 1 x3 *≤* 1 <br>
−1 x0 + 1 x3 *≤* 0 <br>
−1 x1 + 1 x3 *≤* 0 <br>

9. rows = [0, 0, 0, 0, 0, 1, 1, 1, 1, 2, 2, 3, 3, 4, 4] <br>

10. cols = [0, 1, 2, 3, 4, 0, 1, 2, 3, 2, 3, 0, 2, 1, 3] <br>

11. vals = [9, 5, 6, 4, -1, 6, 3, 5, 2, 1, 1, -1, 1, -1, 1] <br>
*9* x0 + *5* x1 + *6* x2 + *4* x3 + *-1* x4 = 0 <br>
*6* x0 + *3* x1 + *5* x2 + *2* x3 ≤ 10 <br>
*1* x2 + *1* x3 ≤ 1 <br>
*−1* x0 + *1* x3 ≤ 0 <br>
*−1* x1 + *1* x3 ≤ 0