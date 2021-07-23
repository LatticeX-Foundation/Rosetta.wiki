
1. Clone the branch with ZKP enabled:
> `git clone -b zkp_ml git@github.com:LatticeX-Foundation/Rosetta.git`

2. Get the emp-toolkit submodule code: 

> `git submodule init`

> `git submodule update`

3. Compile and install this library:

> ./rosetta.sh compile --enable-protocol-zk

> ./rosetta.sh install

4. To run the examples, please refer to this [instruction notes](https://github.com/LatticeX-Foundation/Rosetta/blob/zkp_ml/example/zkp_resnet/README.md).
