### Organizer
Gaurav Mishra
### Attendees
Anupam Ghosh
<br />
Klaus Gmeinwieser
<br />
Vasudev Maduri
<br />
Ayush Bharadwaj
<br />
Kaushlendra Pratap Singh
<br />
Shreya Singh
<br />
Omar AbdelSamea
<br />
## Discussion
1. To work on the script which will read files and extract/split licenses.
2. To generate license statement along with [STRINGS.in](https://github.com/fossology/fossology/blob/master/src/nomos/agent/STRINGS.in) file SPDX released regex can be used. 
<br />Links to which are [licenses.json](https://spdx.org/licenses/licenses.json) and [exceptions.json](https://spdx.org/licenses/exceptions.json)
3. Suggested License statement generation to be done through regex using [intxeger](https://pypi.org/project/intxeger/)
4. Discussed with the mentors to shift the codebase of Atarashi to dask/vaex which will boost the runtime.
## Outline and Implementation
1. I reused the [script.py](https://github.com/hastagAB/SPDX-OSS-Dataset/blob/master/script.py) file to split the files in different combination of paras and will create its combinations: like para1+para3, para2+para4 after each traversal.
2. In general, in all licenses 60-70% of texts are the same and if the license belongs to the same organization with a different version then 90% of texts are the same. So increased dataset after splitting doesn't effectively contribute to improving semantic text similarity accuaracy.
3. Regex from the nomos file is very prominent in determining the organization and its version. So, suppose using the intxeger we are able to generate "Nsamples", and add to all the paras, the randomness could be minimized.
<br />`x = intxeger.build(r"motosoto open source licen[cs]e =FEW= (v|version )0\.?9\.?1")`
<br />`print(x.sample(N=5))`
<br />**_Output_** : ['motosoto open source license =FEW= version 0.9.1', 'motosoto open source licence =FEW= version 0.9.1', 'motosoto open source licence =FEW= v0.91', 'motosoto open source license =FEW= v0.91', 'motosoto open source license =FEW= v0.9.1']

4. To make the generated paras different unique, I have to just make sure that Nsample generated using regex are unique.
5. The number of datasets generated will depend on the number of paras + Nsamples.
6. Regex from SPDX released [licenses.json](https://spdx.org/licenses/licenses.json) and [exceptions.json](https://spdx.org/licenses/exceptions.json) can be extracted by redirecting to detailsUrl of JSON file -> standardLicenseTemplate (regex) -> licenseText (complete text).
## Workbook for the Week (Colab Notebook)
1. [Workbook-1.ipynb](https://colab.research.google.com/drive/1Q49H5RhZ8Z6aG6EYQJlxbo4JOvAg8K0v?usp=sharing)
2. [Workbook-2.ipynb](https://colab.research.google.com/drive/1z6X27pGzDIO2dHdfwYnpWZy1kYhEK4Th?usp=sharing)