# 🔬 Methodology

## Overview

The project follows a structured data analysis and sentiment analysis workflow to extract meaningful information from smartphone reviews.

The complete workflow consists of the following stages:

**Dataset → Data Cleaning → Text Preprocessing → Exploratory Data Analysis → Sentiment Analysis → Visualization → Results**

---

## 1. 📥 Dataset Loading

The dataset is loaded into Python using the **Pandas** library.

```python
import pandas as pd

df = pd.read_csv("dataset.csv")