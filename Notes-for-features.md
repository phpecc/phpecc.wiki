Trying to track what needs to go in over the next while. 

**EcDomain class**

The ECDSA specification actually includes the hash function H(x) as one of the domain parameters. Otherwise someone with the message can't actually verify the signature. 

Hence, I believe there is the need for a EcDomain class in phpecc, encapsulating a Curve, Generator, and Hash function. 

There is an equivalent ASN.1 structure (EcParameters), which openssl can dump and parse in order to verify a signature, etc. 

Adding support for EcDomain, and the ASN.1 structure allows to generate the equivalent to `openssl ecparams`. (EcParameters) This parameters structure optionally can include a hashing algorithm. 

We presently have a CurveOidMapper and a branch of mine has a HashAlgorithmOidMapper. 

I think this leaves us in good shape to continue with adding a sign and verify command to phpecc. 
Ultimately, sign should only work if provided something like "secp256k1+sha512" or the params file specifying the domain to sign over. 

    SpecifiedEcDomainVersion ::= Integer (ECD v1, ECD v2, ECD v3)
    FieldID ::= Sequence
       Field Type   - Object Identifier
       Optional Parameters - in our case, we include: 
       Prime        - Integer

    Curve::= Sequence
      a    FieldElement
      b    FieldElement
      seed BitString (Optional)
    
    EcPoint ::= Octet String
    
    EcDomain ::= OID

    SpecifiedEcDomain ::= Sequence
      Version - SpecifiedEcDomainVersion
      FieldID - FieldID
      curve   - Curve
      Base    - EcPoint (This is the curve generator point)
      Order   - Integer
      Cofactor- Integer
    
    Optional parameters include:
      HashAlgo - Hashing Algorithm OId
    
    https://tools.ietf.org/html/draft-ietf-pkix-ecc-pkalgs-01#page-11 <-- Seems relevant to this


**Couple Signer/HmacDrbg with Curve size**

Also, the EcDomain class should function as a factory to produce a valid Signer instance. In fact, there have been issues in the library before since we did not include this. Technically the library was not compliant with ECDSA for a while since Signer was not truncating/expanding the hashes bits. This was realized trying to get HmacDrbg working (hashes could be much larger than field size, hence truncating is now a requirement). 

HmacDrbg needs to know a hash function. While this doesn't have to be the hash function used to produce signatures, having a method in EcDomain to produce one the consumer is likely to use makes sense..


**EcDH**

I'm not sure encryption functionality should be in the class, as EcDH is a key agreement protocol. 

Furthermore, since I'm reviewing the library to use a specified hash function, it seems the casual use of `$key = hash("sha256", $this->calculateSharedKey(), true)` might frustrate some attempts at using something else. IIRC, a hash function is sometimes advised to avoid a bias in the shared key (the shared point's X coordinate). It may not be essential to DH.


**Signed Message Encoding**

Now that we can share signing parameters, we need to be able to share signatures. 
I have not found an encoding scheme for EC that is relevant yet. I have added a `DerSignatureSerializer` to my branch, which outputs the signature as binary. 

It seems signatures usually have more than this encoded in them, I will update here as I go on. 

It seems likely we will have to add support for more structures. `SenderPublicKey` being one. 
Some sites mention including the message WITH the signature. Not sure if that's always a good idea. 


**Certificates, CSR's**
I'm digging through a lot of RFC's that are equally applicable to RSA as to ECC. A lot are to do with certificates, and CSR's. I figure it might be worth adding them as well. 

Again, when a signature algorithm is specified, it comes in the form of `ecdsa+sha512` and a selected curve. 


**Encryption utility?**
