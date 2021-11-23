# What's Yaani

## Description

Yaani is a dynamic inventory script intended to be used along with Ansible. It is designed to be used in place of a standard static Ansible inventory to allow much more flexibility.
It is basically called this way :
`ansible-playbook -i yaani.py my-playbook.yml`

The script is written in Python and is mostly based on JQ, which you can find more information on here : https://stedolan.github.io/jq/

JQ is very powerful to handle data structures and is essential here to control the logic from the configuration. At least a basic understanding of it is necessary to use yaani. But fear not, it is quite intuitive and much can be done without having to spend days on it.

Yaani's configuration resides in a YAML configuration file which you can as a cooking recipe. You need several recepes, you can write several configuration files.

## Philosophy

The first yaani's reason to be resides in its ability to deliver on-the-fly generated inventories. Ansible works great with a static inventory. But such a data source often has to be built out of scattered data across several tools. It has to be kept up-to-date, avoiding to duplicate to much information, and to be structured in a way most of our playbooks can handle data in reasonably simple way. 
Being able to dynamically generates inventory allows to directly get the information where it is and avoid the pain of maintaining a static file.

The second yaani's mission is the following. Ansible playbooks are great to automate the execution of simple tasks. However, when it comes to more complex decision making processes or data structures to access, the means provided by Ansible for playbooks to handle data are heavy and not very user friendly. Yaani's approach is to remove the complex processing burden from playbooks shoulders so they can stay as simple and direct as possible. Data is processed by yaani to provide simple inventories on a per playbook basics.

What this mean is that if two different playbooks needs very different information to be executed, you can configure Yaani to provide each one exactly what it needs.

Let take a twisted example. Let's say, you have to execute a task on several hosts of your infrastructure. But those hosts as selected on a very specific condition. I don't know, only VendorX hosts with a specific netmask on their management IP. This is quite weird I know, but not everything is always as clean as we would like it to be.
Well, with a static inventory, if you don't already have a group with those hosts, which is most likely to be the case, good luck. You would probably have to insert complex conditions and even tasks to your playbook to filter out undesired hosts. The playbook would be tricky to develop, hard to read, and would be heavily depending on the way your data is organized at the moment you write it.

Using Yaani, you would configure the generated inventory to only include the desired hosts based on a simple condition using JQ. The playbook could then assume that it has to execute on every hosts of the inventory since it is only including the desired hosts. A simple playbook then.
Tomorrow, your data source changes. Well, you update Yaani's configuration, the playbook stays the same.

That's the global philosophy of this tool.

# Installation

In order to install Yaani, you can clone the repository:
```
git clone https://github.com/a-delannoy/yaani.git
```

and install its dependencies:
```
make install
```

In case make is not installed, simply run:
```pip3 install -r requirements.txt```

Please consider that in order to be installed, pyjq has to be built on the machine. Therefore it needs execution rights on the partition it is built on.
Pyjq also has some system packages dependencies :
```
[...]
You will need flex, bison (3.0 or newer), libtool, make, automake and autoconf to build jq. Install them by Homebrew, APT or other way.
[...]
```

# Usage

The script may be used multiple ways:
 - Along with Ansible
 - On a standalone basis
 - By importing it in a custom script

The first scenario is the most likely to occur. Yaani script is passed to Ansible in the cli command and its execution is delegated to Ansible.
The second scenario is a direct call to Yaani in the cli.
The last scenario consists in importing Yaani from another python script.

Those 3 cases are explained in more details in the following sections.

## Specifying configuration file path

In the following sections, the methods for specifying the configuration file path are the same. You can either :
 - Set the YAANI_CONFIG_FILE environment variable to point to your configuration file if it is not named netbox.yml and placed in the current directory.
 - Specify the `-c` CLI option if you're using it on standalone.

You'll have to make sure Yaani has execution rights if you're not importing it in a custom script.


## Using Yaani along with Ansible

At the time you run your playbook, use the -i option to pass yaani.py to Ansible.
```
ansible[-playbook] -i yaani.py ...
```

In this case, the inventory script execution is handled by Ansible.

## Using Yaani on a standalone basis

When using Yaani on a standalone basis, just execute it as you would execute any python script.
It is required that you don't forget to use the --list option to triggers inventory generation. Yaani returns an empty inventory otherwise.
If your configuration file is not netbox.yml in the current directory, you may use the YAANI_CONFIG_FILE environment variable or the -c (--config-file) option to specify its location.

This is the standard command:
```
./yaani.py --list -c config.yml
```

The resulting inventory is directly dumped in JSON on the standard output. If you need to filter data from it, it is a good idea to use it along with JQ.

```
./yaani.py --list -c config.yml | jq 'whatever filter you want'
```

Please note that the --host option does nothing. As a '\_meta' key is always returned by the script in the inventory, Ansible does not need to call Yaani with the --host option to discover host variables.

```
usage: yaani.py [-h] [-c CONFIG_FILE] [--list] [--host HOST]

optional arguments:
  -h, --help            show this help message and exit
  -c CONFIG_FILE, --config-file CONFIG_FILE
                        Path for script's configuration file. If None is
                        specified, default value is YAANI_CONFIG_FILE
                        environment variable or netbox.yml in the current dir.
  --list                Print the entire inventory with hostvars respecting
                        the Ansible dynamic inventory syntax.
  --host HOST           Return an empty inventory.

```

## Importing Yaani in a script

It is possible to import Yaani's entry point and to call it from a custom script. For example, take a look at this script.

```python
from yaani import cli
import sys

cli(sys.argv)
```

Considering that yaani.py is placed in the same folder as this script, you can import the 'cli' method with the import statement above. The 'cli' method is the main entry point of Yaani, no other method should be used.

Pass on the arguments you want in the same format sys.argv does. For example: 

```python
from yaani import cli
import sys

cli(["yaani.py", "--list", "-c", "netbox.yml"])
```
*__N. B.__: Please note that the first element will be stripped off the list.*

# Output structure

The output generated by Yaani is designed to feed Ansible. However, as it can be used without Ansible, it is useful to know the structure of the output.

The output has the following structure:
```json
{
  "_meta": {
    "hostvars": {
      "<host name 1>": {
        /// host vars for host 1
      },
      /// ...
    }
  },
  "<group X>": {
    "hosts": [
      "<host name 1>",
      "<host name 2>",
      "<host name 3>",
    ],
    "vars": {
      /// Ansible group vars
    },
    "children": [
      "<group name 1>",
      "<group name 2>",
    ]
  }
}
```

The output is a dictionary with two types of key:
	- '\_meta': holds hostvars for every hosts in the nested key "hostvars". This key is always returned.
	- group keys: all other keys represent a group. A group may contain the following keys:
		- 'hosts': Mandatory. It a list of host names that belong to the group.
		- 'vars': Optional. It is the group vars loaded for this group.
		- 'children': Optional. It is the list of group whose parent is this group.

The whole output is JSON formated.

*__N. B.__: As the '\_meta' key is always returned, Ansible does not try to use the option '--host' on the script.*

If the '--list' option is not activated when using Yaani, an empty dict is returned:
```json
{
  "_meta": {
    "hostvars": {}
  }
}
```

For more information, please visit https://docs.ansible.com/ansible/latest/dev_guide/developing_inventory.html#developing-inventory-scripts.

## Environment variables

Yaani uses 2 environment variables:
 - YAANI_CONFIG_FILE: This variable is used to indicate to Yaani where is the configuration file you want to use. If not set, the default behaviour is to try to open netbox.yml in the current folder.
 - YAANI_MODULES_PATH: This variable indicates Yaani the base folder of your custom modules when using the transform feature. The default value for this path is the folder 'modules' in the current directory.

