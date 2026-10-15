
```markdown
# Data

This project uses the VOICED Database from PhysioNet.

Dataset:
https://physionet.org/content/voiced/1.0.0/

The data are not included in this repository.

The Python WFDB package is used to access records directly from PhysioNet.

Example:

```python
import wfdb

record = wfdb.rdrecord("100", pn_dir="voiced")
```
```
# Reproducible dataset documentation

Your project repository should eventually contain:

```text
data/README.md
```

Include:

- dataset title;
- PhysioNet URL;
- database slug;
- version;
- access type;
- citation;
- records used, if a subset is used;
- instructions for loading/downloading the data.

Do not hide data-access decisions inside a notebook.
