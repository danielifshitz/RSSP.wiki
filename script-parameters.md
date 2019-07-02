to run the script, write in the command line: python3 rssp.py [parameters]<br>
the script have 9 parameters:
1) problem numbers - required parameter.<br>
'-p' or '--problem_number' in the command line.<br>
the number can be pass separate by comma and sequence numbers can be pass with "-".<br>
example: -p "1, 3, 5-8, 10".<br>
the script will solve the 1,3,5,6,7,8,10 problems.<br>

2) disable graph - optional parameter.<br>
'-g' or '--graph_solution' in the command line.<br>
this flag will disable the output graph.<br>
used when only the data requireds<br>

3) Cplex integer solution - optional parameter.<br>
'-c' or '--cplex_auto_solution' in the command line.<br>
if selected, the script will use the Cplex platform to solve the problem/s without our B&B algorithm.<br>
** cplex solution can be influenced by the Xi,m,r,ls order.<br>

4) calculating UB - optional parameter.<br>
'--ub' in the command line.<br>
there are 3 options of UB:<br>
a. greedy - run 4 greedy algorithms and select the best as the UB<br>
b. GA- run genetic algorithm 4 times and select the best as the UB<br>
c. both - run both and take the best as the UB<br>
example: --ub greedy.<br>

5) SP - optional parameter.<br>
'--sp' in the command line.<br>
if selected the SP method will be used the in the B&B algorithm.<br>

6) open by labels - optional parameter.<br>
'-l' or '--init_resource_by_labels' in the command line.<br>
if selected, the node in the B&B tree will create |Lr| sons, according to the selected Xi,m,r,l.<br>

7) sort Xi,m,r,l by operations preferences - optional parameter.<br>
'pre' in the command line.<br>
if selected, the Xi,m,r,ls will be sorted by the operation preferences, the less preferences operations, the more the Xi,m,r,l will be at the beginning.<br>
by adding the --revers after this parameter, the Xi,m,r,l will be sorted in revers order.
example: pre --revers.<br>

8) sort Xi,m,r,l by resource use frequency - optional parameter.<br>
'res' in the command line.<br>
if selected, the Xi,m,r,ls will be sorted by the resource use frequency, the more the resource used, the more the Xi,m,r,l will be at the beginning.<br>
by adding the --revers after this parameter, the Xi,m,r,l will be sorted in revers order.
example: res--revers.<br>

9) solve using all options - optional parameter.<br>
'-a', "--all_flags" in the command line.<br>
for each selected problem run all 16 options:<br>
{normal, operation sort, resource sort, revers resource sort} X {normal, open by labels, sp, sp + open by labels}<br>