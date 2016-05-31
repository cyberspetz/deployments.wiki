Cheatsheet:

    A; B    Run A and then B, regardless of success of A
    A && B  Run B if A succeeded
    A || B  Run B if A failed
    A &     Run A in background.

Commands:

    $? - status of last executed command e.g. if exit code was 2 it will show 2

Report line number error
    #! /bin/bash

    err_report() {
        echo "Error on line $1"
    }

    trap 'err_report $LINENO' ERR
    echo hello | grep foo  # This is line number 9