> This page is part of the [TAT User Guide](https://github.com/Trustmark-Initiative/tat/wiki).

***

The [_Georgia Tech Research Institute (GTRI)_](https://gtri.gatech.edu/) began developing the _trustmark framework_ in 2013 under an NSTIC pilot grant from the [National Institute for Standards and Technology (NIST)](https://www.nist.gov/). In the years since then, we have made substantial progress in developing the framework and conducting demonstrations and pilot projects with it. This page describes the basic motivation for the trustmark framework and also introduces its basic concepts.

### Original Motivation for the Trustmark Framework

_Information Sharing & Safeguarding (IS&S)_ is widely recognized as a fundamental need of the public safety (PS) community. The community’s IS&S requirements are substantial and increasing, as the community works to respond effectively to a wide range of challenging, multi-agency events: opioid overdoses, school shooting incidents, large-scale natural disasters, etc. _Federated Identity, Credential, and Access Management (Federated ICAM)_ is widely recognized as a critical capability that can help to enable PS IS&S across agency and jurisdictional boundaries, down to the level of sharing information with individual users in accordance with appropriate access control rules.

Before sensitive information can flow from one PS agency to another, and down to specific users within those agencies, there must exist a sufficient level of _trust_ between the agencies. These _trust relationships_ are usually based on a set of detailed questions that agencies must answer about the information being shared and about each other. For example:

1. What trust and interoperability policies and rules pertain to the type(s) of information being shared, with respect to topics such as security, privacy, identity vetting, authentication, identity attributes, etc.?

1. Does each agency implement these required policies as appropriate?

1. Does each agency implement IT systems that can communicate with partner agencies’ systems in a manner that is secure and interoperable, with respect to the agreed-upon Federated ICAM and information sharing protocol(s)?

Managing these trust relationships rigorously and efficiently is a daunting challenge for PS agencies. The trustmark framework enables agencies to take a structured approach to trust management from a unified perspective across all of their IS&S use cases and all their information sharing partners. In the absence of such a structured framework, agencies would tend to adopt _ad hoc_ trust management strategies, which are inherently tactical (i.e., non-strategic), non-reusable, brittle (i.e., non-agile), and expensive to maintain at scale.

### Broader Applicability in Modern Digital Trust Ecosystems

Although the trustmark framework originated as a response to trust and interoperability challenges in the public safety sector, it has since evolved into a general-purpose framework for managing trust in digital systems. The framework is designed to be domain-agnostic, scalable, and flexible — making it suitable for a wide range of use cases that extend far beyond its initial roots.

In today’s interconnected landscape, many digital ecosystems rely on the ability to establish, validate, and maintain trust relationships between independent organizations. These ecosystems often involve distributed services, federated identity providers, data-sharing agreements, cloud environments, and a wide array of policies governing cybersecurity, privacy, and operational behavior. The trustmark framework provides a structured approach for expressing these trust and interoperability requirements, asserting conformance, and verifying compliance in a consistent and machine-readable format.

The framework is particularly well suited for environments that require:

- **Federated identity and attribute assurance**, where multiple identity providers must coordinate policy enforcement and assurance level validation;
- **Cross-organizational access control**, in which policy decisions depend on externally issued assertions about entities or systems;
- **Cloud security and governance**, where cloud providers or consumers need to publish or verify compliance with community-defined standards;
- **Supply chain assurance**, where verifiable trust artifacts must travel with components or vendors;
- **Interoperability across sectors**, allowing systems governed by different standards and different communities to identify and satisfy each other's policy requirements.

Because the trustmark framework supports modular policy components, standardized formats, and decentralized governance, it offers a path toward **interoperability at the policy level** — not just the technical level. Communities and organizations can reuse trustmark definitions, adopt published trust interoperability profiles, and develop ecosystem-specific governance rules without needing to rebuild foundational trust infrastructure.

In short, any digital ecosystem that relies on formal, repeatable, and scalable trust decisions can benefit from adopting the trustmark framework — whether it involves public safety, healthcare, finance, education, critical infrastructure, or emerging sectors.

### Trustmark Framework Basic Concepts

At a high level, the trustmark framework aims to make IS&S and Federated ICAM trust criteria _transparent_ and _explicit_, so that all parties to a trusted information sharing transaction can understand exactly what criteria must be satisfied for trust and interoperability to exist, as well as what assessment steps must be completed — through either a self-assessment process or a more rigorous third-party assessment — to demonstrate satisfaction of those requirements. The framework also embraces and encourages _componentization_ and _modularity_ around trust requirements, to promote _reusability_ of assessment results and therefore reduce costs. Finally, the trustmark framework leverages _machine-readability_ of artifacts to promote automation and scalability.

The trustmark framework includes five key components:

1. _Trustmark Framework Functional Model_ — The figure below depicts the trustmark framework functional model, which defines the types of actors and machine-readable artifacts that comprise the framework. These include trustmarks, trustmark definitions (TDs), trust interoperability profiles (TIPs), trustmark defining organizations (TDOs), trustmark providers (TPs), trustmark recipients (TRs), and trustmark relying parties (TRPs). 

[[/resources/tf-functional-model.png|alt=Trustmark Framework Functional Model|align=center]]

2. [_Trustmark Framework Technical Specification_ (TFTS)](https://trustmarkinitiative.org/specifications/trustmark-framework/) — The TFTS is a normative document that formally defines the trustmark framework, including technical artifact structures and rules for encoding those artifacts. The TFTS provides a foundation for wide-scale implementation of the framework.

3. [_Library of Trustmark Framework Policy Artifacts_](https://artifacts.trustmarkinitiative.org/) — There exists a large and growing library of trustmark framework artifacts that faithfully represent many prominent policies and technical standards with direct applicability to the PS community’s Federated ICAM and IS&S trust management challenges. Prominent PS policies and standards that are already represented as trustmark framework artifacts include [NIST Special Publication 800-53 r4](https://csrc.nist.gov/publications/detail/sp/800-53/rev-4/final), [NIST Special Publication 800-63](https://www.nist.gov/itl/tig/projects/special-publication-800-63), the [FBI Criminal Justice Information Services (CJIS) Security Policy](https://www.fbi.gov/services/cjis/cjis-security-policy-resource-center), and others.

4. _Trustmark Legal Framework_ — The trustmark framework includes a pragmatic legal framework that was modeled after the well-understood and widely adopted public key infrastructure (PKI) legal framework. This enables trustmarks to be issued and relied upon for trusted information sharing transactions by allowing transaction participants to precisely understand the guarantees, liabilities, and risks inherent in their use of trustmarks.

5. _Trustmark Framework Software Tools_ — One of the trustmark framework's core tenets is that standardized, machine-readable artifacts promote automation and scalability of trust management. The trustmark framework therefore depends on a rich suite of software tools to enable automation and scalable use of each major trustmark framework use case. The following software tools are under development:

    1. [_Trust Policy Authoring Tool_ (TPAT)](/Trustmark-Initiative/tpat) — The TPAT can be used to develop and publish trustmark definitions (TDs) and trust interoperability profiles (TIPs) that represent an agency’s trust policies for info sharing with its partners.

    1. [_Trustmark Assessment Tool_ (TAT)](/Trustmark-Initiative/tat) — The TAT can be used to perform assessments and issue and publish trustmarks based on those assessments.

    1. [_Trustmark Binding Registry_ (TBR)](/Trustmark-Initiative/tbr) — The TBR enables published trustmarks to be bound to live systems such as SAML endpoints, so that other systems can perform automated lookups and make automated trust decisions.

    1. [_Trustmark Relying Party Tool_ (TRPT)](/Trustmark-Initiative/trpt) — The TRPT is the software that actually does those automated lookups and makes those trust decisions about the agencies and systems that have trustmarks.

***

Previous: [Welcome](Welcome) | Next: [Deploying a TAT](Deploying-a-TAT)