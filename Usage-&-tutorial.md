#####Usage
elastic program is called in command line. Open a terminal and type

    elastic --help

or

    elastic -h

to know the list of options and flags. The square braces indicate optional arguments. Some commands have flags, some others do no. Some flags are optional, some are mandatory. The help output looks like this:

    usage: elastic [+/-v | -h] [-t typ] [-e err] [-n nit] source_file[.mesh] [-s data_file[.sol]] [-o output_file[.sol]]
 
The options and flags are:

    --help       show the syntax and exit.
    --version    show the version and date of release and exit.

    -t typ       specify the type of FE space: 1: P1, 2: P2
    -v           suppress any message (for use with function call).
    +v           increase the verbosity level for output.

#####Online tutorial