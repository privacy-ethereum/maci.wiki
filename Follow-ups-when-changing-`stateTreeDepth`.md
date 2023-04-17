In MACI, the [`stateTreeDepth`](https://privacy-scaling-explorations.github.io/maci/circuits.html#message-processing) determines the maximum number of users who can sign up for the service. By default, MACI is set up assuming that the `stateTreeDepth` will be 10, which means that up to 9,765,625 users can sign up. However, if the user decides to configure MACI to limit the upper bound of user sign-ups to a different number, some hard-coded values associated with `stateTreeDepth` must be updated in order for MACI to function properly.

## Modify [maci-contracts](https://github.com/privacy-scaling-explorations/maci/tree/v1/contracts)

### Modify [MACI.sol](https://github.com/privacy-scaling-explorations/maci//blob/v1/contracts/contracts/MACI.sol) file

[`stateTreeDepth`](https://github.com/privacy-scaling-explorations/maci//blob/v1/contracts/contracts/MACI.sol#L25) variable has to be modified from 10 to the new value.

### Modify [genEmptyBallotRootsContract.ts](https://github.com/privacy-scaling-explorations/maci//blob/v1/contracts/ts/genEmptyBallotRootsContract.ts) file

[`stateTreeDepth`](https://github.com/privacy-scaling-explorations/maci//blob/v1/contracts/ts/genEmptyBallotRootsContract.ts#L22) has to be modified from 10 to the new value.


### Generate an artifacts

To reflect the change of `stateTreeDepth`, navigate to the `contracts/` directory and then enter the commands:
```
npm run build
npm run compileSol
```

## Modify [maci-core](https://github.com/privacy-scaling-explorations/maci/tree/v1/core)

### Modify [MaciState.ts](https://github.com/privacy-scaling-explorations/maci//blob/v1/core/ts/MaciState.ts) file

[`STATE_TREE_DEPTH`](https://github.com/privacy-scaling-explorations/maci//blob/v1/core/ts/MaciState.ts#L46) variable has to be modified from 10 to the new value.

### Build

To reflect the change of `stateTreeDepth`, navigate to the `core/` directory and then enter the commands:
```
npm run build
```