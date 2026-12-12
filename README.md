# Beyond the Price Tag
## Skincare Satisfaction Across Sephora and Amazon

**Boston University | Questrom School of Business**  
**BA777 – Business Analytics Toolbox | Fall 2026**  
**Cohort B | Team 04**

---

## Project Overview

Does paying more for skincare actually lead to higher customer satisfaction?

This project explores the relationship between skincare product pricing, customer ratings, recommendation rates, and consumer satisfaction across Sephora and Amazon.

Using over 1.7 million customer reviews across both platforms, we investigated whether premium skincare products consistently outperform affordable alternatives and identified opportunities for Sephora to improve its product promotion and merchandising strategies.

The analysis combines data engineering, SQL, Python, cloud computing, and interactive data visualization to translate customer feedback into actionable business recommendations.

---

## Live Project

| Resource | Link |
|----------|------|
| Interactive Website | [Beyond the Price Tag](https://beyond-the-price-tag.vercel.app/) |
| Tableau Dashboard | [Sephora Skincare Pulse](https://public.tableau.com/app/profile/dylan.rubinstein/viz/B04-Sephora-Skincare-Pulse/Pulse) |
| Final Project Report | [View Jupyter Notebook](./B04-Beyond-The-Price-Tag.ipynb) |

---

## Business Problem

Consumers often associate higher prices with better product quality. However, premium pricing does not necessarily translate into greater customer satisfaction.

Our project aims to help Sephora make more informed merchandising decisions by answering the following questions:

- Do expensive skincare products receive higher customer ratings?
- Which skincare categories justify premium pricing?
- Can affordable products outperform premium alternatives?
- How consistent are customer satisfaction levels across Sephora and Amazon?
- Which products should Sephora prioritize for promotional campaigns?

---

## Dataset Overview

### Sephora Products and Skincare Reviews

| Attribute | Details |
|-----------|---------|
| Source | Kaggle |
| Customer Reviews | 1,094,411 |
| Product Catalog | 8,494 products |
| Review Period | 2008–2023 |
| File Format | CSV |
| Dataset Size | 528.95 MB (uncompressed) |

[Access Sephora Dataset](https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews)

### Amazon Beauty Reviews

| Attribute | Details |
|-----------|---------|
| Source | McAuley Lab, UC San Diego |
| Customer Reviews After Cleaning | 694,252 |
| Category | All Beauty |
| File Format | JSONL |
| Dataset Size | 539.60 MB (uncompressed) |

[Access Amazon Reviews 2023 Dataset](https://amazon-reviews-2023.github.io/)

---

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Data processing and statistical analysis |
| SQL | Data extraction, transformation and aggregation |
| Google BigQuery | Cloud-based data warehousing and analytics |
| Google Cloud Storage | Data storage and ingestion |
| Google Colab | Collaborative notebook development |
| Tableau | Interactive dashboards and visualization |
| GitHub | Project documentation and version control |
| Vercel | Website deployment |

---

## Methodology

### 1. Data Collection

Collected product information, customer reviews, ratings, pricing, and recommendation data from Sephora and Amazon.

### 2. Data Engineering

- Loaded raw datasets into Google BigQuery.
- Preserved original data through separate raw and cleaned tables.
- Integrated product information with customer reviews.
- Used Google Cloud Storage for Amazon data ingestion.

### 3. Data Cleaning and Preparation

- Addressed missing and inconsistent values.
- Standardized product and brand information.
- Created price-based product segments.
- Examined shared customer reviews.
- Applied minimum review thresholds to improve reliability.

### 4. Exploratory Data Analysis

- Price versus customer rating analysis.
- Category-level satisfaction analysis.
- Customer recommendation analysis.
- Premium versus affordable product comparisons.
- Cross-platform brand performance analysis.

### 5. Data Visualization

Developed interactive Tableau dashboards and a dedicated website to allow users to explore product performance, pricing trends, and customer satisfaction without requiring SQL knowledge.

---

## Key Findings

### 1. Higher Prices Do Not Guarantee Higher Satisfaction

The correlation between product price and customer ratings was only **0.09** across 1,589 products.

This indicates a very weak positive relationship between price and customer satisfaction.

### 2. Premium Products Perform Better in Selected Categories

Only three of the eight selected skincare categories consistently demonstrated stronger performance among premium products:

- Eye Care
- Cleansers
- Treatments

Premium sunscreen products received lower ratings than their affordable counterparts.

### 3. Affordable Products Can Deliver Exceptional Results

We identified **322 proven performers**, including **32 products priced below $25**.

Twelve of these affordable products belonged to Sephora Collection, highlighting an opportunity to promote Sephora's private-label offerings.

### 4. Customer Satisfaction Varies Across Platforms

The correlation between Sephora and Amazon brand ratings was only **0.11**.

This suggests that customer preferences and satisfaction can vary significantly across retail platforms.

### 5. Selected High-Performing Affordable Products

| Product | Price | Average Rating | Recommendation Rate |
|---------|-------|----------------|---------------------|
| Shiseido Facial Cotton | $13 | 4.83/5 | 95.3% |
| Sephora Collection Peel Mask | $18 | 4.81/5 | 97.5% |

*Prices reflect the March 2023 product catalog.*

---

## Performance Evaluation Criteria

A product was classified as a **Proven Performer** when it satisfied all of the following conditions:

- At least 100 customer reviews.
- Average customer rating of 4.5 stars or higher.
- Recommendation rate of at least 90%.
- At least 30 customer recommendation responses.

For premium product comparisons, we evaluated products priced below $25 against products priced at $60 or above.

A category qualified as demonstrating stronger premium performance when premium products achieved both:

- At least 0.10 additional stars in average ratings.
- At least 3 percentage points higher recommendation rates.

---

## Business Recommendations

### 1. Promote Proven Performers

Prioritize products with consistently high customer satisfaction and strong recommendation rates.

### 2. Introduce a Value Pick Badge

Highlight affordable, high-performing products to improve product discovery and communicate value to customers.

### 3. Adopt Category-Specific Premium Strategies

Test premium product placement in Eye Care, Cleansers, and Treatments, where higher-priced products demonstrated stronger customer satisfaction.

### 4. Leverage Sephora's Customer Reviews

Use Sephora's own customer feedback as the primary source for merchandising decisions, given the weak correlation with Amazon brand ratings.

### 5. Strengthen Private-Label Product Visibility

Explore additional promotional opportunities for affordable Sephora Collection products that demonstrate exceptional customer satisfaction.

---

## Interactive Dashboard and Website

### Interactive Website

The project website allows users to explore:

- Product pricing and customer ratings.
- Category-specific price correlations.
- Affordable high-performing products.
- Premium products with disappointing ratings.
- Individual product performance.

[Explore the Interactive Website](https://beyond-the-price-tag.vercel.app/)

### Tableau Dashboard

The Tableau dashboard provides two primary analytical views:

**Page 1 – Category Health**

- Customer ratings by category.
- Historical satisfaction trends.
- Percentage of low-rated reviews.
- Interactive category filters.

**Page 2 – Premium Product Performance**

- Price-band comparisons.
- Premium versus affordable product performance.
- Shared-review sensitivity analysis.
- Distribution of proven performers by price.

[Explore the Tableau Dashboard](https://public.tableau.com/app/profile/dylan.rubinstein/viz/B04-Sephora-Skincare-Pulse/Pulse)

---

## Repository Contents

| File | Description |
|------|-------------|
| B04-Beyond-The-Price-Tag.ipynb | Complete final project report, code, SQL queries, analysis and findings |
| README.md | Project overview, documentation and business recommendations |

---

## How to Run the Project

1. Download or clone this repository.

2. Open `B04-Beyond-The-Price-Tag.ipynb` in Google Colab.

3. Configure access to Google Cloud Platform, BigQuery, and Cloud Storage.

4. Download the Sephora dataset from Kaggle and extract the CSV files.

5. Follow the notebook instructions to load the Sephora data into BigQuery.

6. Follow Section 5A to retrieve and load the Amazon Beauty datasets.

7. Update project IDs, storage bucket names and file paths according to your environment.

8. Execute the notebook cells sequentially to reproduce the analysis.

The original datasets are available through the source links provided above. Google Cloud usage may incur charges.

---

## Limitations

- Customer reviews are self-selected and may introduce selection bias.
- Sephora and Amazon do not share a common product identifier.
- Product-name matching produced only 20 candidate matches, limiting direct product-level comparisons.
- Cross-platform comparisons were therefore conducted at the brand level.
- Some skincare categories contained relatively few premium products.
- Product prices reflect historical data and may differ from current retail prices.
- Correlation does not establish causation.

---

## Team Members

| Name |
|------|
| Grace Wong |
| Pushan Parihar |
| Jenniffer Hierro Cruz |
| Dylan Rubinstein |
| Anna Zvanskaya |

---

## Academic Information

**University:** Boston University  
**School:** Questrom School of Business  
**Program:** Master of Science in Business Analytics (MSBA)  
**Course:** BA777 – Business Analytics Toolbox  
**Semester:** Fall 2026  
**Team:** B04  

---

## Acknowledgments

We would like to acknowledge the course instructional team at Boston University, the creators of the Sephora dataset on Kaggle, and the McAuley Lab at the University of California San Diego for providing the resources that supported this analysis.

This project was developed for academic and educational purposes. All datasets remain subject to their respective ownership and usage terms.

---

## Conclusion

Our analysis demonstrates that premium pricing is a weak indicator of customer satisfaction in the skincare industry. Several affordable products achieved exceptional ratings and recommendation rates, while premium products delivered stronger results in only a limited number of categories.

By incorporating customer feedback, category-level analysis, and product performance metrics into merchandising decisions, Sephora can better identify products that deliver genuine value to its customers.
