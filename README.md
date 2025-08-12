# Customer Segmentation with Sales Data

## Project Overview
This project performs comprehensive customer segmentation analysis using B2B sales transaction data. It combines sales data from multiple months with customer status information to identify customer segments and provide business insights.

## What This Project Does

### 1. **Customer Segmentation Analysis**
- **Clustering Algorithm**: Uses K-Means clustering to segment customers based on their purchasing behavior
- **Features**: Total sales amount, transaction frequency, average transaction value, purchase patterns
- **Segments**: Identifies distinct customer groups (e.g., high-value, medium-value, low-value customers)

### 2. **Sales Data Analysis**
- **Data Sources**: Sales transactions from January, February, and March 2014
- **Customer Data**: Customer status information (gold, silver, bronze tiers)
- **Integration**: Merges sales data with customer information for comprehensive analysis

### 3. **Market Basket Analysis**
- **Product Recommendations**: Uses Apriori algorithm for association rule mining
- **Cross-selling**: Identifies which products are frequently bought together
- **Business Value**: Helps with inventory planning and marketing strategies

## Files in This Project

- **`main.ipynb`**: Main analysis notebook with customer segmentation and clustering
- **`basket_analysis.ipynb`**: Market basket analysis and product recommendation
- **`model.ipynb`**: Additional modeling approaches
- **`dataset/`**: Contains the sales and customer data CSV files
- **`.gitignore`**: Excludes virtual environment and cache files

## Key Features

### Customer Segmentation
- **RFM Analysis**: Recency, Frequency, Monetary value analysis
- **K-Means Clustering**: Automated customer grouping based on behavior patterns
- **Visualization**: Interactive charts and plots for segment analysis

### Market Basket Analysis
- **Association Rules**: Identifies product relationships and dependencies
- **Support & Confidence**: Statistical measures for rule strength
- **Recommendations**: Suggests products to customers based on purchase history

## Business Applications

1. **Customer Retention**: Identify at-risk customers and high-value segments
2. **Marketing Strategy**: Target marketing campaigns based on customer segments
3. **Inventory Management**: Optimize stock levels based on product associations
4. **Cross-selling**: Recommend complementary products to increase sales
5. **Pricing Strategy**: Adjust pricing based on customer segment sensitivity

## Technical Details

- **Language**: Python
- **Libraries**: pandas, numpy, matplotlib, seaborn, scikit-learn, mlxtend
- **Algorithms**: K-Means clustering, Apriori association rules
- **Data Processing**: Data cleaning, feature engineering, aggregation

## Getting Started

1. Clone this repository
2. Install required packages: `pip install -r requirements.txt`
3. Open the Jupyter notebooks to explore the analysis
4. Run cells sequentially to reproduce the results

## Results

The analysis provides:
- Customer segments with distinct purchasing behaviors
- Product association rules for cross-selling opportunities
- Visual insights into customer distribution and sales patterns
- Actionable recommendations for business strategy

## Contributing

Feel free to contribute by:
- Adding new analysis methods
- Improving visualizations
- Enhancing the documentation
- Adding new datasets or features 