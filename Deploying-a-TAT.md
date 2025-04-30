
> This page is part of the [TAT User Guide](https://github.com/Trustmark-Initiative/tat/wiki).

***

The **Trustmark Assessment Tool (TAT)** is an open source application used to perform formal assessments of conformance to trust policy requirements published using the trustmark framework. Based on assessment results, TAT users can issue and publish digitally signed trustmarks that serve as authoritative statements of compliance. You can deploy a TAT instance at a public-facing location to support trustmark issuance and validation across your ecosystem, or use it privately on a workstation or laptop for...

There are two basic ways to deploy the TAT software.

## Deploying a TAT the Easy Way Using Docker

The preferred and most actively supported method for deploying a TAT instance is to use the [Trustmark Tools Deployer](https://github.com/Trustmark-Initiative/trustmark-tools-deploy). This project provides Docker-based deployment instructions and environment files that make it easy to configure and run the full trustmark tool suite, including the TAT.

To use this option, you must have [Docker](https://www.docker.com/) installed on your system. See the [Docker installation guide](https://docs.docker.com/get-docker/) if needed.

This method supports a range of deployment scenarios, including:
- Local, single-user assessments
- Public-facing assessors issuing trustmarks to relying parties
- Staging/test environments prior to production rollout

Please see the [Trustmark Tools Deployer Tutorial](https://github.com/Trustmark-Initiative/trustmark-tools-deploy/wiki) for step-by-step setup instructions and configuration options.

## Deploying a TAT Manually from Source (Advanced)

You may also choose to deploy the TAT directly from [source code](https://github.com/Trustmark-Initiative/tat), but this requires:
- Installing and managing a [Java runtime environment](https://openjdk.org/) (e.g., [Eclipse Adoptium](https://adoptium.net/))
- Deploying to an application server such as [Apache Tomcat](https://tomcat.apache.org/)
- Configuring a back-end database such as [PostgreSQL](https://www.postgresql.org/)
- Setting up [OpenID Connect (OIDC)](https://openid.net/connect/) authentication and [OAuth 2.0](https://oauth.net/2/) API access control
- Populating application properties for environment-specific settings

This option is not recommended unless you have significant experience in enterprise Java deployments and want full control over the TAT runtime environment. We do not provide comprehensive documentation for manual source-based deployment.

## Verifying a Successful Deployment

Once deployed, you should be able to access the TAT web interface at your configured hostname and port.

Because the TAT requires user authentication, most screens will be inaccessible until you log in. The login process uses OpenID Connect (OIDC), and users must authenticate through a configured identity provider. After successful authentication, you should see navigation options for:
- Creating or importing assessment configurations
- Issuing and viewing trustmarks
- Managing templates or reviewing assessment results

If you encounter issues during initial login or access, double-check your OpenID Connect (OIDC) login configuration and any OAuth-based access control settings, if applicable.

## Next Steps

Once your TAT instance is running, we recommend reviewing the [Trustmark Assessment Prerequisites](Trustmark-Assessment-Prerequisites) and [The Trustmark Assessment and Issuance Process](The-Trustmark-Assessment-and-Issuance-Process) to begin using the tool.

***

Previous: [Trustmark Framework Background and Basic Concepts](Trustmark-Framework-Background-and-Basic-Concepts)  
Next: [Trustmark Assessment Prerequisites](Trustmark-Assessment-Prerequisites)
