An easy way to create a VM is from a template.

That template must be running the VMWare tools, as we first clone it to a template with a specification, start the machine, and then the communication happens through the agent (through vmware)

* ideally the NICs are unconfigured in the template, which lets vmware do what it needs to. Otherwise you end up with race conditions (see #130)