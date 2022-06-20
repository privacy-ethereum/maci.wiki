MACI has a few hard-coded value associated with [`stateTreeDepth`](https://privacy-scaling-explorations.github.io/maci/circuits.html#message-processing); it assumes 'stateTreeDepth' would be 10. But when it comes to 'stateTreeDepth' is other than 10, its hard-coded value has to be consistent with `stateTreeDepth` respectively.

## Modify Contracts sub-package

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

## Modify Core sub-package

### Modify [MaciState.ts](https://github.com/privacy-scaling-explorations/maci//blob/8776eb74a560753edc31d2d71297088968203bbd/core/ts/MaciState.ts) file

`STATE_TREE_DEPTH` variable has to be modified from 10 to the new value.

