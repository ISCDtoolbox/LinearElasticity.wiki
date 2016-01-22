#####Usage
elastic program is called in command line. Open a terminal and type

    elastic --help

or

    elastic -h

to know the list of options and flags. The square braces indicate optional arguments. Some commands have flags, some others do no. Some flags are optional, some are mandatory. The help output looks like this:

    usage: elastic [+/-v | -h] [-n nit] [-r res] [-t typ] source_file[.mesh] [-s data_file[.sol]] [-o output_file[.sol]]
 
The options and flags are:

    --help       show the syntax and exit.
    --version    show the version and date of release and exit.

    -n nit       number of iterations max for convergence 
    -r res       value of the residual (Krylov space) for convergence
    -t typ       specify the type of FE space: 1: P1, 2: P2
    -v           suppress any message (for use with function call).
    +v           increase the verbosity level for output.

    source_file.mesh      name of the mesh file
    data_file.sol         name of file containing the initial solution or boundary conditions
    output_file.sol       name of the output file (displacement field)

#####Online tutorial