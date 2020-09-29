> This page is part of the [TAT User Guide](https://github.com/Trustmark-Initiative/tat/wiki).

***

The [_Trustmark Assessment Tool_ (TAT)](https://github.com/Trustmark-Initiative/tat) is an open source software tool that can be used to perform formal assessments of compliance against information sharing _trust policy_ requirements that have been published using the _trustmark framework_. Based on the results of an assessment, the user of the TAT can issue and publish digitally signed _trustmarks_ that serve as formal statements of compliance with trust policy requirements. You can deploy an instance of the TAT at a public-facing location, so that your information sharing partners can view and use the trustmarks that you have issued to your own organization and/or other organizations. You can also deploy a TAT for personal, non-public use on a workstation or laptop.

There are two basic ways to deploy the TAT software.

### Deploying a TAT the Hard Way from Source Code

You can deploy a TAT instance directly from the [TAT source code](https://github.com/Trustmark-Initiative/tat), but this option requires expertise in setting up a Java runtime environment, deploying a web server, and configuring a back-end database. In other words, it can be done, but it is not easy. We do not provide instructions for this option, since there is no "best" way to do it, and we assume that anybody who chooses this option has enough system administration skills to figure out the details and tailor their deployment to their preferences and needs.

### Deploying a TAT the Easy Way Using Docker

A much easier option is to deploy a TAT using the [Trustmark Tools Deployer](https://github.com/Trustmark-Initiative/trustmark-tools-deploy). It enables you to deploy a TAT in just a few steps, using the [Docker](https://www.docker.com/) virtualization platform. We believe this is the best option for most TAT users. This option is suitable for all deployment use cases, from deployment of a public-facing TAT by a system administrator in a data center to setting up a private, one-person TAT on your laptop. Please see the [Trustmark Tools Deployer Tutorial](https://github.com/Trustmark-Initiative/trustmark-tools-deploy/wiki) for more information about this option.

***

Previous: [Trustmark Framework Background and Basic Concepts](Trustmark-Framework-Background-and-Basic-Concepts) | Next: [Trustmark Assessment Prerequisites](Trustmark-Assessment-Prerequisites)