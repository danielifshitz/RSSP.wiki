the script have # type of parameters:
1) problem number - required parameter.<br>
&emsp aa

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
    parser.add_argument('-p', '--problem_number', type=check_problem_number, required=True,
        help='the wanted problems number to be solved. for range of problems use "-". to solve multi ranges seperate them by ",". exsample: "1-10, 15, 16, 18-21"')
    parser.add_argument('-c', '--cplex_auto_solution', action='store_true',
        help='use cplex librarys for full MILP solution')
    parser.add_argument('-l', '--init_resource_by_labels', action='store_true',
        help='try initialze every resources lables one by one')
    parser.add_argument('--sp', action='store_true',
        help='divide the problem to SP\'s')
    parser.add_argument('-g', "--graph_solution", action='store_false',
        help='disable the show of the solution with graphs')
    parser.add_argument('-a', "--all_flags", action='store_true',
        help='for each every selected problem run all 16 options')