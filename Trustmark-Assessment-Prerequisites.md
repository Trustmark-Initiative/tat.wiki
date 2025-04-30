> This page is part of the [TAT User Guide](https://github.com/Trustmark-Initiative/tat/wiki).

***

# Trustmark Assessment Prerequisites

Before you can use a Trustmark Assessment Tool (TAT) instance to perform assessments and issue trustmarks, several prerequisites must be satisfied. These include both legal and technical readiness requirements.

This page explains what must be in place — including required policy artifacts, trustmark metadata, and imported trust policy definitions — before assessment activities can begin.

---

## Required Policy, Agreement, and Cryptographic Artifacts

Before a TAT instance can be used to issue trustmarks, the organization operating the TAT — known as the **trustmark provider** — must develop and upload a basic set of legal and policy documents that govern how its trustmarks are issued and used, as well as create a signing certificate for generating digital signatures on trustmarks. These artifacts define the formal legal framework for trustmarks created by the TAT and ensure that relying parties and recipients understand their respective rights and obligations and can validate the authenticity and integrity of trustmarks issued by this TAT.

These documents are managed *within* the TAT itself. The TAT provides a dedicated user interface for uploading and versioning these artifacts, and for configuring which ones are active and enforceable when generating, signing, and publishing trustmarks.

> ⚠️ **Important**: The TAT does **not** inspect or validate the content of these legal documents. It does not evaluate their meaning, enforce their clauses, or verify that they conform to any external standard. It simply stores them, tracks their versions, and references them in the metadata of each trustmark it publishes.

> 📎 **All uploaded documents must be in PDF format**, and each trustmark issued by the TAT includes embedded references to the specific versions of these documents that govern its use and legal effect.

> 📍 To upload these documents in the TAT, go to the **Manage** menu and select **Documents**. You can add a new document by uploading it in PDF format and categorizing it by type (e.g., trustmark policy, relying party agreement, etc.).

### Trustmark Policy

The **trustmark policy** sets the overarching legal and operational rules that apply to all trustmarks issued by the provider. It describes the intended use and meaning of trustmarks, outlines the conditions for issuance and revocation, and identifies the obligations of both the trustmark provider and the trustmark recipient. The policy may also include — or be accompanied by — a separate certificate policy covering cryptographic key management. As policies evolve, multiple versions may be uploaded and made available in the TAT interface.

📄 [Download trustmark policy template](https://github.com/Trustmark-Initiative/tat/wiki/resources/trustmark-policy-template.docx)  
📄 [Download signing certificate policy template](https://github.com/Trustmark-Initiative/tat/wiki/resources/trustmark-signing-cp-template.docx)

### Trustmark Relying Party Agreement

The **trustmark relying party agreement** defines the terms under which external systems or organizations — known as relying parties — may depend on a trustmark. This document typically disclaims liability, limits how trustmarks may be interpreted, and defines the obligations of the relying party. It is often made available online as a click-through agreement and does not require formal signatures.

📄 [Download trustmark relying party agreement template](https://github.com/Trustmark-Initiative/tat/wiki/resources/trustmark-relying-party-agreement-template.docx)

### Trustmark Recipient Agreement

The **trustmark recipient agreement** is a signed legal contract between the trustmark provider and the organization receiving the trustmark. It formalizes the recipient’s consent to be assessed, establishes expectations for ongoing compliance, and documents the legal framework under which the trustmark is issued. This agreement is signed outside the TAT, then uploaded as a PDF and linked to the trustmarks issued under it.

📄 [Download trustmark recipient agreement template](https://github.com/Trustmark-Initiative/tat/wiki/resources/trustmark-recipient-agreement-template.docx)

### Trustmark Signing Certificate

Each trustmark must be digitally signed using a secure cryptographic key pair, and the **trustmark signing certificate** contains the public portion of that key pair. This certificate allows relying parties to verify the authenticity of each issued trustmark. It must be uploaded to the TAT in a supported format, and a corresponding certificate policy can be used to describe how the key is protected and governed. The TAT supports multiple certificates and allows administrators to configure which certificate is currently in use.

---

## Trustmark Metadata Configuration

Before issuing any trustmarks, a TAT operator must configure the metadata that will be embedded in each trustmark generated by the system. This metadata ensures that trustmarks are traceable, verifiable, and legally attributable to the trustmark provider.

All trustmark metadata is configured through the **Trustmark Metadata Configuration** page, available under the **Manage** menu in the TAT UI. These settings apply globally to the TAT instance and affect all trustmarks issued from it.

- **Issuer Name**: This is the full legal name of the organization operating the TAT and acting as the trustmark provider. It appears in the `Issuer` field of each trustmark.
- **Issuer Public URL**: This is the base URL of the deployed TAT instance. It must be publicly accessible and is used in trustmark references, including embedded links to trust policy and supporting documents.
- **Issuer Contact Email**: This is a monitored email address – e.g., compliance@yourorg.org – that recipients and relying parties can use for questions or issues related to trustmarks.
- **Signing Certificate Selection**: Each trustmark is digitally signed using a private key associated with a public X.509 certificate. You must select one of the uploaded signing certificates to serve as the active signing credential. The selected certificate is embedded in every trustmark and is used for signature verification.
- **Associated Policy Documents**: You must select the specific versions of the following uploaded documents that are in force for newly issued trustmarks: the trustmark policy, the trustmark relying party agreement, the trustmark recipient agreement, and (if applicable) the trustmark signing certificate policy. Each selected document will be referenced by URL in the trustmark metadata.

> 💡 The TAT allows multiple versions of each document or certificate to coexist, and you can configure which versions are currently active for trustmark issuance. This enables smooth policy evolution over time without invalidating previously issued trustmarks.

---

## Required Trust Policy Artifacts

Before a TAT instance can perform assessments or issue trustmarks, it must be pre-loaded with the trust policy artifacts — specifically, one or more **trustmark definitions (TDs)** and **trust interoperability profiles (TIPs)** — that define what is being assessed and how trustmarks are interpreted.

These artifacts are published by communities of interest using the [Trust Policy Authoring Tool (TPAT)](https://github.com/Trustmark-Initiative/tpat), and are imported into the TAT via its user interface.

### Importing TDs and TIPs from a TPAT

The preferred method for loading trust policy artifacts into a TAT instance is to import them from a TPAT that publishes official community policy content. The TAT can support multiple sources, enabling an assessor to operate across several policy domains if needed.

To import trustmark definitions or TIPs:

1. From the **Manage** menu in the TAT UI, navigate to either **Trustmark Definitions** or **Trust Interoperability Profiles**.
2. Click **Import From TPAT**.
3. Enter the public URL of the TPAT from which you wish to import artifacts.
4. Select the specific TDs or TIPs to import.
5. Complete the import process to register those artifacts in your TAT instance.

Each TD or TIP is stored with its version number and associated metadata. The same UI allows you to re-import newer versions of the same artifacts later, making it easy to stay current with community updates.

> 💡 If a TPAT publishes multiple versions of a trustmark definition or profile, you may choose to retain all versions or remove obsolete ones as needed. The TAT treats each version as a distinct artifact.

---

## Role of Community Governance

The TAT is a technical tool. It does not determine who is authorized to issue trustmarks or which trustmarks are valid within a specific digital community or ecosystem. These determinations are made through **community governance** — the policies, criteria, and oversight mechanisms established by each community of interest that relies on trustmarks.

In particular:

- **Trustmark providers are not authorized automatically or trusted implicitly within any given community.** Each community decides which organizations may act as assessors and issue trustmarks that will be accepted within that ecosystem.
- **Trustmark binding and acceptance rules are enforced by the community’s [Trustmark Binding Registry (TBR)](https://github.com/Trustmark-Initiative/tbr).** A TBR may accept or reject trustmarks based on their issuer, issuance date, scope, or other metadata.
- **TIPs can express constraints on trustmark acceptance.** For example, a TIP may require that a trustmark be issued by a specific provider or under a specific trustmark definition version.

> 🔐 **These governance decisions are not implemented within the TAT itself.** Instead, they are encoded in the trust policy content (via TIPs) and enforced by a [Trustmark Relying Party Tool (TRPT)](https://github.com/Trustmark-Initiative/trpt), *or* enforced by external systems (e.g., the TBR) at the community level.

This separation of concerns ensures that:

- The TAT can remain a flexible and lightweight issuance engine.
- **Communities and trustmark relying parties retain full control over which trustmark providers are trusted, which trustmarks are accepted for use, and what policies apply.**

***

Previous: [Deploying a TAT](Deploying-a-TAT) | Next: [The Trustmark Assessment and Issuance Process](The-Trustmark-Assessment-and-Issuance-Process)