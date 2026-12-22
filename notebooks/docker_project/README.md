# Voice diagnosis model
Based on the voiced databese from physionet
Open-access VOICED Database, version 1.0.0, available from [PhysioNet](https://physionet.org/content/voiced/1.0.0/).
Start Docker Desktop, then run these commands inside docker_project:

    docker build -t semester-project .
    docker run --rm semester-project

Expected confusion matrix: [[56, 25], [96, 135]].
Rows = actual classes 0, 1; columns = predicted classes 0, 1.
Rebuild after changing project files. Only load model files you trust.
