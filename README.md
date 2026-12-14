# Cyber Security Data Analysis

Exploratory analysis of network traffic data that compares **benign** and **malicious** flows with Python, pandas and Matplotlib. The goal is to find which flow characteristics separate attack traffic from normal traffic. A written report is included as a PDF.

## Dataset

The analysis uses the `02-20-2018.csv` traffic capture from Kaggle (CSE-CIC-IDS2018 style flow records, with a `Label` column). The dataset is **not** included in this repository because of its size. Download it and save it as `dataset.csv` next to the scripts, or change the file name in the scripts.

## Analyses

| Script | What it does | Output |
| --- | --- | --- |
| `first.py` | Compares the average forward and backward packet lengths of benign and malicious traffic | `first.png` |
| `second.py` | Compares TCP flag counts between benign and malicious traffic | `Second.png` |
| `third.py` | Plots normalized histograms of selected flow features for benign vs. malicious traffic | `third.png` |

The full write-up of the method and findings is in [`Cyber_Security_Data_Analysis.pdf`](Cyber_Security_Data_Analysis.pdf).

## Tech stack

- Python 3
- pandas, NumPy
- Matplotlib

## Getting started

```bash
git clone https://github.com/BlackBazaar/Cyber_Security_Data_Analysis.git
cd Cyber_Security_Data_Analysis/Codes\&Views
pip install pandas numpy matplotlib
python first.py
```


---

**Author:** Umut Kuruluk · [Portfolio](https://www.umutkuruluk.com/en/projects) · [LinkedIn](https://www.linkedin.com/in/umut-kuruluk/)
