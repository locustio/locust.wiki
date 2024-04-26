# 3rd party extensions

## Support for load testing other protocols, reporting etc

* [locust-plugins](https://github.com/SvenskaSpel/locust-plugins/)

  * request logging & graphing
  * new protocols like websockets, selenium/webdriver, http users that load html page resources
  * readers (ways to get test data into your tests)
  * wait time (custom wait time functions)
  * debug (support for running a single user in the debugger)
  * checks (adds command line parameters to set locust exit code based on requests/s, error percentage and average response times)

## Automate distributed runs over SSH

* [locust-swarm](https://github.com/SvenskaSpel/locust-swarm/)

## Automatically translate a browser recording (HAR-file) to a locustfile

* [HAR Transformer](https://transformer.readthedocs.io/en/latest/)

## Workers written in other languages than Python

A Locust master and a Locust worker communicate by exchanging [msgpack](http://msgpack.org/) messages, which is
supported by many languages. So, you can write your User tasks in any languages you like. For convenience, some
libraries do the job as a worker runner. They run your User tasks, and report to master regularly.

* [Boomer](https://github.com/myzhan/boomer/) - Go
* [Locust4j](https://github.com/myzhan/locust4j) - Java

## Configuration Management

* [ansible-role-locust](https://github.com/tinx/ansible-role-locust) - an Ansible role to install, configure and
control Locust as a systemd service, or to build Locust docker images using ansible-container. Also
manages locustfiles and accompanying test data.
* [locust_slave](https://github.com/tinx/locust_slave) - an Ansible role to manage Locust slave instances.

## AWS integration

[AWS/ECR-based Locust runs](https://github.com/lucashfreitas/aws-locust-load-testing)

## HELM

DeliveryHero maintains an extensive list of helm charts, including [one for locust](https://github.com/deliveryhero/helm-charts/tree/master/stable/locust).

## Kubernetes Operator

AbdelrhmanHamouda has written a [Kubernetes Operator](https://github.com/AbdelrhmanHamouda/locust-k8s-operator) for Locust