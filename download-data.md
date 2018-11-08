Before the workshop, download test data to your laptop. These files will be used during the workshop.

We use [MDAnalysisData](https://www.mdanalysis.org/MDAnalysisData/), so you [must have installed it](https://www.mdanalysis.org/WorkshopHackathon2018/INSTALL.html#mdanalysis) already. Open the `python` interpreter
```bash
python
```
and in Python execute the following commands
```python
from MDAnalysisData import datasets as data
data.fetch_adk_equilibrium()
data.fetch_nhaa_equilibrium()
data.fetch_ifabp_water()
data.fetch_CG_fiber()
```
These commands will download data files and store them on your laptop in the `~/MDAnalysis_data` directory. 

NOTE: You will need about 2 GiB of free space on your disk drive.
