**Prerequisite:** Follow the instructions on the [Installation and Environment Setup Page](https://github.com/imperial-qore/COSCO/wiki/Installation-and-Environment-Setup). 

To run experiments on COSCO simulation:
1. Prepare main.py by modifying the global simulation parameters (line 59), as shown in the figure:
<p align="center">
<img src="https://github.com/imperial-qore/COSCO/blob/master/wiki/0.png" width="500" align="middle">
</p>

2. Select the scheduling algorithm to run (line 96). For example, to run random scheduler use *RandomScheduler()*. To run GOBI scheduler use *GOBIScheduler(‘energy_latency’+str(HOSTS))*
<p align="center">
<img src="https://github.com/imperial-qore/COSCO/blob/master/wiki/1.png" width="900" align="middle">
</p>

3. Set datacenter (line  85). Currently the simulator supports *SimpleFog*, *BitbrainFog* and *AzureFog* datacenter characteristics.
<p align="center">
<img src="https://github.com/imperial-qore/COSCO/blob/master/wiki/2.png" width="500" align="middle">
</p>

4. Set workload generator (line 92). Currently supports a simple workload generator (*SWSD*) and BitBrain workload traces (*BWGD*).
<p align="center">
<img src="https://github.com/imperial-qore/COSCO/blob/master/wiki/3.png" width="500" align="middle">
</p>

5. Run main.py
```bash
python main.py (Same command in Linux/Windows)
```
All results would be stored in *logs/* folder. The *.pk* file in *logs/\*/* directory is the same as *all_datasets/simulator/$ALGO/\*.pk* where $ALGO is the algorithm. 
