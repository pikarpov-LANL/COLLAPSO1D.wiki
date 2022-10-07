## Quick Start
To process progenitor data and to compile the code with PyTorch included, all you need to do is run:
```shell
make
```
This will move the processed input data and executable to the project folder. To run the model:
```shell
cd project/1dmlmix
./1dmlmix
```
Congratulations! You just blew up a star!

## Setup details

### Progenitor Data Setup

You can setup parameters and choose which stellar progenitor data to prepare. In our case, we are using Stan Woosley's datasets.
```shell
vi prep_data/setup
```
to process and move the data to the project folder:
```shell
make data
```
Take note of the `Number of cells` (depend on the initial cell mass), since that determines the grid size (<Number of Cells (from Data)>) parameter for the main simulation setup.

### 1dccsn simulation setup
All of the simulation parameters can be adjust here (don't forget about `<Number of Cells (from Data)>`):
```shell
vi project/1dmlmix/setup
```
Next to compile:
```shell
make project
```
Lastly to run:
```shell
cd project/1dmlmix
./1dmlmix
```
to process and move the data to the project folder:
```shell
make data
```
Take note of the `Number of cells` (depend on the initial cell mass), since that determines the grid size (<Number of Cells (from Data)>) parameter for the main simulation setup.

### Setup Conversion from Binary to Readable Output
The setup can be done either by editing `setup_readout` or by cmd arguments. In the first case:
```shell
cd project/1dmlmix
vi setup_readout
./readout
```
or you can provide the same 3 arguemnts, (Input, Output, #Dumps), as arguments to the `readout` executable:
```shell
cd project/1dmlmix
./readout Input Output ndumps
```

---
### Make Commands
Data preparation:
```shell
make data
```
Model compilation
```shell
make project
```
To convert from binary output to readable tables, you need to run `readout`. Compile it by:
```shell
make readout
```
Combined data prep, model compilation, and to get a binary to readable output executable:
```shell
make
```
In addition, you can prepare examples:
```shell
make examples
```
Lastly, clean up everything:
```shell
make clean
```

---
### Setup Parameters

```
<Input File>
Data
<Output File>
Out_removepk
<Input PyTorch Model>
traced_model.pt
<Input Grid Size to interpolate for PyTorch Model>
200
<Dump # to read>
1
<Dump time intervals [s]>
1.d-3
<Max time [s]>
0.225
<Artifiicqial Viscocity #1>
1.0
<Artificial Viscocity #2>
.25
<External Force (not default)>
1
<EoS option>
4
<If > 1, include core mass>
2.d0
<delp (not default)>
1.d-5
<Number of steps per luminosity output>
1
<Damping Term>
0.01
<Damping zones below this number>
1
<Flux limiter option>
1
<Capture rate option>
1
<Changing the nuclear potential energy (don't touch!)>
1.0
<yefact (not used)>
1.0
```

---

### Extra options
#### Input PyTorch Model

* `None` - sets turbulent pressure to 0 and doesn't use any ML subroutines
* `ModelName.pt` - uses ML subroutines (model name can be anything)

#### EOS options

* `1` - uses eospg - perfect gas equation of state
* `2` - uses eospgr - equation of state that includes gas and radiation pressure
* `3` - uses eos3 - Ocean eos assuming NSE and Swesty-Lattimer eos below `rhoswe`. Switches back to the internal energy variable of state.
* `4` - uses eos3 - Ocean eos assuming NSE and Swesty-Lattimer eos below `rhoswe`