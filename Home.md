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


