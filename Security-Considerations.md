There are a few things you should keep in mind when using Berlyne.

# Docker

The docker provider is supported by default. **Do not use it in production**!

Docker is just supported for developing purposes. It does not offer real isolation!

If you want to risk it, make sure to at least use Vagrant > 1.7.
Version 1.7 introduced support for host_ip parameters on forwarded ports [see changelog](https://github.com/mitchellh/vagrant/blob/fb1a825c0dfe8385161fef7ed33fa2b6992d11f1/CHANGELOG.md). Before that they were just ignored, resulting in SSH being accessible from everywhere.

# Problems
The code of a problem is executed inside the VM. Yet you should always trust a problems origin or check it for yourself.

This is mainly because:

* The **desc** field in the [[config.json|Creating Problems#configjson]] file supports HTML, so be aware of XSS!
* When using docker as provider, a setup script could **break out** of the docker box

Which is why you should use the VirtualBox or DigitalOcean providers if the given task is not made or checked by you.