> This page is part of the [TAT User Guide](https://github.com/Trustmark-Initiative/tat/wiki).

***

# The Trustmark Assessment and Issuance Process

This page explains how to use the [Trustmark Assessment Tool (TAT)](https://github.com/Trustmark-Initiative/tat) to create, conduct, and complete a trustmark assessment, and to issue trustmarks based on the results.

## Table of Contents

- [Creating a New Assessment](#creating-a-new-assessment)
- [Performing the Assessment](#performing-the-assessment)
- [Understanding the TAT's Role in the Assessment Workflow](#understanding-the-tats-role-in-the-assessment-workflow)
- [Issuing and Publishing Trustmarks](#issuing-and-publishing-trustmarks)

---

## Creating a New Assessment

To begin a trustmark assessment, navigate to **Manage → Assessments** and click **New**.

- **Select a TIP (Trust Interoperability Profile)** to define the set of trustmark requirements that will be assessed. You can search for a TIP by typing part of its name, or paste its full URL.

- **Select the Organization to be Assessed**, which is the organization that will receive the resulting trustmarks (i.e., the trustmark recipient). Start typing its name in the autocomplete field and select it from the dropdown list. The form will auto-fill with available details. Before you can perform this step, you must have added the organization to the TAT by visiting **Manage → Organizations** and using the **Add** button.

- **Choose Assessment Type**:
  - *Create Fresh Assessment* – Starts a new evaluation from scratch.
  - *Create Differential Assessment* – Builds upon the results of a previous assessment for the same organization and TIP. This option is useful for ongoing or recurring evaluations, such as for annual or biennial recertifications that require reassessment against the same assessment criteria.

- **Review Trustmark Assessment Strategy**: Once you click Create, you will be taken to the strategy screen. This screen displays all the Trustmark Definitions (TDs) included in the selected TIP. You may remove individual TDs if you wish to narrow the scope of the assessment. In most cases, however, you will leave all TDs in place and click **Done** to proceed.

> ⚠️ **Note**: If your TIP includes many TDs, this process may take several seconds to complete.

---

## Performing the Assessment

Once the assessment is created, click **Perform Assessment** from the assessment’s overview page and work through each assessment step for the assessment.

- **Assign an Assessment Result**: For each step, you must select a result: `Satisfied`, `Not Satisfied`, `Not Applicable`, or leave it as `Unknown` until further evidence is gathered. You can return to any step later to update the result.

- **Add Supporting Artifacts**: Upload files, choose previously uploaded documents, or enter plain text to justify the assessment result. For each artifact, be sure to select the correct artifact definition to align with the TD’s expectations.

- **Supply Parameters (If Required)**: Some assessment steps require parameter values to complete the evaluation logic. These fields will be marked clearly. Parameters must be completed before a step can be finalized.

You do not need to complete steps in order. If returning to an incomplete assessment, you can use **Next Unknown** to navigate quickly between unfinished steps.

When all assessment steps have been reviewed, use the **Assessment Controls** dropdown to assign a status. If the assessment is still in progress, you must provide a short status comment. When all necessary steps are complete and you’re ready to issue trustmarks, mark the status as `Success`.

---

## Understanding the TAT's Role in the Assessment Workflow

The TAT provides the technical infrastructure to support assessment activities, including step sequencing, data collection, results recording, artifact storage, and digital trustmark issuance. However, it is important to recognize that **most of the actual work required to complete an assessment occurs outside the TAT**.

### External Assessment Activities

Each assessment step corresponds to a requirement defined in a TD. To complete a step accurately, an assessor must often:

- Review policies or governance documents to determine compliance with a stated requirement.
- Interview personnel or obtain confirmation from system owners or subject matter experts.
- Inspect system configurations or logs to verify implementation of required technical controls.
- Observe demonstrations or test operational behavior to ensure compliance with expected outcomes.
- Request, review, and interpret supporting documentation such as audit logs, training records, or incident reports.

These activities are **not managed by the TAT**; they must be carried out using the assessor’s preferred processes, methods, and tools. The TAT’s role is to **record the result of each step**, along with any supporting artifacts or notes, once the external work is completed.

> 🔍 **Clarification**: The TAT does not enforce a specific assessment methodology. It provides a standardized workflow for documenting results, but assessors retain full discretion over how each step is evaluated, consistent with the community's governance and trustmark policy framework.

### Multi-User Collaboration and Roles

The TAT supports a multi-user environment and role-based access control. User accounts can be configured with specific permissions through the available roles as follows:

- **Assessors** can conduct and edit assessments.
- **Viewers** can review assessments without modifying content.
- **Administrators** can manage assessments, configure system settings, and oversee user access.

Multiple users can collaborate on the same assessment if assigned appropriate permissions. For example, one assessor might be responsible for policy review, while another reviews technical controls. Each can contribute to the same assessment record within the TAT.

> 🛠️ **Note**: Roles and permissions can be configured through the **Manage → Users** and **Manage → Roles** sections of the TAT administrative interface. Fine-grained control allows communities to delegate assessment responsibilities while maintaining appropriate safeguards.

---

## Issuing and Publishing Trustmarks

Once an assessment has been marked as `Success`, trustmarks can be issued.

- From the assessment overview page, click **Grant Trustmarks** to view a summary report showing which trustmarks are eligible for issuance based on the completed steps.

- Review the summary carefully. It will explain which trustmarks can be granted, which cannot, and why.

- Confirm the **recipient identifier** and **trustmark signing metadata** (default values are often sufficient), and click **Grant** to issue the trustmarks.

The TAT will generate digitally signed trustmarks and publish them using the configured trustmark endpoint. These trustmarks can then be referenced in service registration records, verified by relying parties, or bound to entities in a [Trustmark Binding Registry (TBR)](https://github.com/Trustmark-Initiative/tbr) as appropriate.

---

Previous: [Trustmark Assessment Prerequisites](Trustmark-Assessment-Prerequisites) | Next: [Trustmark Lifecycle Management](Trustmark-Lifecycle-Management)