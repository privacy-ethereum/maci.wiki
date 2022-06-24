NOTE: Please be ensure that files provided from this page are for `v1`(`04f3597d998bd6da939ada8a895612a437d1e66a`). Commit `8ef789349369153cdee74bbb0678e63b150ef346` is not compatible with this files.

Following size of compiled circuit and zkeys are available to download:
* [Small](#small-size) (`10-2-1-2`)
* [Medium](#medium-size) (`7-7-3-3`)
* [Large](#large-size) (`12-12-3-5`)
  * Warning: TallyVotes of this large params couldn't generate a proof at the moment
* [Prod](#prod-size) (`7-9-3-4`)

### Dependency

* glibc 2.11 (Default of Ubuntu 20.04 LTS)

## Small size

* [zkeys_10-2-1-2_glibc-211.tar.gz](https://maci-devops-zkeys.s3.ap-northeast-2.amazonaws.com/zkeys_10-2-1-2_glibc-211.tar.gz) (48 MB)
* [ProcessMessages_10-2-1-2_test.0.zkey](https://maci-devops-zkeys.s3.ap-northeast-2.amazonaws.com/ProcessMessages_10-2-1-2_test.0.zkey) (177 MB)
  * generated using `powersOfTau28_hez_final_20.ptau`
* [TallyVotes_10-1-2_test.0.zkey](https://maci-devops-zkeys.s3.ap-northeast-2.amazonaws.com/TallyVotes_10-1-2_test.0.zkey) (70 MB)
  * generated using `powersOfTau28_hez_final_20.ptau`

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
  * generated using `powersOfTau28_hez_final_22.ptau`
* [TallyVotes_7-3-3_test.0.zkey](https://maci-devops-zkeys.s3.ap-northeast-2.amazonaws.com/TallyVotes_7-3-3_test.0.zkey) (884 MB)
  * generated using `powersOfTau28_hez_final_21.ptau`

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

## Large size

* [zkeys_12-12-3-5_glibc-211.tar.gz](https://maci-devops-zkeys.s3.ap-northeast-2.amazonaws.com/zkeys_12-12-3-5_glibc-211.tar.gz) (10.6 GB)
* [ProcessMessages_12-12-3-5_test.0.zkey](https://maci-devops-zkeys.s3.ap-northeast-2.amazonaws.com/ProcessMessages_12-12-3-5_test.0.zkey) (2.9 GB)
  * generated using `powersOfTau28_hez_final_23.ptau`
* [TallyVotes_12-3-5_test.0.zkey](https://maci-devops-zkeys.s3.ap-northeast-2.amazonaws.com/TallyVotes_12-3-5_test.0.zkey) (32.8 GB)
  * generated using `powersOfTau28_hez_final_26.ptau`

### Message processing

| Parameter | Value | Description |
|-----------|-------| ----------- |
| State tree depth | 12 | Allows 244,140,625 signups. | 
| Message tree depth | 12 | Allows 244,140,625 votes or key-change messages. | 
| Message batch tree depth | 3 |  Allows 125 messages to be processed per batch. |
| Vote option tree depth | 5 | Allows 625 vote options. |

### Vote tallying

| Parameter | Value | Description |
|-----------|-------| ----------- |
| State tree depth | 12 | Allows 244,140,625 signups. | 
| State leaf batch depth | 3 | Allows 125 user's votes to be processed per batch. | 
| Message batch tree depth | 5 |  Allows 3,125 messages to be processed per batch. |

## Prod Size


* [zkeys-7-9-3-4.tar.gz](https://maci-devops-zkeys.s3.ap-northeast-2.amazonaws.com/zkeys_7-9-3-4_glibc-211.tar.gz) (1.7 GB)
* [ProcessMessages_7-9-3-4_test.0.zkey](https://maci-devops-zkeys.s3.ap-northeast-2.amazonaws.com/ProcessMessages_7-9-3-4_test.0.zkey) (2.0 GB)
  * generated using `powersOfTau28_hez_final_22.ptau`
* [TallyVotes_7-3-4_test.0.zkey](https://maci-devops-zkeys.s3.ap-northeast-2.amazonaws.com/TallyVotes_7-3-4_test.0.zkey) (3.9 GB)
  * generated using `powersOfTau28_hez_final_23.ptau`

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

---

## Contribution Hash

* (TBD) ProcessMessages_10-2-1-2_test.0.zkey
* (TBD) TallyVotes_10-1-2_test.0.zkey
* [ProcessMessages_7-7-3-3_test.0.zkey](#ProcessMessages_7-7-3-3_test0zkey)
* [TallyVotes_7-3-3_test.0.zkey](#TallyVotes_7-3-3_test0zkey)
* [ProcessMessages_12-12-3-5_test.0.zkey](#ProcessMessages_12-12-3-5_test0zkey)
* [TallyVotes_12-3-5_test.0.zkey](#TallyVotes_7-3-5_test0zkey)
* [ProcessMessages_7-9-3-4_test.0.zkey](#ProcessMessages_7-9-3-4_test0zkey)
* [TallyVotes_7-3-3_test.0.zkey](#TallyVotes_7-3-3_test0zkey)


### ProcessMessages_7-7-3-3_test.0.zkey

```
f9dcad38 39f2ebb2 8fb72f49 5770028f
f649a655 d7d09a7b fc5dd5b2 fa4581ef
99d1ad5c 00967c3d 86a5259a 3fba1997
580973b9 e9f13fcb 18c4269f 5085ce1f
```


### TallyVotes_7-3-3_test.0.zkey

```
b3d65f52 087dd163 89877b6b 4acce65b
15a8de51 526f3f0b 0120a91e 98b0a5b5
f5030c92 2f5a0555 45436207 e6e6f49d
d280c00e 16286cb5 805ddbdc 528f7795
```

### ProcessMessages_12-12-3-5_test.0.zkey

```
d36a6613 529d1398 9eb6ef10 4265d8a6
9c47644c 9b401fe4 929831bd cd0e245c
90a611fd 6e76f074 7ed50ee1 51cf516a
6d6e7d7a 6666cd49 d48e56f8 c4f38c5e
```

### TallyVotes_12-3-5_test.0.zkey

```
5a29212c 74a0af5f 6f672519 197c6888
1eaca481 2c2d3db4 3e8dbd3a 262187b1
4ba05047 0dea69c2 851021fb 445cf191
cd66986f 3beb8057 bc844ab2 a7762ae7
```

### ProcessMessages_7-9-3-4_test.0.zkey

```
610bb7e1 d4dc2cff abfd332f 97b0de55
cd003e17 1e68f0cb d7be0868 9c502c56
e27742c3 300ac19b ddf25412 80413d8f
ea4b017a 77fd0a0c be0717c5 42595ffd
```


### TallyVotes_7-3-3_test.0.zkey

```
f01db680 505aa3f9 309354ca a43fc999
1dc6e590 924b885a ce87a1d6 9e38b061
b40ed96c c0a69bb2 c9159b0c 0b35d8c7
9ac6f711 9ffee285 c6d12af3 10ed9ca3
```