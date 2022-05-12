When pull reqeust opened to the `v1` branch or code is pushed to the `v1` branch, it triggers CI server(GitHub Actions) to run tests for package-level and end-to-end.


<img width="664" alt="MACI-CI-flow" src="https://user-images.githubusercontent.com/1610146/163333260-9848437f-fd7b-4191-aaa8-c79bbfbe92f5.png">


## Package-level test

The following packages will be tested when CI triggered:

* Circuit
* Contracts
* Core
* Crypto
* Domainobjs


## End-to-end test

It's a tests from a user's perspective processed on a single machine. Contracts are deployed to Local EVM instance.

1. Generate zkeys(`ProcessMessages`, `TallyVotes`) with default [parameters](https://github.com/appliedzkp/maci/blob/v1/cli/zkeys.config.yml)  using `powersOfTau28_hez_final_20.ptau`.
2. Run all the bespoke tests(`test*.sh`) under [cli](https://github.com/appliedzkp/maci/tree/v1/cli) directory. Except `testKeyChange.sh` which fails at the moment (see https://github.com/appliedzkp/maci/issues/400). 
3. Run tests under [integrationTests](https://github.com/appliedzkp/maci/tree/v1/integrationTests) directory.

### Nightly test

End-to-end test will be performed daily on UTC 0 to uncover any integration issues early.

### Test scenarios

#### Bespoke Tests

* one signup and one valid message
* 4 signups, 6 messages
* 5 signups, 1 message
* 8 signups, 10 messages
* 8 signups, 10 messages
* 8 signups, 10 messages
* test if keys are set correctly given a set of files
* multiple batch: Sign up 6 times, Publish 6 times
* 1 signup and 1 valid message for multiple polls
* 7 signups and 1 message, another polls and 6 messages

#### Integration Tests

See: https://github.com/appliedzkp/maci/blob/v1/integrationTests/ts/__tests__/suites.json