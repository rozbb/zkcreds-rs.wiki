# Overview of anonymous credentials

An anonymous credential scheme defines a way for people to hold authenticated personal information, and prove properties about that information to others without revealing anything else. The canonical example is, rather than showing a bouncer your ID at a bar, you can just _prove_ to them that you have a state-issued ID with a date of birth that's at least 21 years ago. Our system, zk-creds, achieves this using Groth16 zero-knowledge proofs.

## Overview

Here is the rough lifetime of a credential

* Everyone agrees on the attributes the credential should hold
* A user creates a credential
* The user then asks an _issuer_ to issue their credential. This may require the user to prove something about their credential first. We call this a _birth proof_
* The issuer _issues_ the credential.
* The user then _shows_ their credential to another party, using any set of predicates they want.

The articles in this wiki show representative code for each step in this process.
