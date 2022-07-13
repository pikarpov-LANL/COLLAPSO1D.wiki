## Dependencies

### GFORTRAN
Both the main CCSN code and the PyTorch wrapper can be compiled with `gfortran >= 9.4.0`.

### PyTorch
To install the latest PyTorch for CPU, follow the official [instructions](https://pytorch.org/). Lastly, we need to make sure all compilers link correctly.

### ~/.bashrc
Add the following to you `~/.bashrc` and then `source ~/.bashrc`:
```bash
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:.
```

## Installation

```bash
git clone https://github.com/pikarpov-LANL/1dccsn.git
```