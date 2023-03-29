> This page is part of the [TAT User Guide](https://github.com/Trustmark-Initiative/tat/wiki).

***

> **NOTE**: This page is under active development. You probably will not find it very useful yet. 🙂

This page provides a high-level overview of the process by which you can use a [Trustmark Assessment Tool](https://github.com/Trustmark-Initiative/tat) to perform a trustmark assessment and issue trustmarks based on the assessment results.

## How to Create a Trustmark Assessment

* Open ``Assessments`` from the ``Manage`` menu.
* Click ``New``
* Fill out the form:
  * Click ``Add Trust Interoperability Profile`` - Do to the large number of TIPs, when you click this you then need to type some of the name of the TIP and it will search for the TIP by name.  If you have trouble finding it this way, you can also paste the TIPs URL here.
  * Start to type the name of the organization being assessed into the ``Name`` or ``URI`` field, and then select the organization from the pop-up list.  This will auto-populate the rest of the form.
  * Choose ``Create Fresh Assessment`` or ``Create Differential Assessment``.  In most cases both buttons will yield the same result, but if you are doing many assessments for the same organization, it makes sense to perform Differential Assessments to hopefully reduce the total number of assessments required.
* The next page is the ``Trustmark Assessment Strategy`` page.  If you want to tweak your tailor what is in your assessment, you can remote specific TDs from the assessment here.  Most of the time, you will just immediately scroll down and click ``Done`` and keep all TDs in the assessment.

> **TIP**: If the assessment is large (100+ TDs), it can take awhile for each of the last two steps above to execute.

## How to Perform a Trustmark Assessment

* Click Perform Assessment
* For each step you typically go through this process:
  * Choose ``Satisfied``, ``Not Satisfied``, ``Not Applicable``, or leave as ``Unknown``
  * Add Artifacts - either upload files, choose an existing upload, or if it's just text that is needed you can choose no file.
  * Some steps requires parameters, and if it does, it's important to enter them, as they are usually required.  

> **TIP**: If your assessment step requires multiple artifacts, it's important to choose the correct Artifact Definition on the upload page. 

* Repeat this basic process for each assessment step.  It does not need to be completed in order, and if you are returning to an incomplete assessment, you can use the ``Next Unknown`` buttons to more quickly navigate between steps that haven't been assigned a result yet.
* When done you click the dropdown below ``Assessment Controls`` and choose a status for the assessment.  If it is still a work in progress, you need to type a short status summary before setting the status.  If it is completely done and ``Success`` no status comment is needed. 

## How to Issue and Publish Trustmarks

Once you have an assessment marked as ``Success`` you are able to issue trustmarks for the assessment.  You will only be able to issue trustmarks for the completed assessment steps.  
> **TIP**: You do not need to complete every single assessment step to mark an assessment as ``Success``.  ``Success`` in this context means that the assessment is done and you are ready to issue trustmarks based on what was completed.

From the assessment overview page click ``Grant Trustmarks`` and you get a summary report for all trustmarks that can be issued for this assessment. The summary tells you which trustmarks can be granted and which cannot as well as the reasons why.  If you are ready to finalize the creation of the trustmarks you choose the recipient identifier and trustmark signing metadata (frequently the default values are already correct) and click ``Grant``.

***

Previous: [Trustmark Assessment Prerequisites](Trustmark-Assessment-Prerequisites) | Next: [Trustmark Lifecycle Management](Trustmark-Lifecycle-Management)