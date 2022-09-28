# Defining a new credential

You can think of a credential as a hash (more precisely, the _commitment_) of some number of _attributes_. Here is how you define an attribute struct in zk-creds. The info here is what we use from a US passport. In addition to `PersonalInfo`, we also need to define the "variable" version of `PersonalInfo`, i.e., the in-circuit representation of the struct:

```rust
/// Stores a subset of the info found in data groups 1 and 2 of a passport
#[derive(Clone)]
struct PersonalInfo {
    nonce: ComNonce,
    seed: Fr,
    nationality: [u8; STATE_ID_LEN],
    name: [u8; NAME_LEN],
    dob: u32,
    passport_expiry: u32,
    biometrics: Biometrics,
}

/// The "var" version of `PersonalInfo`. This is what we use in ZK circuits
#[derive(Clone)]
struct PersonalInfoVar {
    nonce: ComNonce,
    seed: FpVar<Fr>,
    nationality: Bytestring<Fr>,
    name: Bytestring<Fr>,
    dob: FpVar<Fr>,
    passport_expiry: FpVar<Fr>,
    biometric_hash: Bytestring<Fr>,
}
```

The `Fr` type is the field over which our zero-knowledge proofs are performed. The `nonce` field is used to blind the commitment, and the `seed` field is an optional field that we use to generate rate-limiting tokens (see paper section 5.3 "Gadgets").

## Credential attributes

To make a struct represent attributes, we need to implement some traits. `Attrs` lets zk-creds know how to serialize and commit to the attributes:

```rust
impl Attrs<Fr, PassportComScheme> for PersonalInfo {
    /// Serializes the attrs into bytes
    fn to_bytes(&self) -> Vec<u8> {
        // DoB bytes need to match the PersonalInfoVar version, which is an FpVar. Convert to Fr
        // before serializing
        let dob = Fr::from(self.dob);
        let passport_expiry = Fr::from(self.passport_expiry);
        let biometric_hash = self.biometrics.hash();
        to_bytes![
            self.seed,
            self.nationality,
            self.name,
            dob,
            passport_expiry,
            biometric_hash
        ]
        .unwrap()
    }

    fn get_com_param(&self) -> &ComParam<PassportComScheme> {
        &*PASSPORT_COM_PARAM
    }

    fn get_com_nonce(&self) -> &ComNonce {
        &self.nonce
    }
}
```

Every `*Var` struct also needs to define how to serialize and commit to itself, and how to witness itself in a circuit:

```rust
impl ToBytesGadget<Fr> for PersonalInfoVar {
    fn to_bytes(&self) -> Result<Vec<UInt8<Fr>>, SynthesisError> {
        Ok([
            self.seed.to_bytes()?,
            self.nationality.0.to_bytes()?,
            self.name.0.to_bytes()?,
            self.dob.to_bytes()?,
            self.passport_expiry.to_bytes()?,
            self.biometric_hash.0.to_bytes()?,
        ]
        .concat())
    }
}

impl AttrsVar<Fr, PersonalInfo, PassportComScheme, PassportComSchemeG> for PersonalInfoVar {
    fn cs(&self) -> ConstraintSystemRef<Fr> {
        self.seed
            .cs()
            .or(self.nationality.cs())
            .or(self.name.cs())
            .or(self.dob.cs())
            .or(self.passport_expiry.cs())
    }

    fn witness_attrs(
        cs: impl Into<Namespace<Fr>>,
        attrs: &PersonalInfo,
    ) -> Result<Self, SynthesisError> {
        let cs = cs.into().cs();
        let nonce = attrs.nonce.clone();

        let biometric_hash = attrs.biometrics.hash().to_vec();

        let seed = FpVar::<Fr>::new_witness(ns!(cs, "seed"), || Ok(attrs.seed))?;
        let nationality =
            Bytestring::new_witness(ns!(cs, "nationality"), || Ok(attrs.nationality.to_vec()))?;
        let name = Bytestring::new_witness(ns!(cs, "name"), || Ok(attrs.name.to_vec()))?;
        let dob = FpVar::<Fr>::new_witness(ns!(cs, "dob"), || Ok(Fr::from(attrs.dob)))?;
        let passport_expiry = FpVar::<Fr>::new_witness(ns!(cs, "passport expiry"), || {
            Ok(Fr::from(attrs.passport_expiry))
        })?;
        let biometric_hash =
            Bytestring::new_witness(ns!(cs, "biometric_hash"), || Ok(biometric_hash))?;

        // Return the witnessed values
        Ok(PersonalInfoVar {
            nonce,
            seed,
            nationality,
            name,
            dob,
            passport_expiry,
            biometric_hash,
        })
    }

    fn get_com_param(
        &self,
    ) -> Result<ComParamVar<PassportComScheme, PassportComSchemeG, Fr>, SynthesisError> {
        let cs = self
            .nationality
            .cs()
            .or(self.name.cs())
            .or(self.dob.cs())
            .or(self.biometric_hash.cs());
        ComParamVar::<_, PassportComSchemeG, _>::new_constant(cs, &*PASSPORT_COM_PARAM)
    }

    fn get_com_nonce(&self) -> &ComNonce {
        &self.nonce
    }
}
```

## Bonus credential attributes

Finally, if we want extra features like rate limiting, we implement the `AccountableAttrs` trait. Implementing this lets you use [predicates](XXX) like `RevealingMultishowChecker`.

```rust
impl AccountableAttrs<Fr, PassportComScheme> for PersonalInfo {
    type Id = Vec<u8>;
    type Seed = Fr;

    /// Returns a unique identifier corresponding to this attribute. Name isn't
    /// actually unique, but we use it as an example.
    fn get_id(&self) -> Vec<u8> {
        self.name.to_vec()
    }

    /// Returns the pseudorandom generator seed used for all randomness
    /// generated by this credential.
    fn get_seed(&self) -> Fr {
        self.seed
    }
}

impl AccountableAttrsVar<Fr, PersonalInfo, PassportComScheme, PassportComSchemeG>
    for PersonalInfoVar
{
    type Id = Bytestring<Fr>;
    type Seed = FpVar<Fr>;

    fn get_id(&self) -> Result<Bytestring<Fr>, SynthesisError> {
        Ok(self.name.clone())
    }

    fn get_seed(&self) -> Result<FpVar<Fr>, SynthesisError> {
        Ok(self.seed.clone())
    }
}
```
