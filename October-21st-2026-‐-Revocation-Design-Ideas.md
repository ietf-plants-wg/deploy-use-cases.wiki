A number of revocation approaches have been discussed

- The OCSP like approach.  That approach is the one currently described in the use-cases document.  
   - The underlying Merkle Tree structure could be a ladder
   - Some more information here:  https://github.com/johngray-dev/draft-gray-plants-mtlrevocation   
   - This likely would need to change working groups as an MTL based approached likely isn't in the plants charter
   - This approach does not use Transparency (and may be more applicable for private, non-MTC, non-browser based PKIs).
- The CRL like approach within an MTC 
   - Major idea from Rich Salz was appending a classic CRL to the right-most leaf node of the Merkle Tree.   That could be used for revocation transparency.
   - Specification of how to lookup the tree would be required.
- The hash chain idea from Rob Stradling (The core idea is a time-based hash chain created when the certificate is issued):
   1. At issuance, the CA generates a hash chain sized according to the certificate's validity period and the desired disclosure interval.
   2. The final hash in the chain is embedded in a certificate extension.
   3. At predetermined intervals, the CA reveals the preceding hash in the chain.
   4. Servers retrieve the newly disclosed value and use it to replace stale verification data.
   5. Verification therefore requires not just the CA-issued certificate, which retains its normal validity period, but also a sufficiently current hash value.

  An important part of the proposal is that the changing information doesn't necessarily require the CA to issue a new certificate. An MTC proof can contain independently changing fields, including co-signatures, inclusion proofs, and verification information. This allows the client-side certificate blob/proof to be updated while the underlying CA-issued certificate remains unchanged.