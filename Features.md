## General Features
--help and --debug-level standard command line options available for all procedures and scripts.

## octopus.tcl 

The octopus.tcl package contains useful procedures for:

* Easier command line parsing and procedure option passing. Some examples:  
` my_procedure --report-attribute boundary_opto --objects $objects`  
`my_tcl.tcl --help`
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

