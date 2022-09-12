## SQANTI-SIM usage

#### 1. Activate the conda environment

Before running SQANTI-SIM, you will need to activate the conda environment. If you are running SQANTI-SIM from the terminal, use:

```
$ conda activate SQANTI-SIM.env 
```

On the other hand, if you are trying to use SQANTI-SIM from a bash script use:

```
$ source activate SQANTI-SIM.env 
```

#### 2. Add `cDNA_cupcake/sequence` to `$PYTHONPATH`

Once the environment is loaded, add *cDNA Cupcake* to the path:

```
(SQANTI-SIM.env)$ export PYTHONPATH=$PYTHONPATH:<path_to>/cDNA_Cupcake/sequence/
(SQANTI-SIM.env)$ export PYTHONPATH=$PYTHONPATH:<path_to>/cDNA_Cupcake/
```

#### 3. Run SQANTI-SIM

To run SQANTI-SIM, just call the python script `sqanti-sim.py` and choose one of the four running modes (*classif*, *design*, *sim* or *eval*) and specify the required and desired inputs. 

```
(SQANTI-SIM.env)$ usage: python sqanti-sim.py <mode> --help
(SQANTI-SIM.env)$ modes: classif, design, sim, eval
```

Refer to [*Parameters summary*](https://github.com/jmestret/SQANTI-SIM/wiki/Parameters-summary) for a brief explanation of the parameters for running SQANTI-SIM or use `python sqanti-sim.py <mode> --help`. For a detailed description of the different modes and how to use them refer to:
- [SQANTI-SIM: classif](https://github.com/jmestret/SQANTI-SIM/wiki/SQANTI-SIM:-classif)
- [SQANTI-SIM: design](https://github.com/jmestret/SQANTI-SIM/wiki/SQANTI-SIM:-design)
- [SQANTI-SIM: sim](https://github.com/jmestret/SQANTI-SIM/wiki/SQANTI-SIM:-sim)
- [SQANTI-SIM: eval](https://github.com/jmestret/SQANTI-SIM/wiki/SQANTI-SIM:-eval)
