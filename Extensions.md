## Support for load testing other protocols, reporting etc

[locust-plugins](https://github.com/SvenskaSpel/locust-plugins/)

## Automate distributed runs with no manual steps

[locust-swarm](https://github.com/SvenskaSpel/locust-swarm/)

## Using other languages

A Locust master and a Locust worker communicate by exchanging `msgpack <http://msgpack.org/>`_ messages, which is
supported by many languages. So, you can write your User tasks in any languages you like. For convenience, some
libraries do the job as a worker runner. They run your User tasks, and report to master regularly.

[Boomer](https://github.com/myzhan/boomer/) - Go

[Locust4j](https://github.com/myzhan/locust4j) - Java

[Swarm](https://github.com/anhldbk/swarm>) - Java


## Configuration Management

[tinx.locust](https://github.com/tinx/ansible-role-locust) - an Ansible role to install, configure and
control Locust as a systemd service, or to build Locust docker images using ansible-container. Also
manages locustfiles and accompanying test data.