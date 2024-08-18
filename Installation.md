# Installation and Configuration
## Create the project structure

This runbook should be performed by the Developer.

<details><summary>Click here to Create the project structure.</strong></summary>

1. Create a new directory structure for your project with the following subdirectories and files.

```sh
viki/
|- .gitignore
|- README.md
+- app/
   |- .env
   |- viki.py
   |- Makefile
   |- Pipfile
   +- tests/
      |- conftest.py
   +- common/
      |- __init__.py
```

</details>

## Create a `Makefile`

This runbook should be performed by the Developer.

<details><summary>Click here to create a Makefile.</strong></summary>

1. Create a new file `app/Makefile`.

```Makefile
.PHONY: default install_new apply fetch plan shell_clean test test_verbose

default: test

install_new:
	pipenv install paramiko==3.4.0 pyyaml==6.0.1
	pipenv install --dev pytest==8.2.2

apply:
	python viki.py -p $(DIR) apply

fetch:
	python viki.py -p $(DIR) fetch

plan:
	python viki.py -p $(DIR) plan

shell_clean:
	pipenv --rm

test:
	PYTHONPATH=.:../ pytest

test_verbose:
	PYTHONPATH=.:../ pytest -v -s
```

</details>

## Use `check-jsonschema` to validate your configuration files

This runbook should be performed by the DevSecOps.

The `app/schema.json` supports the following schema in a YAML configuration file. (Bold **`key`** means required):
* `viki`: info for `viki` configuration
  * `vars`: info for variables
    * **`hostname`**: IP address of server (`string`)
    * **`username`**: username (`string`)
    * **`password`**: password (`string`)
    * **`sudo_password`**: sudo password (`string`)
    * `<var_name>`: value (one of `<var_type>`: [`number`, `string`, `list`, `map`])

  > Note: `<var_name>` associated with environment variables with prefix `VK_VAR_<var_name>` will use those values.

  * `data`: info for read-only modules.
    * `ls`: list a directory on a server.
      * `<data_name>`: instance name of data module.
        * `<data_param>`: map of instance parameters.
  * `mods`: info for read-write modules.
    * `wget`: download a file with `https`.
      * `<mod_name>`: instance name of module.
        * `<mod_param>`: map of instance parameters.

  > Note: Each `data` and `mods` have parameters that are specific for that module.

<details><summary>Click here to Use check-jsonschema to validate your configuration files.</strong></summary>

1. Create a new file `app/schema.json`.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "additionalProperties": false,
  "properties": {
    "viki": {
      "type": "object"
    }
  }
}
```

2. Create a `config.vk.yaml` file:

```yml
viki:
  vars:
    hostname: "VK_VAR_hostname"
    username: "VK_VAR_username"
    password: "VK_VAR_password"
    sudo_password: "VK_VAR_sudopassword"
  data:
    ls:
      template-iso:
        path: "/var/lib/vz/template/iso"
  mods:
      ubuntu-20.04.6:
        path: "/var/lib/vz/template/iso"
        url: "https://releases.ubuntu.com/20.04.6/ubuntu-20.04.6-live-server-amd64.iso"
        output: "ubuntu-20.04.6-live-server-amd64.iso"
```

3. Open a shell terminal > run the following command to lint your `config.yk.yaml` file.

```sh
check-jsonschema --schemafile schema.json config.yk.yaml
```

4. You can lint all files in a folder as follows:

```sh
check-jsonschema --schemafile schema.json *.yk.yaml
```

5. If there are no validation errors, you should see the following output:

```sh
ok -- validation done
```

</details>
