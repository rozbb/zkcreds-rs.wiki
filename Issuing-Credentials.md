# Issuing credentials

To have a notion of authenticity, a credential has to be _issued_ by an issuing authority. In zk-creds, we represent an issuing authority's list of issued credentials as a _Merkle forest_, i.e., a set of Merkle trees.

## Issuance request

To have your credential issued, you first have to prove some _birth predicate_ about your credential, that is, prove some property that will convince the issuer to put your credential on the list. If `PassportHashChecker` is a `PredicateChecker`, then an issuance request is formulated as follows:

```rust
// Load the passport and parse it into a `PersonalInfo` struct
let dump = load_dump();
let my_info = PersonalInfo::from_passport(rng, &dump, TODAY, MAX_VALID_YEARS);
let attrs_com = my_info.commit();

// Make a hash checker struct using our private data
let hash_checker =
    PassportHashChecker::from_passport(&dump, ISSUING_STATE, TODAY, MAX_VALID_YEARS);

// Prove the passport hash is correctly computed
let hash_proof = prove_birth(rng, issuance_pk, hash_checker, my_info.clone()).unwrap();

let req = IssuanceReq {
    attrs_com,
    econtent_hash: dump.econtent_hash(),
    sig: dump.sig,
    hash_proof,
};
```

## Issuing

When the issuer receives the issuance request, it verifies it as follows:

```rust
// Check that the hash was computed correctly and the hash's signature is correct
let hash_checker =
    PassportHashChecker::from_issuance_req(req, ISSUING_STATE, TODAY, MAX_VALID_YEARS);
verify_birth(birth_vk, &req.hash_proof, &hash_checker, &req.attrs_com).unwrap();

// Insert
let auth_path = state.com_forest.trees[state.next_free_tree].insert(state.next_free_leaf, &req.attrs_com);
```

The final value `auth_path` is the Merkle authentication path proving membership of the credential in some Merkle tree.

## Proving issuance

To prove a credential is issued, we have to prove that the credential is in a tree, and that tree is in the list of trees:

```rust
let tree_memb_proof = auth_path
    .prove_membership(rng, tree_pk, &*MERKLE_CRH_PARAM, cred)
    .unwrap();
let forest_memb_proof = merkle_roots
    .prove_membership(rng, forest_pk, auth_path.root(), cred)
    .unwrap();
```
