> This page is part of the [TAT User Guide](https://github.com/Trustmark-Initiative/tat/wiki).

***

> **NOTE**: This page is under active development. You probably will not find it very useful yet. 🙂

The [_Trustmark Assessment Tool_ (TAT)](https://github.com/Trustmark-Initiative/tat) is an open source software tool that can be used to perform formal assessments of compliance against information sharing _trust policy_ requirements that have been published using the _trustmark framework_. Based on the results of an assessment, the user of the TAT can issue and publish digitally signed _trustmarks_ that serve as formal statements of compliance with trust policy requirements.

This page provides a high-level overview of the prerequisites that must be in place before you can perform trustmark assessments and issue trustmarks.

## Prerequisite #1: Publish a Trustmark Policy

Start with the [trustmark policy template](https://github.com/Trustmark-Initiative/tat/wiki/resources/trustmark-policy-template.docx), and edit as needed to suit your organization's requirements.

Then start with the [trustmark signing certificate policy template](https://github.com/Trustmark-Initiative/tat/wiki/resources/trustmark-signing-cp-template.docx), and edit as needed to suit your organization's requirements.

When your documents are complete and saved as a PDF file, you will need to ``Add`` the document to your TAT via the ``Documents`` page available on the ``Manage`` menu.

## Prerequisite #2: Publish a Trustmark Relying Party Agreement

Start with the [trustmark relying party agreement template](https://github.com/Trustmark-Initiative/tat/wiki/resources/trustmark-relying-party-agreement-template.docx), and edit as needed to suit your organization's requirements.

When your document is complete and saved as a PDF file, you will need to ``Add`` the document to your TAT via the ``Documents`` page available on the ``Manage`` menu.

## Prerequisite #3: Create a Trustmark Signing Certificate

The tool can automatically create a self-signed certificate for you or you can upload a certificate, if you would like to use a certificate signed by a particular Certificate Authority.  In either case these operations are done within the ``Trustmark Provider`` page available from a link on the ``Manage`` menu.

## Prerequisite #4: Define Trustmark Metadata

Once you have uploaded the documents from the previous steps and created a Trustmark Signing Certificate, you are ready to define the operational metadata for any trustmarks you issue.  To do this you choose ``Trustmark Metadata`` from the ``Manage`` menu.  You may edit existing metadata or create new metadata from this page.  When creating or editing Metadata you must specify five things:

* Signing Certificate
* Policy URL
* Relying Party Agreement URL
* Trustmark Lifetime
* Trustmark Lifetime with exceptions

The first three are populated with data available from within the tool, and the later two are simple the number of months a trustmark is valid.  

> **TIP**: The tool is easiest to use if you only have a single System Default metadata, but if you are intending to issue trustmarks with varying metadata, you can have multiple metadata sets. 

## Prerequisite #5: Execute a Trustmark Recipient Agreement

Start with the [trustmark recipient agreement template](https://github.com/Trustmark-Initiative/tat/wiki/resources/trustmark-recipient-agreement-template.docx), and edit as needed to suit your organization's requirements.

It's not unusual to need to tweak recipient agreements with each recipient to whom you intend to issue Trustmarks.  There is no software requirement to complete this step, but it is advisable that you have some sort of agreement in place with Trustmark Recipients prior to you issuing trustmarks to ensure expectations are managed appropriately. 

***

Previous: [Deploying a TAT](Deploying-a-TAT) | Next: [The Trustmark Assessment and Issuance Process](The-Trustmark-Assessment-and-Issuance-Process)