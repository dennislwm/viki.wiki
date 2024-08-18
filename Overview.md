# Workflow

This project uses several methods and products to optimize your workflow.

* Use a version control system (**GitHub**) to track your changes and collaborate with others.
* Use a diagram as code tool (**Mermaid**) to draw any system design or diagram.
* Use a build tool (**Makefile**) to automate your build tasks.
* Use a package manager (**pipenv**) to manage your dependencies.
* Use a testing framework (**pytest**) to automate your testing.
* Use a linter (**check-jsonschema**) to lint the rules YAML file.
* Use a containerization platform (**Docker**) to run your application in any environment.

# Security

This project has the following security.

* The `viki` CLI application allows sensitive values to be stored as environment variables with prefix `VK_VAR_`.
  * A `<var_name>` associated with an environment variable `VK_VAR_<var_name>` will use that value.


# `viki` CLI Application

The `viki` CLI application has several commands:
  * A `fetch` command retrieves the outputs of data modules from a server and updates the JSON state file.
  * A `plan` command compares the configuration to the current state and outputs any changes that are required.
  * An `apply` command applies the changes from a `plan` stage to a server and updates the JSON state file.
  * A `list` command shows all managed resources in a state file.
    * `viki.vars.<var_name>`
    * `viki.mods.<mod_name>.<instance_name>`
    * `viki.data.<mod_name>.<instance_name>`
  * A `show <fully_qualified_instance_name>` command shows a managed instance in a state file.

```mermaid
%%{ init: { 'theme': 'dark' } }%%
gantt
    title Run viki CLI Application commands
    dateFormat x
    axisFormat %L

    section viki.py
    CliRequest                          : crit, 0, 360ms
    __init__                            : code1, 0, 55ms
    load_state                          : code2, 0, 15ms
    load_config                         : code3, after code2, 20ms
    check_schema                        : code4, after code3, 20ms
    VkVariable.load_os                  : code5, after code1, 30ms

    section apply
    CliApply                            : crit, apply1, after data1, 205ms
    CliFetch.__init__                   : apply2, after plan5, 20ms
    approval                            : apply3, after apply2, 15ms
    apply_insert                        : apply4, after apply3, 20ms
    apply_remove                        : apply5, after apply4, 20ms
    CliRequest.write_state              : apply6, after apply5, 40ms

    section plan
    CliPlan                             : crit, plan1, after data1, 85ms
    check_which                         : plan2, after data1, 20ms
    __delta_insert                      : plan3, after plan2, 25ms
    __delta_remove                      : plan4, after plan3, 25ms
    __delta_count                       : plan5, after plan4, 20ms

    section fetch
    CliFetch                            : crit, data1, after code5, 70ms
    check_which                         : data2, after code5, 20ms
    fetch                               : data3, after data2, 10ms
    CliRequest.write_state              : data4, after data3, 40ms
```
