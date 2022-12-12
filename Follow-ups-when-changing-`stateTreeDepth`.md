In MACI, the [`stateTreeDepth`](https://privacy-scaling-explorations.github.io/maci/circuits.html#message-processing) determines the maximum number of users who can sign up for the service. By default, MACI is set up assuming that the `stateTreeDepth` will be 10, which means that up to 9,765,625 users can sign up. However, if the user decides to configure MACI to limit the upper bound of user sign-ups to a different number, some hard-coded values associated with `stateTreeDepth` must be updated in order for MACI to function properly.

## Modify [maci-contracts](https://github.com/privacy-scaling-explorations/maci/tree/v1/contracts)

### Modify [MACI.sol](https://github.com/privacy-scaling-explorations/maci//blob/1ffd42ab6a97172df914c2179bd14ed29bb40019/contracts/contracts/MACI.sol) file

`stateTreeDepth` variable has to be modified from 10 to the new value.

### Modify [genEmptyBallotRootsContract.ts](https://github.com/privacy-scaling-explorations/maci//blob/e80d9657853b026caae91245e17ea5c1e4556bd5/contracts/ts/genEmptyBallotRootsContract.ts) file

Ballot tree depth has to be modified from 10 to the new value. It is first argument of the `IncrementalQuinTree`'s constructor.


### Generate an artifacts

Run following commands under `cli/` path:
```
npm run build
npm run compileSol
```

## Modify [maci-core](https://github.com/privacy-scaling-explorations/maci/tree/v1/core)

### Modify [MaciState.ts](https://github.com/privacy-scaling-explorations/maci//blob/8776eb74a560753edc31d2d71297088968203bbd/core/ts/MaciState.ts) file

`STATE_TREE_DEPTH` variable has to be modified from 10 to the new value.

