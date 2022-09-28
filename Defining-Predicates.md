# Predicates

## Defining predicates

Once our attribute types are all set up, we want to start proving things about them. For that, we need to define a _predicate_, which implements the `PredicateChecker` trait. Here's a predicate that checks the age of the user:

```rust
/// Checks that a date of birth occurred on or before the date encoded by `threshold_dob`
#[derive(Clone, Default)]
struct AgeChecker {
    threshold_dob: Fr,
}

impl PredicateChecker<Fr, PersonalInfo, PersonalInfoVar, PassportComScheme, PassportComSchemeG>
    for AgeChecker
{
    /// Returns whether or not the predicate was satisfied
    fn pred(
        self,
        cs: ConstraintSystemRef<Fr>,
        attrs: &PersonalInfoVar,
    ) -> Result<(), SynthesisError> {
        // Assert that attrs.dob ≤ threshold_dob
        let threshold_dob =
            FpVar::<Fr>::new_input(ns!(cs, "threshold dob"), || Ok(self.threshold_dob))?;
        attrs
            .dob
            .enforce_cmp(&threshold_dob, core::cmp::Ordering::Less, true)
    }

    /// This outputs the field elements corresponding to the public inputs of this predicate.
    /// This DOES NOT include `attrs`.
    fn public_inputs(&self) -> Vec<Fr> {
        vec![self.threshold_dob]
    }
}
```

## Proving predicates

Given a predicate, we can now prove the predicate over our attributes `personal_info`. This proves that the user is at least 21 years old:

```rust
let agefaceexpiry_proof = prove_pred(
    &mut rng,
    &agechecker_pk,
    &AgeChecker::new(TWENTY_ONE_YEARS_AGO),
    &personal_info,
    &auth_path,
);
```

Note that you have to put the `auth_path` in the predicate prover, even though it doesn't directly use the auth path. This is due to how the proof-linking procedure works (we'll get to linking in the final step).
