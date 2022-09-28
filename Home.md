# Overview of anonymous credentials

An anonymous credential scheme defines a way for people to hold authenticated personal information, and prove properties about that information to others without revealing anything else. The canonical example is, rather than showing a bouncer your ID at a bar, you can just _prove_ to them that you have a state-issued ID with a date of birth that's at least 21 years ago. Our system, zk-creds, achieves this using Groth16 zero-knowledge proofs.

**Terminology:** A _user_ is the person whose private information is contained in a credential. The _credential_ is a commitment to that information. The _issuer_ is the party that authorizes the issuance of credentials (i.e., puts credentials on some public list). The _service provider_ is the party that the user authorizes to (in the above example, the bar is the service provider). When a user proves a set of predicates to the service provider, we call this a _show_ operation.

**Code:** The articles in this wiki show representative code for each step in this process. The code comes from the passport-based credential repo [here](https://github.com/rozbb/zkcreds-passport-cli/).

## How to make and use an anonymous credential

Here is the rough lifetime of a credential.

**Defining credentials:** [docs](https://github.com/rozbb/zkcreds-rs/wiki/Defining-Credentials)

* Everyone agrees on the attributes the credential should hold. [docs](
* A user creates a credential.

**Defining predicates:** [docs](https://github.com/rozbb/zkcreds-rs/wiki/Defining-Predicates)

* An issuer defines a birth predicate, which a user must prove in order to have their credential issued.
* A service provider defines any of predicates pertinent to their service.

**Issuing credentials:** [docs](https://github.com/rozbb/zkcreds-rs/wiki/Issuing-Credentials)

* The user then asks an _issuer_ to issue their credential. This may require the user to prove something about their credential first. We call this a _birth proof_. [docs](
* The issuer _issues_ the credential.

**Showing credentials:** [docs](https://github.com/rozbb/zkcreds-rs/wiki/Showing-Credentials)
* Using all their predicate proofs, the user constructs a show proof by linking them all together
