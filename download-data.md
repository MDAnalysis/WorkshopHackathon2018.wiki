Before the workshop, download test data to your laptop. These files will be used during the workshop.

We use [MDAnalysisData](https://www.mdanalysis.org/MDAnalysisData/), so you [must have installed it](https://www.mdanalysis.org/WorkshopHackathon2018/INSTALL.html#mdanalysis) already. Open the `python` interpreter
```bash
python
```
and in Python execute the following commands
```python
from MDAnalysisData import datasets as data
_ = data.fetch_adk_equilibrium()
_ = data.fetch_nhaa_equilibrium()
_ = data.fetch_ifabp_water()
_ = data.fetch_CG_fiber()
print(data.get_data_home())
```

You should see a progressbar for the download of each file (the `_ = ...` just assigns the output to a dummy variable because it is not important right now). The last line prints the exact location of the directory where all the downloaded files are stored. See [Managing data with MDAnalysisData](https://www.mdanalysis.org/MDAnalysisData/usage.html#managing-data) for more information for how and where trajectories are stored.

These commands will download data files and store them on your laptop in the `~/MDAnalysis_data` directory. 

NOTE: You will need about 2 GiB of free space on your disk drive.
