# CICIoMT2024 benchmark: mirror and official dataset code

Code for the manuscript "Is newer better? A leakage-audited, clinically risk-aware benchmark of machine learning, deep learning, quantum, generative and agentic AI for intrusion detection in the Internet of Medical Things".

## Data

The data are not stored here. Download the official Wi-Fi/MQTT release from IEEE DataPort (DOI 10.21227/tq0p-ag21). The Kaggle mirror used for the robustness check is `amineipad/cic-iomt-dataset-2024`.

## Notebooks

| Folder | Notebook | Content | Manuscript |
|---|---|---|---|
| Official_Dataset_Code | nb1_official_v2 | label mapping, de-duplication, splits | Section 3 |
| | nb2_official | machine learning | Sections 5.1, 5.2 |
| | nb3_official | deep learning | Section 5.2 |
| | nb4_official | quantum models and classical twins | Section 5.3 |
| | nb5_official | prompting, LoRA, CTGAN, SMOTE | Section 5.4 |
| | nb6_official | LLM agent | Section 5.5 |
| | nb8_revision_checks | controlled checks for the revision | Sections 3.2, 5.12 to 5.16 |
| Official_Dataset_Features | nb7a to nb7d | repeated seeds and runs without IAT | Sections 5.8, 5.11 |
| Mirror_Dataset_Code | cic_iomt1, nb2 to nb6 | the same pipeline on the 18-class mirror | Section 5.10 |
| NB8_results | CSV and JSON files | output tables of NB8 | Sections 5.12 to 5.16 |

## Order of running

Run notebook 1 first. It writes the split files that the other notebooks read. The notebooks were run on Kaggle with T4 GPUs.

## Seeds and checks

The split uses seed 42. Machine learning, deep learning and quantum models use seeds 42, 7 and 2024. `NB8_results/H2_split_info.json` gives the row count and SHA-256 checksum of each split and the software versions. The row hashes of every split are in `H1_split_row_hashes.npz`, attached to release v1.0 of this repository.

## Note on IAT

In this release the IAT column stores the recording time of the traffic, not the time between packets. Report results without it.
