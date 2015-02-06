## General Features
`--help` and `--debug-level` standard command line options available for all procedures and scripts and automatically added to any script or procedure.

## octopus.tcl 

The octopus.tcl package provides:
* Easier **command line parsing** and **procedure options parsing**. Some examples:  
  Call of TCL procedure

        my_procedure \
            --report-attribute boundary_opto \
            --objects $objects

  Script invocation:
        
         my_tcl.tcl --help

* Supports consistent reporting and handling through the scripts of
    * `error`
    * `warning`
    * `info`
    * `tip`
    * `fixme`
    * `workaround`
    * `debug` 
* colourful output, which can be disabled.
* summary of generated messages.

## octopusRC.tcl

The octopusRC.tcl package contains useful procedures specific for RTL Compiler:
* recursive grouping omitting specified instances
* generating fan in/out lists with all ports and/or nets from a certain pin
* report several attributes of many different projects
* <extendme>

