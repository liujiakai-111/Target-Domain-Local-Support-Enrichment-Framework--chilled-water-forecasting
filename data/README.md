# Data preparation

The raw datasets used in this study are not redistributed in this repository.

## Main dataset

The main experiment uses office-building chilled-water meter data, metadata, and weather records from the Building Data Genome Project 2:

- Dataset: https://www.kaggle.com/datasets/claytonmiller/buildingdatagenomeproject2
- Reference: https://doi.org/10.1038/s41597-020-00712-x

The main cohort is fixed to the 30 IDs in Appendix A.2, rather than any newly ranked set of 30 buildings. The release will include `configs/main_cohort_30.csv` and checks against that manifest.

## External datasets

The exploratory cases use:

- LBNL Building 59: https://bbd.labworks.org/ds/bbd/lbnlbldg59
- ORNL Flexible Research Platform original dataset: https://doi.org/10.13139/ORNLNCCS/1888811
- Processed FRP data, accessed through the TUM-EMT Open Energy Data Collection: https://collab.dvb.bayern/spaces/TUMenmantech/pages/557810667/TUM-EMT+Open+Energy+Data+Collection

## Local directory structure

After downloading the datasets, place them under:

```text
data/
├── raw/
│   ├── bdg2/
│   ├── b59/
│   └── frp/
├── interim/
├── processed/
└── README.md
```

The exact required filenames and preprocessing commands will be documented with the public code release.

Raw and processed datasets are excluded from Git tracking. Users must comply with the licenses and terms specified by the original data providers.
