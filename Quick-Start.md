## Octopus

To use the `octopus package` just do the following:

1. Set the environment variable `OCTOPUS_INSTALL_PATH` to the directory containing the `octopus.tcl` and `pkgIndex.tcl` files

        joe@moon> export OCTOPUS_INSTALL_PATH=</directory/where/octopus/files/are/stored/>

2. Add to your TCL script

        lappend auto_path $env(OCTOPUS_INSTALL_PATH)
        package require octopus   0.1
        namespace import ::octopus::* ; # if you would like to use the exported procedures without ::octopus:: prefix

To find out what procedures are exported check the Section [[octopus - Under the Hood.]]

## octopusRC

To use the `octopusrc package` just do the following:

1. Set the environment variable `OCTOPUS_INSTALL_PATH` to the location of the `octopusRC.tcl` and `pkgIndex.tcl` files

        joe@moon> export OCTOPUS_INSTALL_PATH=/directory/where/octopus/files/are/stored/

2. Add to your TCL script

        lappend auto_path $env(OCTOPUS_INSTALL_PATH)
        package require octopus     0.1
        package require octopusRC   0.1
        namespace import ::octopus::* ; # if you would like to use the exported procedures without ::octopus:: prefix
        namespace import ::octopusRC::* ; # if you would like to use the exported procedures without ::octopusRC:: prefix

To find out what procedures are exported check the Section [[octopusRC - Under the Hood]].