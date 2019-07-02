to run the script, write in the command line: python3 rssp.py [parameters]<br>
the script have # parameters:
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
a. greedy<br>
b. GA<br>
c. greedy + GA<br>

5) SP - optional parameter.<br>
'--sp' in the command line.<br>
this flag will use the SP method in the B&B algorithm.<br>

6) open by labels - optional parameter.<br>
'-l' or '--init_resource_by_labels' in the command line.<br>
if selected, the node in the B&B tree will create |Lr| sons, according to the selected Xi,m,r,l.<br>

parser.add_argument('--ub', choices=['ga', 'greedy', 'both'],
        help='run 4 GA or/and 4 different greedy algorithm to calculate problems UB')
    preferences_parser = subparsers.add_parser('pre',
        help='sort Xi,m,r,l by operation preferences')
    preferences_parser.add_argument('-r', '--reverse', action='store_true',
        help='use reverse sort of the preferences')
    resources_parser = subparsers.add_parser('res',
        help='sort Xi,m,r,l by resources')
    resources_parser.add_argument('-r', '--reverse', action='store_true',
        help='use reverse sort of the resources')
    parser.add_argument('-a', "--all_flags", action='store_true',
        help='for each every selected problem run all 16 options')