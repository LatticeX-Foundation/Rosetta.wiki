1. Clone the repo:

```bash
git clone git@github.com:LatticeX-Foundation/Rosetta.git
```

2. Get the [emp-toolkit](https://github.com/emp-toolkit) submodule codebase because we rely on its core ZKP cryptographic functionalities: 

```bash
git submodule init
git submodule update
```

3. Compile and install this library:

```bash
./rosetta.sh compile --enable-protocol-zk
./rosetta.sh install
```

4. To run the examples and for more details, please refer to the [instruction notes](https://github.com/LatticeX-Foundation/Rosetta/blob/master/example/README.md#examples-zero-knowledge-proof).