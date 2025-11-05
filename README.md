# Amazon Polarity Sentiment Analysis

## Overview

This project implements a scalable sentiment analysis pipeline for Amazon product reviews using Apache Spark and Machine Learning. The system classifies reviews into positive or negative sentiment categories using TF-IDF feature extraction and Logistic Regression.

## Table of Contents

- [Project Description](#project-description)
- [Features](#features)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Data Requirements](#data-requirements)
- [Usage](#usage)
- [Model Details](#model-details)
- [Performance Metrics](#performance-metrics)
- [Output](#output)
- [Project Structure](#project-structure)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)


## Project Description

### Background

In the era of e-commerce, customer reviews play a crucial role in purchasing decisions. Amazon, being one of the largest online retailers, receives millions of product reviews daily. Automatically analyzing the sentiment of these reviews helps businesses understand customer satisfaction, identify product issues, and improve overall customer experience.

### Problem Statement

Manual analysis of large-scale review data is time-consuming and impractical. This project addresses the challenge of automatically classifying Amazon product reviews into positive or negative sentiments at scale, enabling:

- **Business Intelligence**: Quick insights into product reception
- **Customer Feedback Analysis**: Automated sentiment tracking
- **Quality Assurance**: Early detection of product issues through negative sentiment trends
- **Market Research**: Understanding customer preferences and pain points

### Solution Approach

This project implements a distributed machine learning pipeline that:

1. **Processes large-scale data** using Apache Spark's distributed computing framework
2. **Combines review titles and text** for comprehensive sentiment analysis
3. **Extracts meaningful features** using TF-IDF (Term Frequency-Inverse Document Frequency)
4. **Classifies sentiments** using Logistic Regression with binary classification
5. **Evaluates performance** across multiple metrics to ensure reliability
6. **Persists models** for production deployment and future predictions

### Technical Innovation

- **Distributed Processing**: Handles millions of reviews efficiently using Spark
- **Feature Engineering**: 20,000-dimensional TF-IDF features capture nuanced sentiment signals
- **Pipeline Architecture**: End-to-end automated workflow from raw text to predictions
- **HDFS Integration**: Seamless big data storage and retrieval
- **Production-Ready**: Model serialization enables easy deployment

### Use Cases

1. **E-commerce Platforms**: Automated review sentiment tagging
2. **Product Managers**: Real-time sentiment monitoring dashboards
3. **Marketing Teams**: Campaign effectiveness through customer sentiment
4. **Customer Service**: Priority routing based on negative sentiment detection
5. **Quality Control**: Identifying products with declining sentiment

### Dataset

The project uses the Amazon Polarity dataset, which contains:
- **Source**: Amazon product reviews
- **Classes**: Binary (Positive/Negative)
- **Features**: Review title and text
- **Scale**: Suitable for distributed processing
- **Format**: Preprocessed CSV files stored in HDFS

### Project Goals

- Achieve **>90% accuracy** in sentiment classification
- Process reviews in a **scalable, distributed manner**
- Create a **reusable pipeline** for production deployment
- Provide **comprehensive evaluation metrics** for model assessment
- Enable **easy model updates** and retraining

## Features

- **Distributed Processing**: Leverages Apache Spark for handling large-scale datasets
- **Text Preprocessing**: Combines title and review text for comprehensive feature extraction
- **TF-IDF Vectorization**: Advanced text feature engineering with 20,000 features
- **Binary Classification**: Polarity prediction using Logistic Regression
- **Comprehensive Evaluation**: Multiple metrics including accuracy, precision, recall, F1-score, and AUC
- **Model Persistence**: Saves trained models and evaluation metrics for future use
- **HDFS Integration**: Seamless integration with Hadoop Distributed File System

## Architecture

The pipeline consists of the following stages:

1. **Data Ingestion**: Load preprocessed data from HDFS
2. **Feature Engineering**: 
   - Text tokenization
   - Hashing Term Frequency (HashingTF)
   - Inverse Document Frequency (IDF)
3. **Label Encoding**: Convert polarity labels to numerical format
4. **Model Training**: Logistic Regression with 10 iterations
5. **Evaluation**: Multi-metric performance assessment
6. **Persistence**: Save model and metrics locally

## Prerequisites

### System Requirements

- **Operating System**: Linux/Unix, Windows, or macOS
- **Memory**: Minimum 8GB RAM (16GB recommended)
- **Storage**: 10GB free space for data and models

### Software Dependencies

- **Python**: 3.7 or higher
- **Apache Spark**: 3.0 or higher
- **Hadoop**: 3.x (for HDFS)
- **Java**: JDK 8 or 11

### Python Libraries

```bash
pyspark>=3.0.0
```

## Installation

### 1. Set Up Spark Environment

```bash
# Download Apache Spark
wget https://archive.apache.org/dist/spark/spark-3.3.0/spark-3.3.0-bin-hadoop3.tgz
tar -xvf spark-3.3.0-bin-hadoop3.tgz
export SPARK_HOME=/path/to/spark-3.3.0-bin-hadoop3
export PATH=$SPARK_HOME/bin:$PATH
```

### 2. Set Up Hadoop (if not already installed)

```bash
# Download Hadoop
wget https://archive.apache.org/dist/hadoop/common/hadoop-3.3.1/hadoop-3.3.1.tar.gz
tar -xvf hadoop-3.3.1.tar.gz
export HADOOP_HOME=/path/to/hadoop-3.3.1
export PATH=$HADOOP_HOME/bin:$PATH
```

### 3. Install Python Dependencies

```bash
pip install pyspark
```

### 4. Configure Spark Event Logging (Optional)

```bash
# Create event log directory
mkdir -p C:/Users/mahad/spark-events  # Windows
# or
mkdir -p ~/spark-events  # Linux/Mac
```

## Data Requirements

### Input Data Format

The system expects CSV files with the following schema:

| Column   | Type    | Description                    |
|----------|---------|--------------------------------|
| polarity | Integer | Sentiment label (1 or 2)       |
| title    | String  | Product review title           |
| text     | String  | Full review text               |

### Data Paths

Update the following paths in the scripts:

**Training Data**:
```
hdfs://localhost:9000/user/mahad/processed/processed_train/processed_complete_train.csv
```

**Testing Data**:
```
hdfs://localhost:9000/user/mahad/processed/processed_test/processed_complete_test.csv
```

## Usage

### Training the Model

```bash
spark-submit train_amazon_model.py
```

This will:
- Load training and testing data from HDFS
- Train a Logistic Regression model
- Evaluate performance on test data
- Save the model to `./output/logreg_amazon_tfidf_model`
- Save metrics to `./output/metrics_<timestamp>.json`

### Making Predictions

```bash
spark-submit predict_amazon_model.py
```

This will:
- Load the saved model
- Make predictions on test data
- Display sample predictions
- Calculate accuracy
- Save predictions to `amazon_predictions.csv`

## Model Details

### Pipeline Components

1. **Tokenizer**: Splits text into individual words
2. **HashingTF**: Converts words to feature vectors (20,000 features)
3. **IDF**: Applies inverse document frequency weighting
4. **StringIndexer**: Converts string labels to numerical indices
5. **LogisticRegression**: Binary classifier with 10 iterations

### Hyperparameters

- **Number of Features**: 20,000
- **Max Iterations**: 10
- **Feature Column**: `features`
- **Label Column**: `label`

## Performance Metrics

The model is evaluated using:

- **Accuracy**: Overall classification accuracy
- **Precision**: Weighted precision across classes
- **Recall**: Weighted recall across classes
- **F1-Score**: Harmonic mean of precision and recall
- **AUC**: Area Under the ROC Curve

Example output:
```
Model Evaluation Metrics:
accuracy: 0.9245
precision: 0.9238
recall: 0.9245
f1_score: 0.9241
auc: 0.9710
```

## Output

### Model Output

- **Location**: `./output/logreg_amazon_tfidf_model`
- **Format**: PySpark PipelineModel
- **Components**: Full pipeline including preprocessing and classifier

### Metrics Output

- **Location**: `./output/metrics_<timestamp>.json`
- **Format**: JSON
- **Contents**: All evaluation metrics with timestamp

### Predictions Output

- **Location**: `amazon_predictions.csv`
- **Columns**: `text`, `polarity`, `prediction`

## Project Structure

```
├── train_amazon_model.py          # Model training script
├── predict_amazon_model.py        # Prediction script
├── output/                         # Output directory
│   ├── logreg_amazon_tfidf_model/ # Saved model
│   └── metrics_*.json             # Evaluation metrics
├── amazon_predictions.csv         # Prediction results
└── README.md                       # This file
```

## Configuration

### Update HDFS Paths

Modify the paths in `train_amazon_model.py`:

```python
train_path = "hdfs://localhost:9000/user/<your_user>/train.csv"
test_path = "hdfs://localhost:9000/user/<your_user>/test.csv"
```

### Adjust Spark Configuration

Modify Spark settings in the scripts:

```python
spark = SparkSession.builder \
    .appName("YourAppName") \
    .config("spark.executor.memory", "4g") \
    .config("spark.driver.memory", "4g") \
    .getOrCreate()
```

### Model Hyperparameters

Adjust in `train_amazon_model.py`:

```python
hashingTF = HashingTF(numFeatures=20000)  # Change feature count
lr = LogisticRegression(maxIter=10)       # Change iterations
```

## Troubleshooting

### Common Issues

**1. HDFS Connection Error**
```
Error: Connection refused to HDFS
```
**Solution**: Ensure Hadoop is running:
```bash
start-dfs.sh
jps  # Check if NameNode and DataNode are running
```

**2. Memory Issues**
```
Error: Java heap space
```
**Solution**: Increase executor and driver memory:
```python
.config("spark.executor.memory", "8g")
.config("spark.driver.memory", "8g")
```

**3. Empty Dataset Error**
```
ValueError: One of the datasets is empty after cleaning
```
**Solution**: Check data paths and ensure CSV files contain valid data

**4. Model Not Found**
```
Error: Path does not exist: saved_model_amazon
```
**Solution**: Train the model first using `train_amazon_model.py`


## Contact

For questions or support, please open an issue in the repository.

## Acknowledgments

- Apache Spark community for the excellent ML library
- Amazon for the review dataset
- Contributors and maintainers

---

**Last Updated**: November 2025
