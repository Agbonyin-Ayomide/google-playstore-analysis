 🎯 Google Play Store — App Success Analysis

 📌 Project Overview
An end-to-end data analysis project investigating what makes a Google Play Store 
app successful — covering data cleaning, exploratory data analysis, 
machine learning modelling and an interactive Power BI dashboard.

❓ Business Problem
The Google Play Store has over 3 million apps. What separates successful apps 
from unsuccessful ones? This project answers that question using data.

 📊 Dataset
Source: [Kaggle — Google Play Store Apps](https://www.kaggle.com/datasets/lava18/google-play-store-apps)
Size: 10,841 raw rows → 8,886 after cleaning
Files: App metadata + 64,000 user reviews

🔧 Tools Used
Tool and Purpose 
| Python (Pandas, NumPy) | Data cleaning & EDA |
| Matplotlib & Seaborn | Data visualization |
| Scikit-learn | Machine learning model |
| Power BI | Interactive dashboard |
| GitHub | Version control |

🧹 Data Cleaning
- Removed 483 duplicate rows
- Fixed 1,474 missing ratings using median imputation
- Converted Installs, Price and Size from strings to numeric
- Converted Last Updated to datetime format
- Final dataset: 8,886 rows, 13 columns

📈 Key Findings
Finding and  Insight 
| FAMILY dominates | Most apps but not most installs |
| GAME leads installs | 31.54 billion total installs |
| 93.1% apps are free | Freemium is the dominant model |
| Paid apps rated 0.0

 📁 Project Structure
📁 google-playstore-analysis/
   ├── 📓 Googleplaystore.ipynb
   ├── 📊 google_playstore_dashboard.pbix
   ├── 📄 googleplaystore_cleaned.csv
   ├── 📄 playstore_main.csv
   ├── 📄 feature_importance.csv
   └── 🖼️ Charts (01-10).png
👤 Author
Agbonyin Ayomide
- LinkedIn: www.linkedin.com/in/ayomide-agbonyin
- Email: agbonyinayomide80@gmail.com
