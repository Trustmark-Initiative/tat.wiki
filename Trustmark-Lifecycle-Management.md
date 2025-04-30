
> This page is part of the [TAT User Guide](https://github.com/Trustmark-Initiative/tat/wiki).

***

# Trustmark Lifecycle Management

This page describes how the [Trustmark Assessment Tool (TAT)](https://github.com/Trustmark-Initiative/tat) manages the lifecycle of trustmarks after they have been issued. Trustmark lifecycle management is a critical part of maintaining a trusted digital ecosystem, ensuring that relying parties can make accurate and up-to-date trust decisions.

A trustmark’s lifecycle typically includes issuance, expiration, and potential revocation. Once issued, trustmarks are public artifacts that are digitally signed and published by a trustmark provider through its TAT instance. They eventually expire, or they may be revoked prior to expiration, depending on circumstances.

## Trustmark Statuses and What They Mean

Every trustmark has a lifecycle status. The following statuses are supported:

- **Issued**: The trustmark is valid and can be relied upon by other parties. It was granted after a successful assessment.
- **Revoked**: The trustmark is no longer valid. It has been explicitly revoked by the trustmark provider.
- **Expired**: The trustmark's expiration date has been reached. The trustmark remains visible in the system but should no longer be used for trust decisions.

> **Note**: A trustmark does not include a formal *Superseded* status. However, a trustmark can be effectively superseded by a newer trustmark issued under the same or updated criteria. This is often reflected in the trustmark's status report, which may include a pointer to a newer trustmark that replaces the current (expired or revoked) one.

> **Important**: A trustmark always includes an expiration date. The expiration date ensures that trustmarks are time-bound and can be evaluated for currency during trust decision processes.

## Viewing Issued Trustmarks

To view issued trustmarks, go to **Manage → Trustmarks** in the main TAT navigation menu.

This screen shows a searchable list of all trustmarks issued by your TAT instance. Each entry includes:

- The organization or system to which the trustmark was issued
- The trustmark definition (TD) under which it was issued
- The issuing date and current status
- A hyperlink to the trustmark’s digitally signed JSON and XML representations
- Metadata such as expiration date and signing certificate

## Revoking Trustmarks

Trustmarks may be revoked by the trustmark provider at any time. Revocation is appropriate when:

- The original assessment is found to be in error
- The trustmark recipient is no longer in compliance
- The certificate used to sign the trustmark is compromised or replaced
- A community governance process mandates revocation (e.g., based on policy changes or reassessment failures)

### Revocation Options

The TAT supports several methods for revoking trustmarks, including individual revocation of a single trustmark as well as bulk revocation. The following bulk revocation options are available.

- **Bulk revocation of all trustmarks associated with a specific assessment**: To do this, navigate to the *assessment overview page*, then click **Revoke Trustmarks**.
  
- **Bulk revocation of all trustmarks issued to a specific organization**: To do this, navigate to the *organization’s profile page*, then click **Revoke Trustmarks**.

- **Bulk revocation of all trustmarks signed by a specific certificate**: To do this, navigate to the *certificate management* section of the UI. When revoking a certificate, the TAT will automatically revoke all trustmarks that were signed with that certificate.

Once revoked, the trustmark’s public record remains available, but the status is clearly marked as **Revoked** on the UI.

## Expiration of Trustmarks

When a trustmark is issued, the TAT requires the issuer to specify an expiration date. Expiration is useful for:

- Trustmarks that are only valid for a defined period (e.g., one-year certifications)
- Use cases where re-assessment is expected or required on a recurring schedule

Expired trustmarks remain available in the TAT, but their metadata clearly indicates that they have passed their expiration date. The **expirationDateTime** field in the trustmark is used by relying systems to determine validity.

> **Note**: An expired trustmark is not automatically revoked. Its digital signature remains valid, but relying parties should no longer treat it as sufficient for satisfying active trust policy requirements.

## Governance and Scope Considerations

Trustmark lifecycle management should be aligned with the governance model of the community in which the trustmarks are used. Communities may define policies that:

- Require reassessment at regular intervals
- Define specific causes for trustmark revocation
- Govern the transition between old and new versions of trustmark definitions
- Limit which trustmark providers are authorized to issue trustmarks for specific trust criteria

These governance decisions are not enforced within the TAT itself. Instead, they are encoded in trust policy artifacts (such as TIPs) or enforced externally by a Trustmark Relying Party Tool (TRPT) or a community-managed Trustmark Binding Registry (TBR). For more on community governance, see the [Trustmark Assessment Prerequisites](Trustmark-Assessment-Prerequisites) page.

## Best Practices for Trustmark Lifecycle Management

The following practices are recommended to ensure a reliable and transparent trustmark lifecycle:

- **Define clear trustmark revocation criteria in the trustmark policy**: The trustmark provider should publish revocation criteria for its trustmarks in the trustmark policy. See the [Trustmark Assessment Prerequisites](Trustmark-Assessment-Prerequisites) page for links to recommended templates.

- **Understand notification responsibilities and workflows for managing trustmark expiration and revocation**: While it may be desirable in principle for a trustmark provider to be required to notify all trustmark relying parties and trustmark recipients about revoked or expired trustmarks, in practice this is not a responsibility of the trustmark provider, and this functionality is not supported within the TAT software. The broader trustmark framework ecosystem (especially the TBR and TRPT) is designed to detect and respond to these changes automatically.  
  - *TBRs* are responsible for periodically updating their records and omitting revoked or expired trustmarks from their registry data.  
  - *TRPTs* can be configured to notify administrators when a previously trusted entity becomes non-compliant due to trustmark revocation or expiration.  
  - Trustmark recipients are expected to monitor their own trustmark statuses and seek reassessment before expiration. Failure to do so can disrupt their eligibility in community trust decisions.
  - Typically, the onus is on the trustmark recipient to detect and report noncompliance with trustmark requirements after a trustmark is issued. In other words, if for any reason, the trustmark recipient no longer satisfies the requirements for a trustmark, then that entity must notify the trustmark provider immediately. A trustmark policy typically includes language to this effect.

- **Track trustmark lifecycle history**: The TAT maintains detailed audit logs for each trustmark, including issuance, revocation, and metadata changes. These records support transparency and accountability and should be reviewed periodically.

- **Align expiration with reassessment policy**: Trustmark expiration timelines should align with the reassessment or recertification intervals defined by the community in which the trustmark is used. For example, if reassessments are required every 12 months, the trustmarks should expire accordingly to trigger that reassessment cadence.

***

Previous: [Trustmark Assessment and Issuance Process](Trustmark-Assessment-and-Issuance-Process)