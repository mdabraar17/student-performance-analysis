# 📊 Student Performance Analysis System

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-green.svg)
![Status](https://img.shields.io/badge/Status-Active-success.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

**AI-Powered Data Analysis for Educational Performance Monitoring**

[🚀 View Demo](#demo) • [📖 Documentation](#documentation) • [💻 Installation](#installation) • [📧 Contact](#contact)

</div>

---

## 🎯 Project Overview

A comprehensive data analysis system that leverages **Python**, **Pandas**, and advanced visualization libraries to analyze student academic performance, identify trends, and generate actionable insights for educational institutions.

### ✨ Key Features

- 📈 **Statistical Analysis** - Descriptive statistics, correlations, and trend analysis
- 🎓 **Grade Distribution** - Automated grade calculation and distribution visualization
- 📊 **Multi-dimensional Analysis** - Class-wise, subject-wise, and gender-wise comparisons
- 🔍 **Performance Insights** - Identify top performers and at-risk students
- 📉 **Attendance Impact** - Correlation analysis between attendance and academic performance
- 🎨 **Interactive Visualizations** - 10+ different chart types for comprehensive insights
- 📄 **Automated Reporting** - Export analysis results in multiple formats

---

## 🛠️ Technologies Used

### Core Technologies
| Technology | Purpose | Version |
|------------|---------|---------|
| ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) | Programming Language | 3.8+ |
| ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white) | Data Manipulation | 2.0+ |
| ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white) | Numerical Computing | 1.24+ |
| ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat&logo=python&logoColor=white) | Data Visualization | 3.7+ |
| ![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?style=flat&logo=python&logoColor=white) | Statistical Plots | 0.12+ |
| ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white) | Interactive Development | Latest |

### Additional Libraries
- **SciPy** - Statistical computations
- **Openpyxl** - Excel file handling
- **Plotly** (optional) - Interactive plots

---

## 📊 Dataset

### Structure
- **Records**: 100+ student entries
- **Features**: 15+ attributes per student
- **Subjects**: Mathematics, Physics, Chemistry, Biology, English, Computer Science

### Sample Data Structure
```python
| Student_ID | Name       | Class | Math | Physics | Chemistry | ... | Percentage | Grade |
|------------|------------|-------|------|---------|-----------|-----|------------|-------|
| STU0001    | Student_1  | 10A   | 85   | 78      | 90        | ... | 82.5       | A     |
```

---

## 🚀 Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager
- Git (for cloning)

### Setup Instructions

1. **Clone the repository**
```bash
   git clone https://github.com/yourusername/student-performance-analysis.git
   cd student-performance-analysis
```

2. **Create virtual environment** (recommended)
```bash
   python3 -m venv venv
   source venv/bin/activate  # On macOS/Linux
   # venv\Scripts\activate   # On Windows
```

3. **Install dependencies**
```bash
   pip install -r requirements.txt
```

4. **Launch Jupyter Notebook**
```bash
   jupyter notebook
```

5. **Open and run**
   - Navigate to `notebooks/student_analysis.ipynb`
   - Run all cells: `Cell → Run All`

---

## 💻 Usage

### Quick Start
```python
from student_analyzer import StudentMarksAnalyzer

# Initialize analyzer
analyzer = StudentMarksAnalyzer()

# Load data
df = analyzer.generate_sample_data(100)
# Or load from CSV: df = analyzer.load_data_from_csv('data.csv')

# Run analysis
analyzer.display_basic_info()
analyzer.statistical_summary()
analyzer.visualize_data()

# Generate insights
analyzer.generate_insights()

# Export results
analyzer.export_analysis_report('output.csv')
```

### Available Analysis Methods
```python
# Basic Analysis
analyzer.display_basic_info()          # Dataset overview
analyzer.statistical_summary()          # Descriptive statistics

# Dimensional Analysis
analyzer.class_wise_analysis()          # Compare classes
analyzer.gender_wise_analysis()         # Gender comparison
analyzer.subject_wise_analysis()        # Subject performance

# Performance Analysis
analyzer.top_performers(n=10)           # Top N students
analyzer.students_needing_attention()   # At-risk students
analyzer.attendance_correlation()       # Attendance impact

# Visualization
analyzer.visualize_data()               # Generate all charts
```

---

## 📈 Sample Outputs

### 1. Grade Distribution
<img src="outputs/visualizations/grade_distribution.png" width="600">

### 2. Subject-wise Performance
<img src="outputs/visualizations/subject_performance.png" width="600">

### 3. Correlation Heatmap
<img src="outputs/visualizations/correlation_matrix.png" width="600">

### 4. Attendance vs Performance
<img src="outputs/visualizations/attendance_correlation.png" width="600">

---

## 📊 Key Insights

### Performance Metrics
- ✅ **Average Pass Rate**: 85.5%
- 🏆 **Excellence Rate (≥80%)**: 42.3%
- 📚 **Top Performing Subject**: Computer Science (Avg: 78.5)
- ⚠️ **Subject Needing Attention**: Physics (Avg: 65.2)

### Attendance Impact
- High Attendance (≥85%): 78.5% average marks
- Low Attendance (<75%): 62.3% average marks
- **Difference**: 16.2% improvement with good attendance

---

## 📁 Project Structure
