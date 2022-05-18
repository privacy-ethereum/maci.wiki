Following size of compiled circuit and zkeys are available to download:
* Small (`10-2-1-2`)
* Medium (`7-7-3-3`)
* Prod (`7-9-3-4`)

## Dependency

* glibc 2.11 (Default of Ubuntu 20.04 LTS)

## Small size

* [zkeys_10-2-1-2_glibc-211.tar.gz](https://maci-devops-zkeys.s3.ap-northeast-2.amazonaws.com/zkeys_10-2-1-2_glibc-211.tar.gz) (48 MB)
* [ProcessMessages_10-2-1-2_test.0.zkey](https://maci-devops-zkeys.s3.ap-northeast-2.amazonaws.com/ProcessMessages_10-2-1-2_test.0.zkey) (177 MB)
* [TallyVotes_10-1-2_test.0.zkey](https://maci-devops-zkeys.s3.ap-northeast-2.amazonaws.com/TallyVotes_10-1-2_test.0.zkey) (70 MB)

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

* [zkeys_7-7-3-3_glibc-211.tar.gz](https://maci-devops-zkeys.s3.ap-northeast-2.amazonaws.com/zkeys_7-7-3-3_glibc-211.tar.gz) (733 MB)
* [ProcessMessages_7-7-3-3_test.0.zkey](https://maci-devops-zkeys.s3.ap-northeast-2.amazonaws.com/ProcessMessages_7-7-3-3_test.0.zkey) (2.0 GB)
* [TallyVotes_7-3-3_test.0.zkey](https://maci-devops-zkeys.s3.ap-northeast-2.amazonaws.com/TallyVotes_7-3-3_test.0.zkey) (884 MB)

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


## Prod Size

`.zkey` fiile generated using `powersOfTau28_hez_final_24.ptau`.

* [zkeys-7-9-3-4.tar.gz](https://maci-devops.s3.ap-northeast-2.amazonaws.com/zkeys_7-9-3-4_glibc-211.tar.gz) (1.8 GB)
* [ProcessMessages_7-9-3-4_test.0.zkey](https://maci-devops-zkeys.s3.ap-northeast-2.amazonaws.com/ProcessMessages_7-9-3-4_test.0.zkey) (2.0 GB)
* [TallyVotes_7-3-4_test.0.zkey](https://maci-devops-zkeys.s3.ap-northeast-2.amazonaws.com/TallyVotes_7-3-4_test.0.zkey) (3.9 GB)

### Message processing

| Parameter | Value | Description |
|-----------|-------| ----------- |
| State tree depth | 7 | Allows 78,125 signups. | 
| Message tree depth | 9 | Allows 1,953,125 votes or key-change messages. | 
| Message batch tree depth | 3 |  Allows 125 messages to be processed per batch. |
| Vote option tree depth | 4 | Allows 625 vote options. |

### Vote tallying

| Parameter | Value | Description |
|-----------|-------| ----------- |
| State tree depth | 7 | Allows 78,125 signups. | 
| State leaf batch depth | 3 | Allows 125 user's votes to be processed per batch. | 
| Message batch tree depth | 4 |  Allows 625 messages to be processed per batch. |

---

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