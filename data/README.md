
```markdown
# Data

This project uses the open acces VOICED Database from PhysioNet.

Dataset:
https://physionet.org/content/voiced/1.0.0/
	Pollard, T., Moody, B. E., Lehman, L., Gow, B., Fernandes, C., Xie, C., Johnson, A., Mark, R. G., & Heldt, T. (2026). PhysioNet as a global platform for biomedical research. Nature Health. https://doi.org/10.1038/s44360-026-00096-z. Available from: https://pmc.ncbi.nlm.nih.gov/articles/PMC13641116/

The data are not included in this repository.

The Python WFDB package is used to access records directly from PhysioNet.

Example:

```python
import wfdb

record = wfdb.rdrecord("voice100", pn_dir="voiced")
```
```