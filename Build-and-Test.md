MACI codebase consists of 1) [Node.js](https://nodejs.org/) packages written in [Typescript](https://www.typescriptlang.org/), 2) smart contracts written in [Solidity](https://soliditylang.org) and 3) arithmetic circuits written in [Circom](https://iden3.io/circom). 

## Build and Test Flow

![maci-nightly drawio](https://user-images.githubusercontent.com/1610146/182756309-f360a7ea-6a4a-4be3-a5ef-4f1e4fbcd6f4.png)

## Node.js Packages

Followings are sub-packages of MACI:
* [circuit](https://github.com/privacy-scaling-explorations/maci/tree/v1/circuits)
  * Contains arithmetic circuits
* [contracts](https://github.com/privacy-scaling-explorations/maci/tree/v1/contracts)
  * Contains smart contracts
* [core](https://github.com/privacy-scaling-explorations/maci/tree/v1/core)
* [crypto](https://github.com/privacy-scaling-explorations/maci/tree/v1/crypto)
* [domainobjs](https://github.com/privacy-scaling-explorations/maci/tree/v1/domainobjs)
* [cli](https://github.com/privacy-scaling-explorations/maci/tree/v1/cli)

We use [Lerna](https://lerna.js.org) to manage sub-packages's dependencies.


## Package-level test

The following packages will be tested when CI triggered:

* Circuit
* Contracts
* Core
* Crypto
* Domainobjs


## End-to-end test

It's a test from a user's perspective processed on a single machine. Each test will deploy a contract to the private Ethereum network.

1. Compile circuits and generate a `.zkey` files, `ProcessMessages`, `TallyVotes` and `SubsidyPerBatch`, with a testing [parameters](https://github.com/appliedzkp/maci/blob/v1/cli/zkeys.config.yml).
2. Run all the bespoke tests under [cli](https://github.com/appliedzkp/maci/tree/v1/cli/tests) package.
3. Run tests under [integrationTests](https://github.com/appliedzkp/maci/tree/v1/integrationTests) directory.

### Test scenarios

#### Bespoke Tests

* 1 signup, 1 message
* 4 signups, 6 messages
* 5 signups, 1 message
* 8 signups, 10 messages
* 4 signups, 4 messages
* 5 signups, 5 messages
* test if keys are set correctly given a set of files
* test if key change works
* multiple batch: Sign up 6 times, Publish 6 times
* 1 signup and 1 valid message for multiple polls
* 7 signups and 1 message, another polls and 6 messages

TODO: how to add bespoke tests

#### Integration Tests

See: https://github.com/appliedzkp/maci/blob/v1/integrationTests/ts/__tests__/suites.json