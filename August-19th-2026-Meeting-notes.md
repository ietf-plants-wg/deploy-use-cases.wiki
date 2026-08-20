Taken By AI, edited by John Gray

# Meeting Notes Summary

## Meeting Administration
- Introductions and welcome to Rich Salz, attending the group for the first time.

## Enterprise PKI Use Cases
- Discussed enterprise deployments of Merkle Tree Certificates (MTCs).
- Initial focus areas include:
  - Employee certificates
  - Server certificates
  - Private PKI deployments
- Pure ML-DSA certificates considered the starting point.

## Certificate Revocation
- Revocation identified as a key enterprise use case.
- Short-lived certificates alone are insufficient for many deployments.
- John revisited the idea of a Merkle Tree Ladder (MTL) revocation draft.
- John, Jan, and Rich may collaborate on further investigation.

## MTC vs. MTL Discussion
- Reviewed differences between:
  - Merkle Tree Certificates (MTC)
  - Merkle Tree Ladders (MTL)
- Discussed challenges of supporting competing certificate systems.
- John will take a stab at adding a comparison section in the draft.

## Draft Development
- Rich recommended requesting working group adoption sooner rather than waiting for a complete specification.
- Adoption should be viewed as a starting point for broader community input.

## Enterprise Requirements
- Tiru emphasized that the document should:
  - Focus on enterprise requirements.
  - Explain how requirements map to features.
  - Avoid detailed deployment mechanics.
- Agreed that the document should:
  - Compare overlapping requirements.
  - Highlight unique requirements.
  - Identify areas requiring working group discussion.

## Document Scope
- John noted that the draft has expanded beyond its original scope.
- Technical and solution-specific details should be moved to separate supporting drafts.
- The use-case document should remain high level.

## Work Prioritization
- John identified a landmark verifier draft as a potential priority work item.
- Potential future applications include firmware-signing use cases.

## Working Group Process
- Open technical issues should be explicitly documented:
  - In the draft.
  - In the adoption request.
- Working group feedback should drive resolution of those issues.

## Document Structure
- Agreed to use existing IETF use-case documents as templates where practical.
- Flexibility should be maintained when enterprise requirements differ.

## Decisions
- Send adoption request email to Plants Chair (Tom Wiggers).
- Keep the use-case document high level.
- Improve formatting and consistency through templates.
- Create a roadmap for future related drafts.
- Seek broader community feedback following adoption.

## Open Questions
- What template structure best fits the enterprise use cases?

## Action Items

### John Gray
- Send PLANTSA chair (Tom Wiggers) a request to initiate a call for adoption.
- Draft a section comparing MTC and MTL.
- Create a consistent template for enterprise use cases.
- Improve document formatting.
- Document the roadmap for future detailed drafts.

### Tiru
- Add the EAP-TLS use case to the draft.

### Rich
- Review the certificate revocation draft in the repository.
- Provide comments and feedback.

## Key Takeaway
- The group agreed to pursue adoption of the enterprise use-case draft while keeping the document focused on requirements and use cases.
- Detailed technical solutions will be developed in separate companion drafts.
- There is a lot of interest in Merkle Tree Revocation.