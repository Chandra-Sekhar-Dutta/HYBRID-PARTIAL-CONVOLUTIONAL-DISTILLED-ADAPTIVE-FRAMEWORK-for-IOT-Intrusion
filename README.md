# Intrusion Detection System - CSE-CIC-IDS2018 Analysis

## Overview

This project analyzes network intrusion detection data using the CSE-CIC-IDS2018 dataset. The goal is to build and evaluate machine learning models for detecting cybersecurity intrusions and anomalous network behavior in AWS environments.

## Project Description

The CSE-CIC-IDS2018 dataset contains network traffic data collected in a controlled AWS environment with both benign and malicious activities. This project processes, analyzes, and models this data to develop effective intrusion detection systems.

## Dataset Information

### Files
- **02-14-2018.csv** - Network traffic data from February 14, 2018
- **02-15-2018.csv** - Network traffic data from February 15, 2018
- **02-16-2018.csv** - Network traffic data from February 16, 2018
- **02-20-2018.csv** - Network traffic data from February 20, 2018
- **02-21-2018.csv** - Network traffic data from February 21, 2018
- **02-22-2018.csv** - Network traffic data from February 22, 2018
- **02-23-2018.csv** - Network traffic data from February 23, 2018
- **03-02-2018.csv** - Network traffic data from March 2, 2018

### Original Data Sources
The `Original Network Traffic and Log data/` directory contains raw network traffic captures and logs:
- **Friday-02-03-2018/** - Contains network pcap and log files from February 3, 2018
- **Friday-16-02-2018/** - Contains network pcap and log files from February 16, 2018
- **Friday-23-02-2018/** - Contains network pcap and log files from February 23, 2018
- **Thursday-01-03-2018/** - Contains data from March 1, 2018
- **Thursday-15-02-2018/** - Contains data from February 15, 2018

Each directory includes:
- `logs.zip` - Compressed log files
- `pcap.zip` - Compressed packet capture files

## Project Structure

```
.
├── README.md                                          # Project documentation
├── .gitignore                                         # Git ignore rules
├── Intrusion-CSE-CIC-IDS2018-AWS-AB-CD.ipynb        # Main analysis notebook
├── Dataset/                                           # Processed CSV data files
├── Original Network Traffic and Log data/            # Raw pcap and log data
└── flagged/                                          # Output directory for flagged samples
```

## Getting Started

### Prerequisites
- Python 3.7+
- Jupyter Notebook or JupyterLab
- Required libraries (see below)

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd MYPROJECT
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install required packages:
```bash
pip install -r requirements.txt
```

### Running the Analysis

1. Start Jupyter Notebook:
```bash
jupyter notebook
```

2. Open `Intrusion-CSE-CIC-IDS2018-AWS-AB-CD.ipynb`

3. Run the cells sequentially to:
   - Load and explore the dataset
   - Perform data preprocessing and feature engineering
   - Train intrusion detection models
   - Evaluate model performance
   - Generate predictions and flagged samples

## Key Features

- **Data Exploration**: Comprehensive analysis of network traffic patterns
- **Feature Engineering**: Creation of relevant features for intrusion detection
- **Model Development**: Implementation of machine learning algorithms for classification
- **Performance Evaluation**: Detailed metrics and visualizations
- **Anomaly Detection**: Identification and flagging of suspicious network behavior

## Dataset Features

The CSV files typically contain network flow features such as:
- Source and destination IP addresses
- Source and destination ports
- Protocol types
- Packet and byte counts
- Flow duration
- Flags and flow statistics
- Benign/Malicious labels (in labeled data)

## Output

Results and flagged samples are stored in the `flagged/` directory for further analysis and investigation.

## Requirements

Core dependencies include:
- pandas - Data manipulation and analysis
- numpy - Numerical computing
- scikit-learn - Machine learning algorithms
- matplotlib/seaborn - Data visualization
- jupyter - Interactive notebooks

See `requirements.txt` for complete dependency list.

## Data Citation

**Dataset Source**: CSE-CIC-IDS2018
- **Reference**: Sharafaldin, I., Lashkari, A. H., & Ghorbani, A. A. (2018). Toward generating a new intrusion detection dataset and intrusion traffic characterization. ICISS 2018.
- **Link**: https://www.unb.ca/cic/datasets/ids-2018.html

## License

[Specify your project license here]

## Contributing

[Add contribution guidelines if applicable]

## Contact

[Add contact information if applicable]

## Notes

- Large files are excluded from version control (see `.gitignore`)
- Raw pcap files are provided in compressed format to save space
- CSV files contain processed network flow data suitable for machine learning

## Future Work

- [ ] Implement deep learning models (LSTM, CNN)
- [ ] Real-time intrusion detection system
- [ ] Explainability analysis (SHAP, LIME)
- [ ] Performance optimization and model tuning
- [ ] Deployment pipeline and model serving
