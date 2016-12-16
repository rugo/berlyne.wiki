There are a few things you should keep in mind when using Berlyne.

# Docker

The docker provider is supported by default. **Do not use it in production**!

Docker is just supported for developing purposes. It does not offer real isolation!

# Problems
The code of a problem is executed inside the VM. Yet you should always trust a problems origin or check it for yourself.

This is mainly because:

* The **desc** field in the [[config.json|Creating Problems#configjson]] file supports HTML, so be aware of XSS!
* When using docker as provider, a setup script could **break out** of the docker box

Which is why you should use the VirtualBox or DigitalOcean providers if the given task is not made or checked by you.