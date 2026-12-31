# Analysing Pharmaceutical Sales Data Project URL: https://roadmap.sh/projects/pharmaceutical-sales-data

Exploratory analysis of daily pharmaceutical sales (2 January 2014 to 8 October 2019) using pandas and Matplotlib.
 Project URL: https://roadmap.sh/projects/pharmaceutical-sales-data

## Dataset
`data/salesdaily.csv`, from [Pharma sales data on Kaggle](https://www.kaggle.com/milanzdravkovic/pharma-sales-data).
It has 2,106 daily rows, with sales quantities for eight ATC categories plus date fields.

| Code | Category |
|---|---|
| M01AB | Anti-inflammatory and antirheumatic, acetic acid derivatives |
| M01AE | Anti-inflammatory and antirheumatic, propionic acid derivatives |
| N02BA | Analgesics and antipyretics, salicylic acid and derivatives |
| N02BE | Analgesics and antipyretics, pyrazolones and anilides |
| N05B | Anxiolytics |
| N05C | Hypnotics and sedatives |
| R03 | Drugs for obstructive airway diseases |
| R06 | Antihistamines for systemic use |

## Project structure
```
Analysing-pharmaceutical-sales-data/
├── data/
│   └── salesdaily.csv
├── pharma_sales_analysis.ipynb
└── README.md
```

## How to run
1. Install the requirements: `pip install pandas matplotlib notebook`
2. From the project folder, run `jupyter notebook`
3. Open `pharma_sales_analysis.ipynb` and choose **Run All**

## Questions and findings
| Question | Finding |
|---|---|
| Total sales by category | N02BE leads (63,005), then N05B (18,646) and R03 (11,609). N05C is lowest (1,250). |
| Top individual brands | Not answerable: the data has ATC categories only, no brand names. |
| Top three, January 2015 | N02BE, N05B, R03 |
| Top three, July 2016 | N02BE, N05B, M01AB |
| Top three, September 2017 | N02BE, N05B, R03 |
| Sold most often in 2017 | N02BE, on 361 days |
| Highest average daily sales | N02BE, about 29.92 per day |
| Is R03 seasonal? | Yes. Average daily sales peak in December and are lowest in July and August. |

## Notes and limitations
- "Sold most often" means the number of days with at least one sale.
- 2019 is incomplete, so R03 months are compared by average daily sales.
- The seasonal pattern is descriptive; no statistical significance test was run.
