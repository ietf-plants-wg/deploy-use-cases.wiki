Present:  Rich Salz, Luke T, Jan Klaussner, Tiru Reddy, John Gray, Bob Moskowitz

Decisions at Meeting
- John talked to PLANTS chairs about starting call for adoption, they wanted to know if any other changes were planned before the adoption call.  The group decided to do the call for adoption.

Bob Moskowitz joined the meeting and describes 2 aviation based used cases:
- DRIP messages limited to 250 bytes in Wi-Fi beacon information elements or Bluetooth 5 
- The other scenario has a limitation of 200 bits
- John and Rich suggested bob write up the specific constraints and we could try and run the math to see if a limited Merkle Tree could work, but as Bob said, he is fighting against physics.  On the surface 200 bits looks just too small..  Even a small hash is still 128 bits which would be 1 level of a merkle tree.  At 250 bytes maybe a Merkle tree of 1024 could be used with 16 bytes hashes and 10 levels.  There would still need to be a way to distribute the signed tree heads with a different channel.
- Rich and John agreed that fitting a post-quantum certificate into the approximately 200-bit ADS-B message was not realistic: EdDSA had already been reduced to about 1,200 bits, while a post-quantum certificate or key would be substantially larger. They identified obtaining more message bandwidth through another frequency or radio as the most feasible direction

Next Meeting:  September 30th
Proposed Agenda: 
- EAP-TLS (Tiru)
- Adoption call should be almost complete
- Discussion Draft re-organization, and first spin-off drafts


EAP-TLS Use case discussion
- The group planned to reserve approximately 30 minutes at the next meeting for Tiru to explain the rationale and proposed mechanism in the EAP-TLS use case draft, potentially using slides, followed by a deeper technical discussion
- John recommended changing the constrained-use-case example from ML-DSA-65 to ML-DSA-87 because ML-DSA-87 is CNSA 2.0 compliant and would make the draft's argument about exceeding the available frame size stronger


Landmark Verifier
- The group discussed reusing and unifying the landmark-verifier mechanism from the existing draft rather than defining a separate verifier in the EAP-TLS use-case document. This would allow the use-case draft to focus on its enterprise-network-specific requirements while referring to a common verifier specification

Merkle Tree Revocation Use Case
- John proposed investigating a Merkle-tree-based OCSP-like approach in which a CA batch-signed a large set of certificate statuses. For example, a CA with one million certificates could construct a Merkle tree with approximately 20 levels, and each certificate response could include a Merkle proof of roughly 640 bytes if each hash were 32 bytes, instead of carrying an individual signatures

Merkle Tree Revocation Brainstorm
- John and Rich discussed that a client could request a certificate's Merkle-tree entry and associated proof from the CA, allowing the CA to retrieve the relevant revocation bits. They noted that changing a certificate's status would change the corresponding hash, so the protocol would need to account for revocation updates rather than treating the tree as immutable
-Rich proposed adding a revocation entry type to the main Merkle tree alongside existing entry types such as null and TBS-certificate entries. The revocation entry could contain status information such as whether a certificate was revoked, the revocation reason, and other associated data, although the detailed design and handling of status changes remained unresolved
- John proposed organizing revocation data as a small Merkle subtree associated with each certificate rather than placing unrelated revocation leaves in the main tree. The latest leaf in that subtree would represent the current status, while the subtree's proof path would preserve the main certificate path and add limited overhead for status changes
- The group discussed whether modifying a certificate's revocation subtree would require redistributing higher-level landmarks. Rich noted that only the affected path would change, similar to adding a certificate, while Luke clarified that the design appeared to update the rightmost point rather than rewrite the existing set of certificates
- John raised whether each certificate's revocation history should remain available in its own Merkle subtree rather than being overwritten. Rich had not yet determined whether historical status information was required, and the group left that design question open
- The participants noted that adding a new revocation status changes the affected leaf hash and every hash on its path through the larger Merkle tree. Jan and Rich emphasized that the design should avoid modifying existing trees by appending new information at the rightmost position, but John noted that the resulting structure still needed a way to locate the latest revocation information
- Jan suggested that the revocation structure could be a Merkle tree whose head was represented by the most recent leaf in the main Merkle tree. Rich agreed that the rightmost, latest entry could be treated as the current one and noted that a timestamp could also be included, although the exact structure remained under discussion
- John clarified that certificate hold and hold-release events were actively used and therefore had to be supported. Rich agreed that the current status should be determined from the rightmost revocation-information entry, with the ordering distinguishing the latest state from earlier status changes
- The group discussed a verification flow in which the absence of a revocation entry would establish that a certificate was valid through a non-inclusion proof, while the presence of a revocation entry would establish revocation. Luke proposed retrieving and locally storing an inclusion proof for the revocation set associated with the latest landmark

Actions:  Bob:  Define the bandwidth, certificate-lifetime, and Merkle-Tree constraints for post-quantum certificate retrieval in a moving aviation environment, including how much the data can be reduced (Bob)
Actions:  John: Confirm with chairs start of call for adoption
Actions:  Tiru: Put together summary of EAP-TLS for next meeting







