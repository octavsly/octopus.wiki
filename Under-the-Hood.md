## octopus

Information for all procedures can be found running the ./info_procedures.tcl script.

To find out what procedures a package provides run:

    joe@moon> ./info_procedures.tcl --package octopus --print help

To find out information about a certain procedure run:

    joe@moon> ./info_procedures.tcl --package octopus --procedure set_octopus_color --print help

As always information about ./info_procedures.tcl just type

    joe@moon> ./info_procedures.tcl --help



### Procedures Explained

* `set_octopus_color [--disable]`  
**Explanation:** Enable/disable  colored outputs, e.g. red for ERROR, yellow for WARNING, green for INFO, etc.  
**Default:** Colours are enabled by default  
**Options:** 
    * `--disable`: Disable colours in the output. Useful for redirection to files.  
**Examples:**  
Disabling the colour output in output files/shells
    * `set_octopus_color --disable`

* `display_message <error|warning|info|tip|fixme|workaround|debug|none> "Message"`  
**Explanation:** A powerful procedure for displaying messages, and keeping track of displayed messages. In case of the debug, additional information can be included in the message such as:  
`display_message debug "<#dl> Message"`  
In this case the message will not be displayed unless the debug level is higher or equal with #dl number.  
Besides the displaying of the message, it keeps track of the displayed messages. All such messages can be displayed with `summary_of_messages`.  
**Options:**  
    * `<error|warning|info|tip|fixme|workaround|debug|none>`: Message type.
    * `"Message"`: The message which will be sent to standard out

* `extract_check_options_data`  
**Explanation:** The main procedure for extracting command line options of other procedures/scripts and setting variables which can be used by the calling procedure/script. This procedure has no options, variables are passed using upvar methodology. It uses an array called var_array which is automatically set by add_option procedure. This array contains all the information required to extract the command line options. This procedure is analysed in the next paragraph.  
**Options:** Not applicable  
**Example:** See next paragraph

* `summary_of_messages <error|warning|info|fixme|tip|debug|workaround>`  
**Explanation:** At the end of any script it might be useful to have a summary of all messages.  
**Options:** <error|warning|info|fixme|tip|debug|workaround>: What type of summary should list  
**Default:**  

* `abort_on`  
**Explanation:** Aborts or suspend the execution of the script if a certain condition is met.  
**Options:**  
    * `<error|warning|info|fixme|tip|workaround|debug>`: On what type of message to abort
    * `--message`: to display also the culprit message(s) when aborting
    * `--help`: to display the help of the aborted procedure  
**Examples:**  
    `abort_on warning --message --help`


* **More procedures**  
`joe@moon ./info_procedures.tcl --package octopus --print help`

### extract_check_options_data

This is a powerful procedure for extracting command line options of other procedures/scripts. Below is an extensive example on how to use it. It is about a script but exactly the same format can be used with a procedure.

    #!/bin/sh
    # the next line restarts using -*-Tcl-*-sh \
    exec stclc -- "$0" ${1+"$@"}

    if { [info exists env(OCTOPUS_INSTALL_PATH) ] } {
            lappend auto_path $env(OCTOPUS_INSTALL_PATH)
    } else {
            puts "ERROR: Please set environmental variable OCTOPUS_INSTALL_PATH to point to the location of octopus.tcl file"
            exit 1
    }

    package require octopus 0.1

    ...

    ################################################################################
    # BEGIN command line options/arguments parsing

    ::octopus::add_option "--type"                                                      --valid-values "diehard utel poptag"
    ::octopus::add_option "--listfile"                
    ::octopus::add_option "--temposync"               --default "false" 
    ::octopus::add_option "--corrupt-files"           --default "false" 
    ::octopus::add_option "--dump-expanded-file-list" --default "false" --type "boolean"
    ::octopus::add_option "--project-dir"             --default "false" 
    ::octopus::add_option "--no-email"                --default "false" --type "boolean"

    ::octopus::extract_check_options_data

    # END command line options/arguments parsing
    ################################################################################

    puts $type
    puts $listfile
    puts $temposync
    puts $corrupt-files
    puts $dump-expanded-file-list
    puts $project-dir
    puts ${no-email}

The code above can be executed as follows:

    joe@moon> ./example.tcl --type diehard --listfile ci_items.txt --project-dir $PROJECT_HOME --temposync "bla bla bla"

In the example above:  
`--type`, `--listfile`, --`project-dir` and `--temposync` are command line options.  
`diehard`, `ci_items.txt`, `$PROJECT_HOME` and `"bla bla bla"` are considered command line argument belonging to the subsequent options.

Now, let's analyse the code:

* The first `exec` ... restarts the script using the TCL interpreter, in this case this is stclc which is available after installing temposync. Very well it can be just tclsh.  
* `OCTOPUS_INSTALL_PATH` environmental variable is required to know the directory location of the octopus.tcl package. In fact it needs the location of the pkgIndex.tcl file.  
* `package require octopus 0.1` is required to have access to all the octopus functions.  
To have the command line parsing the user needs to call at least once the  

        ::octopus::add_option procedure like ::octopus::add_option "--type" --valid-values "diehard utel poptag"
After `::octopus::extract_check_options_data` is executed, `type` variable will be set to diehard. It is just like typing `set type "diehard"` in TCL environment.  
The complete list of options for `::octopus::add_option` procedure are listed below:


**Usage:**  

        ::octopus::add_option  --name <string> [--default <string>] [--type number|string|boolean] [--min <#>] [--max <string>] [--valid-values <string>...<string>] [--help-text <string>] [--no-colour] [--debug-level <#>] [--help]

**Options:**  

        --name  <string>                    : The name of the option. It should start with -- or - , otherwise an error will be generated.
        --default  <string>                 : The default value of the option. If no default value is supplied, this option is mandatory when calling the procedure. Default value is <no default>.
        --type  number|string|boolean       : What types of arguments we expect for the command line option. Default value is string.
        --min  <#>                          : The minimum number of arguments. This number should be >= 0. Default value is 1.
        --max  <string>                     : The maximum number of arguments. Besides numbers, the keyword infinity can be specified. Default value is 1.
        --valid-values  <string>...<string> : Allowed values for option.
        --help-text  <string>               : The help message explaining the option. Default value is 'No help available. Urge the developer to provide useful information.'

**General Options:**  

        --no-colour                         : Turns off colourful output (not recommended). Default value is false.
        --debug-level  <#>                  : Displays more debug information during the run. Default value is the calling debug level. Default value is 0.
        --help                              : This help message. Default value is false.

The example can also be executed with shortened options, although it is not recommended:

    joe@moon> ./example.tcl --ty diehard --l ci_items.txt --p $PROJECT_HOME --te "bla bla bla"

## octopusRC

Currently the octopusRC package exports the following procedures:

**Documentation might not be in sync with the development. All the options presented below are informative. The development version might have some options added or even removed.**

* `advanced_recursive_grouping --group_children_of_instances <list of instance> --exclude_parents_of_instances <list of instance>`   
**Explanation:**  	
This procedure parse recursively the specified --group_children_of_instances and groups all instances at each level that does not match the parent of the instances specified with --exclude_parents_of_instances.
**Options:**  
    * `--group_children_of_instances <list of instance>`: Specify the list instances to group under
    * `--exclude_parents_of_instances <list of instance>`: What instances, and parents of them to be excluded from grouping  
**Examples:**  to be added

* `fan_hierarchical [--max_depth <nr> --pin <objects> --fan in|out [--vname] --include_nets`  
**Explanation:**  
Returns a list with all pins at all hierarchical levels from the specified port(s) tracing fanin/fanout.   **Options:**   
    * `--max_depth <nr>`: Same as -max_depth in cadence RC fanin/fanout options. <nr> should be 1, since no bigger numbers are implemented
    * `--pin <objects>`: From which port the trace should start
    * `--fan in|out`: What type of fan. Allowed values in or out
    * `--vname`: returns a list in vname format
    * `--include_nets`: Include the nets in the returned list

* `report_attributes --objects <list of objects> --attributes <list of attributes> [> out_file]`  
**Explanation:**  
Can report attributes of any valid RC objects in a column like fashion.  
**Options:**  
    * `--objects <list of objects>`: List of objects for which the attributes will be reported
    * `--attributes <list of attributes>`: List of attributes. If attributes are not valid an empty string will be return
    * `>`: Redirection to a file

* `define_dft_test_clocks --timing-modes <timing modes> --add-clocks <add clocks> --skip-clocks <skip clocks>`   
**Explanation:** Defines DfT clocks based on the constraints from a timing mode (like scan capture mode).   **Options:**  
    * `--timing-modes <timing modes>`: The timing mode(s) the clocks will be extracted from
    * `--add-clocks <add clocks>`: Add more clocks then the one specified in the constraint
    * `--skip-clocks <skip clocks>`: Skip the clocks specified in the constraints

* `set_attribute_recursive --attribute attribute true|false --objects <list of objects>`  
**Explanation:**  	
This procedure applies recursively the specified attribute to the instances below or above the specified object.   
**Options:**   
    * `--attribute attribute true|false`: Attribute name to be applied
    * `--objects <list of objects>`: List of objects to apply the attribute to. Can be instances/modules/pins/etc. Not all are implemented.
    * `--direction up|down|both`: Recursion should be done higher/lower/both direction   
**Note:**  
Not all options are fully implemented

read_dft_abstract_model
	

Reads CTL files and applies then to the module specified in the Environment keyword in CTL
Options:
--ctl <ctl file(s)>: Specify the CTL file(s) to be read in. If --module option is used then only one file can be read in
--assume-connected-shift-enable: Specify this option if the shift enable is already connected for all CTL files read in.
--module <module>: Specify the module/library cell associated with the ctl file. If missing 'Environment' CTL keyword will be used instead.
--boundary-opto: By default, boundary optimization is switched off for modules with CTL associated. By specifying this option you switch boundary optimization on
View subsection
6.2.1. advanced_recursive_grouping

This procedure is able to group all instances under a certain instance (--group_children_of_instances), having the possibility to exclude hand picked instances and their parents (--exclude_parents_of_instances)

A flow chart of the procedure is shown in Figure #Recursive Grouping Flow Chart. The example is for grouping SW domains around a deep AO domain.
Recursive Grouping Flow Chart

A grouping example is shown in #Recursive Grouping Example. The light green border represents the new created instance called new_Inst_group_sw_domain_i
Recursive Grouping Example

View subsection
Unable to render {include} The included page could not be found.
View subsection
Unable to render {include} The included page could not be found.
View subsection
Unable to render {include} The included page could not be found.
View subsection
6.2.2. read_dft_abstract_model

This procedure defines dft abstract models in the design. The only advantages of using this procedure instead of the native RC read_dft_abstract_model are:

    It works on modules instead of instances. It finds all instances of a module and defines an DfT abstract on all instances. If you have a special case where a DfT abstract must not be applied to all instances of a module, then this procedure is not for you
    It's able to read in several CTL files at once. The module associated with each CTL file is extracted from the CTL file itself.
    It switches off boundary optimization for all instances. can be overwritten by specifying the --boundary-opto option.
    A --module module option can also be specified, which will be used instead of the one extracted from CTL file. If --module option is specified, a single CTL file can be specified, containing a single chain.

View subsection
6.2.3. define_dft_test_clocks

This procedure is useful for automatically applying the SDC clock constraints, ideally in scan-shift mode, as test clock constraints. It also supports removal of addition of certain clocks.
See all available options at octopusRC - Under the Hood.
See the code at octopusRC.tcl@octopus repository