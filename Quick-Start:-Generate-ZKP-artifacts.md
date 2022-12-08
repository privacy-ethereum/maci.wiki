Goal: generate artifacts of MACI v1.1.1

## Pre-requisite

Assuming we will clone maci repository under `$HOME/` directory.

### Download circom

```
mkdir -p $HOME/.local/bin
wget -qO $HOME/.local/bin/circom https://github.com/iden3/circom/releases/download/v2.0.8/circom-linux-amd64
chmod +x $HOME/.local/bin/circom
```

## Generate artifacts

```
git clone https://github.com/privacy-scaling-explorations/maci/

cd maci
git checkout v1.1.1

npm run install
npm run bootstrap
npm run build

cd cli

mkdir -p zkeys
wget zkeys/powersOfTau28_hez_final_20.ptau https://hermez.s3-eu-west-1.amazonaws.com/powersOfTau28_hez_final_20.ptau

npx zkey-manager compile -c ./zkeys.config.yml
npx zkey-manager genZkeys -c ./zkeys.config.yml
```

## Generated artifacts

### Generated .zkey files 

```
ProcessMessages_10-2-1-2_test.0.zkey
SubsidyPerBatch_10-1-2_test.0.zkey
TallyVotes_10-1-2_test.0.zkey
```

### Compiled circuit

```
ProcessMessages_10-2-1-2_test         SubsidyPerBatch_10-1-2_test.sym
ProcessMessages_10-2-1-2_test.circom  SubsidyPerBatch_10-1-2_test_cpp
ProcessMessages_10-2-1-2_test.dat     SubsidyPerBatch_10-1-2_test_js
ProcessMessages_10-2-1-2_test.r1cs    TallyVotes_10-1-2_test
ProcessMessages_10-2-1-2_test.sym     TallyVotes_10-1-2_test.circom
ProcessMessages_10-2-1-2_test_cpp     TallyVotes_10-1-2_test.dat
ProcessMessages_10-2-1-2_test_js      TallyVotes_10-1-2_test.r1cs
SubsidyPerBatch_10-1-2_test           TallyVotes_10-1-2_test.sym
SubsidyPerBatch_10-1-2_test.circom    TallyVotes_10-1-2_test_cpp
SubsidyPerBatch_10-1-2_test.dat       TallyVotes_10-1-2_test_js
SubsidyPerBatch_10-1-2_test.r1cs
```