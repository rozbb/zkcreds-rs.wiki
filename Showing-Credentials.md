# Showing a credential

The final step, and the purpose of the credential scheme is to _show_ the credential, i.e., prove to someone that you possess a credential that is issued and that satisfies some number of predicates.

## Proving

To show a credential, we simply _link_ our tree membership proof, forest membership proof, all the predicate proofs. This proves that all the proofs have been made with respect to the same (hidden) credential:

```rust
// First we collect all the public inputs of all the predicates we used. We use
// predicates called AgeExpiryChecker and MultishowChecker for this example.
// *_vk denotes the Groth16 verifier key for a given predicate.
let mut pred_inputs = PredPublicInputs::default();
pred_inputs.prepare_pred_checker(&ageexpiry_vk, &get_ageexpiry_checker());
pred_inputs.prepare_pred_checker(&multishow_vk, &get_multishow_checker(&personal_info));

// First make the linkage verification key. Despite the name, this is needed by
// the prover as well.
let link_vk = LinkVerifyingKey {
    pred_inputs,
    prepared_roots: roots.prepare(&forest_vk).unwrap(),
    forest_verif_key: forest_vk.clone(),
    tree_verif_key: tree_vk.clone(),
    pred_verif_keys: vec![agechecker_vk, expirychecker_vk],
};
// Now make the linkage proving context
let link_ctx = LinkProofCtx {
    attrs_com: cred,
    merkle_root: auth_path.root(),
    forest_proof: forest_proof.clone(),
    tree_proof: tree_proof.clone(),
    pred_proofs,
    vk: link_vk.clone(),
};

// Form the linkage proof
let link_proof = link_proofs(rng, &link_ctx);
```

`link_proof` is the show proof. This is sent to the verifier.

## Verifying

To verify, the verifier builds `link_vk` in the same way as the prover (using all the publicly known inputs), and simply runs

```rust
verif_link_proof(&link_proof, &link_vk).unwrap();
```
