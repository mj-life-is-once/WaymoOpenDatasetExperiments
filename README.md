# Playground for Waymo Open Dataset
This repository is made for the purpose of playing around with the Waymo Open Dataset to build familiarity with the autonomous driving data. 

- Waymo Open Dataset: https://waymo.com/open/download/

# Navigation
- Waymo Motion : [motion/README.md](motion/README.md)
  - Explores Motion scenarios as interaction graphs: protobuf structure, graph construction, community detection, temporal graph metrics, and graph-kernel classification of `validation` vs `validation_interactive`.
  - EDA notebook: [motion/EDA_OpenMotionDataset.ipynb](motion/EDA_OpenMotionDataset.ipynb)
  - Main analysis notebook: [motion/MainAnalysis.ipynb](motion/MainAnalysis.ipynb)
- Waymo Perception : [perception/README.md](perception/README.md)
- Waymo End-to-End : [e2e/README.md](e2e/README.md)

# Setup
1. Authenticate with Google Cloud Storage
```bash
gcloud auth application-default login
```

# Project Plan
- [Project Plan](PROJECT_PLAN.md)
