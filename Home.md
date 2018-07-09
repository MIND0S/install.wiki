

### LLVM 6.0 on Ubuntu 18.04

```shell
sudo vim /etc/apt/sources.list
```

Add:

```
deb http://apt.llvm.org/bionic/ llvm-toolchain-bionic-6.0 main
deb-src http://apt.llvm.org/bionic/ llvm-toolchain-bionic-6.0 main
```
```shell
wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key|sudo apt-key add -
# Fingerprint: 6084 F3CF 814B 57C1 CF12 EFD5 15CF 4D18 AF4F 7421
sudo apt-get update
sudo apt-get install clang-6.0 clang-tools-6.0 clang-6.0-doc libclang-common-6.0-dev libclang-6.0-dev libclang1-6.0 libllvm6.0 liblldb-6.0 llvm-6.0 llvm-6.0-dev llvm-6.0-doc llvm-6.0-examples llvm-6.0-runtime clang-format-6.0 python-clang-6.0 liblldb-6.0-dev lld-6.0 libfuzzer-6.0-dev
```

### Halide on Ubuntu 18.04

Install LLVM 6.0

```shell
which clang-6.0 
#/usr/bin/clang-6.0
sudo ln -s /usr/bin/clang-6.0 /usr/bin/clang
sudo ln -s /usr/bin/clang++-6.0 /usr/bin/clang++
sudo ln -s /usr/bin/llvm-config-6.0 /usr/bin/llvm-config

```

```shell
git clone https://github.com/halide/Halide.git
cd Halide
make -j
...
IRPrinter test passed
CodeGen_C test passed
ir_equality_test passed
Bounds test passed
expr_match test passed
deinterleave_vector test passed
modulus_remainder test passed
common_subexpression_elimination test passed
Solve test passed
Target test passed
is_monotonic test passed
Split predicate test passed
Interval test passed
Associativity test passed
...
Generator test passed
Propagate estimate test passed
...
```


### FFTW on Ubuntu 18.04

```shell
sudo apt-get install ocaml ocamlbuild autoconf automake indent libtool xfig transfig
```
