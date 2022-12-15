

Following size of compiled circuit and zkeys are available to download:
* [Small](#small-size) (`10-2-1-2`)
* [Medium](#medium-size) (`7-7-3-3`)

### Dependency

* glibc 2.11 (Default of Ubuntu 20.04 LTS)

## Small size

* [zkeys_10-2-1-2_glibc-211.tar.gz](https://maci-develop-fra.s3.eu-central-1.amazonaws.com/v1.1.1-aa4ba27/10-2-1-2/zkeys_10-2-1-2_glibc-211.tar.gz) (403 MB)
* [ProcessMessages_10-2-1-2_test.0.zkey](https://maci-develop-fra.s3.eu-central-1.amazonaws.com/v1.1.1-aa4ba27/10-2-1-2/ProcessMessages_10-2-1-2_test.0.zkey) (190 MB)
* [TallyVotes_10-1-2_test.0.zkey](https://maci-develop-fra.s3.eu-central-1.amazonaws.com/v1.1.1-aa4ba27/10-2-1-2/TallyVotes_10-1-2_test.0.zkey) (71 MB)
* [SubsidyPerBatch_10-1-2_test.0.zkey](https://maci-develop-fra.s3.eu-central-1.amazonaws.com/v1.1.1-aa4ba27/10-2-1-2/SubsidyPerBatch_10-1-2_test.0.zkey) (202 MB)

`*.zkey` files are generated using `powersOfTau28_hez_final_20.ptau`

### Message processing

| Parameter | Value | Description |
|-----------|-------| ----------- |
| State tree depth | 10 | Allows 9,765,625 signups. | 
| Message tree depth | 2 | Allows 25 votes or key-change messages. | 
| Message batch tree depth | 1 |  Allows 5 messages to be processed per batch. |
| Vote option tree depth | 2 | Allows 25 vote options. |

### Vote tallying

| Parameter | Value | Description |
|-----------|-------| ----------- |
| State tree depth | 10 | Allows 9,765,625 signups. | 
| State leaf batch depth | 1 | Allows 5 user's votes to be processed per batch. | 
| Message batch tree depth | 2 |  Allows 25 messages to be processed per batch. |

## Medium size

* [zkeys_7-7-3-3_glibc-211.tar.gz](https://maci-develop-fra.s3.eu-central-1.amazonaws.com/v1.1.1-aa4ba27/7-7-3-3/zkeys_7-7-3-3_glibc-211.tar.gz) (4.9 GB)
* [ProcessMessages_7-7-3-3_test.0.zkey](https://maci-develop-fra.s3.eu-central-1.amazonaws.com/v1.1.1-aa4ba27/7-7-3-3/ProcessMessages_7-7-3-3_test.0.zkey) (2.2 GB)
  * generated using `powersOfTau28_hez_final_22.ptau`
* [TallyVotes_7-3-3_test.0.zkey](https://maci-develop-fra.s3.eu-central-1.amazonaws.com/v1.1.1-aa4ba27/7-7-3-3/TallyVotes_7-3-3_test.0.zkey) (884 MB)
  * generated using `powersOfTau28_hez_final_22.ptau`

### Message processing

| Parameter | Value | Description |
|-----------|-------| ----------- |
| State tree depth | 7 | Allows 78,125 signups. | 
| Message tree depth | 7 | Allows 78,125 votes or key-change messages. | 
| Message batch tree depth | 3 |  Allows 125 messages to be processed per batch. |
| Vote option tree depth | 3 | Allows 125 vote options. |

### Vote tallying

| Parameter | Value | Description |
|-----------|-------| ----------- |
| State tree depth | 7 | Allows 78,125 signups. | 
| State leaf batch depth | 3 | Allows 125 user's votes to be processed per batch. | 
| Message batch tree depth | 3 |  Allows 125 messages to be processed per batch. |


## contents of `*.tar.gz`

It contains compiled result of the circuit:
```
zkeys/
zkeys/ProcessMessages_7-9-3-4_test.sym
zkeys/ProcessMessages_7-9-3-4_test.circom
zkeys/ProcessMessages_7-9-3-4_test.dat
zkeys/TallyVotes_7-3-4_test_js/
zkeys/TallyVotes_7-3-4_test_js/TallyVotes_7-3-4_test.wasm
zkeys/TallyVotes_7-3-4_test_js/witness_calculator.js
zkeys/TallyVotes_7-3-4_test_js/TallyVotes_7-3-4_test.wat
zkeys/TallyVotes_7-3-4_test_js/generate_witness.js
zkeys/TallyVotes_7-3-4_test.sym
zkeys/TallyVotes_7-3-4_test.dat
zkeys/ProcessMessages_7-9-3-4_test.r1cs
zkeys/ProcessMessages_7-9-3-4_test
zkeys/ProcessMessages_7-9-3-4_test_cpp/
zkeys/ProcessMessages_7-9-3-4_test_cpp/fr.asm
zkeys/ProcessMessages_7-9-3-4_test_cpp/calcwit.cpp
zkeys/ProcessMessages_7-9-3-4_test_cpp/fr.hpp
zkeys/ProcessMessages_7-9-3-4_test_cpp/ProcessMessages_7-9-3-4_test.o
zkeys/ProcessMessages_7-9-3-4_test_cpp/calcwit.o
zkeys/ProcessMessages_7-9-3-4_test_cpp/main.o
zkeys/ProcessMessages_7-9-3-4_test_cpp/main.cpp
zkeys/ProcessMessages_7-9-3-4_test_cpp/ProcessMessages_7-9-3-4_test.cpp
zkeys/ProcessMessages_7-9-3-4_test_cpp/fr.o
zkeys/ProcessMessages_7-9-3-4_test_cpp/circom.hpp
zkeys/ProcessMessages_7-9-3-4_test_cpp/calcwit.hpp
zkeys/ProcessMessages_7-9-3-4_test_cpp/fr.cpp
zkeys/ProcessMessages_7-9-3-4_test_cpp/Makefile
zkeys/ProcessMessages_7-9-3-4_test_cpp/fr_asm.o
zkeys/ProcessMessages_7-9-3-4_test_js/
zkeys/ProcessMessages_7-9-3-4_test_js/witness_calculator.js
zkeys/ProcessMessages_7-9-3-4_test_js/ProcessMessages_7-9-3-4_test.wasm
zkeys/ProcessMessages_7-9-3-4_test_js/ProcessMessages_7-9-3-4_test.wat
zkeys/ProcessMessages_7-9-3-4_test_js/generate_witness.js
zkeys/TallyVotes_7-3-4_test_cpp/
zkeys/TallyVotes_7-3-4_test_cpp/fr.asm
zkeys/TallyVotes_7-3-4_test_cpp/calcwit.cpp
zkeys/TallyVotes_7-3-4_test_cpp/TallyVotes_7-3-4_test.cpp
zkeys/TallyVotes_7-3-4_test_cpp/fr.hpp
zkeys/TallyVotes_7-3-4_test_cpp/calcwit.o
zkeys/TallyVotes_7-3-4_test_cpp/main.o
zkeys/TallyVotes_7-3-4_test_cpp/main.cpp
zkeys/TallyVotes_7-3-4_test_cpp/fr.o
zkeys/TallyVotes_7-3-4_test_cpp/circom.hpp
zkeys/TallyVotes_7-3-4_test_cpp/calcwit.hpp
zkeys/TallyVotes_7-3-4_test_cpp/fr.cpp
zkeys/TallyVotes_7-3-4_test_cpp/TallyVotes_7-3-4_test.o
zkeys/TallyVotes_7-3-4_test_cpp/Makefile
zkeys/TallyVotes_7-3-4_test_cpp/fr_asm.o
zkeys/TallyVotes_7-3-4_test.r1cs
zkeys/TallyVotes_7-3-4_test.circom
zkeys/TallyVotes_7-3-4_test
```

---

## Contribution Hash

* [ProcessMessages_10-2-1-2_test.0.zkey](#ProcessMessages_10-2-1-2_test0zkey)
* [TallyVotes_7-3-3_test.0.zkey](#TallyVotes_7-3-3_test0zkey)
* [SubsidyPerBatch_10-1-2_test.0.zkey](#SubsidyPerBatch_10-1-2_test0zkey)


### ProcessMessages_10-2-1-2_test.0.zkey

```
23eb4980 d584c7ef 647478b9 dea49a6d
2c595cd0 43a0e9f2 e83fbfb7 b2fd7617
6fbe4b6f ba7f1f82 566c443d a8f0fec6
1c2c2662 20e0df3d 12a057f3 2a071937
```


### TallyVotes_10-1-2_test.0.zkey

```
ae12edd2 6f7f1d25 530177ab 27483fe0
ce9a8c26 9f015c49 203376da 911e295c
3f205792 5d661350 da391f34 16986d6a
61be4031 56220ca7 06ed3b9f e8504f11
```

### SubsidyPerBatch_10-1-2_test.0.zkey

```
16dfc388 eda0bfd7 ff529e42 505ed6b7
cbffbb79 9218b09b cfa2fe29 0806097a
52f4839f 58ff692b 2f572309 980f218b
c84bb980 a1346082 fb00a947 3c97d99e
```

### ProcessMessages_7-7-3-3_test.0.zkey

```
e688264b e1326553 b58492d4 7c2028bc
cda175f9 b786c4eb 44453080 369ab861
590816fe 257c1fe1 e079415b e4e1b626
a0f752f8 413a81ba f481d335 187e0091
```


### TallyVotes_7-3-3_test.0.zkey

```
6869646d 1faf2aec d8c70c85 0021858f
8c17db02 ede8be90 9a49924c 665c931f
66673899 095159c8 2a236903 4774f42b
225e270f b446f8ec 33545826 3e9444b9
```
