# **🏠 Global Airbnb Performance Dashboard**

An interactive **Power BI dashboard** that analyses Airbnb **listings, hosts, prices, and guest ratings** across **10 major cities worldwide**. It tells the story of Airbnb's growth lifecycle, shows which cities dominate the market, and compares guest satisfaction at both the **overall** and **detailed** level.

![Dashboard Overview](Page%201%20%28%20Overview%29.png)

---

## **📑 Table of Contents**

- [**Project Overview**](#-project-overview)
- [**Business Objectives**](#-business-objectives)
- [**Dataset**](#-dataset)
- [**Data Model**](#-data-model)
- [**Dashboard Pages**](#-dashboard-pages)
- [**Key Insights**](#-key-insights)
- [**Measures Created**](#-measures-created)
- [**Tools & Technologies**](#-tools--technologies)
- [**Repository Structure**](#-repository-structure)
- [**How to Use**](#-how-to-use)
- [**Future Improvements**](#-future-improvements)
- [**Author**](#-author)

---

## **📌 Project Overview**

Airbnb operates in hundreds of cities, but market size, pricing, and guest satisfaction vary widely from place to place. This project turns raw listing and review data into a clear, interactive report that answers:

- **How** has Airbnb grown over time, and what phases did it go through?
- **Which** cities hold the largest share of listings and reviews?
- **How** do prices differ by room type?
- **How satisfied** are guests, and which aspects of the stay (accuracy, cleanliness, communication, location, value) drive ratings in each city?

---

## **🎯 Business Objectives**

1. **Summarise the scale** of the platform with headline KPIs.
2. **Visualise the lifecycle** of new listings (Introduction → Growth → Maturity → Decline → Reinvent → COVID-19).
3. **Measure market concentration** by city using a Pareto-style analysis (cumulative %).
4. **Compare Superhost vs. non-Superhost** listings per city.
5. **Benchmark average and detailed guest ratings** across cities.

---

## **📂 Dataset**

| **Item** | **Details** |
|------|---------|
| **Source** | [Maven Analytics – Airbnb Listings & Reviews](https://mavenanalytics.io/data-playground/airbnb-listings-reviews) |
| **Tables** | `Listings`, `Reviews` |
| **Coverage** | 10 cities worldwide |
| **Volume** | **279,712** listings · **182,024** hosts · **144** property types · **5,373K** reviews |

### **Key Columns**

**Listings table:** `listing_id`, `name`, `host_id`, `host_since`, `host_location`, `host_response_time`, `host_response_rate`, `host_acceptance_rate`, `host_is_superhost`, `host_has_profile_pic`, `host_identity_verified`, `host_total_listings_count`, `neighbourhood`, `district`, `city`, `latitude`, `longitude`, `property_type`, `room_type`, `accommodates`, `bedrooms`, `amenities`, `price`, `minimum_nights`, `maximum_nights`, `instant_bookable`, `review_scores_rating`, `review_scores_accuracy`, `review_scores_cleanliness`, `review_scores_checkin`, `review_scores_communication`, `review_scores_location`, `review_scores_value`

**Reviews table:** `listing_id`, `review_id`, `reviewer_id`, `date`

---

## **🧩 Data Model**

The model has **two tables** connected through `listing_id`:

```
Listings (1) ────────────< Reviews (many)
 listing_id                  listing_id
```

- **Listings** – one row per listing with host, location, pricing, and review-score attributes.
- **Reviews** – one row per review, used for review counts and time analysis.
- **All DAX measures** are stored in the `Listings` table.

---

## **📊 Dashboard Pages**

### **Page 1 – Overview**

Headline **KPI cards** (Listings, Cities, Hosts, Property Types, Reviews) and a **New Listings** area chart split by room type (Listings, Private Room, Hotel Room, Shared Room, Entire place). The chart is divided into lifecycle phases: **Introduction, Growth, Maturity, Decline, Re-invent, and Covid-19**.

![Page 1 – Overview](Page%201%20%28%20Overview%29.png)

---

### **Page 2 – Market Share & Ratings (Overall)**

- **Market Share by City** – a Pareto chart of listings split into Superhost and non-Superhost, with a cumulative % line.
- **Average Price by Room Type** – Hotel room, Entire place, Shared room, Private room.
- **Ratings (Overall)** – average rating per city, shown as a ranked bar chart.

![Page 2 – Ratings (Overall)](Page%202%20%28%20Ratings%20%29%20with%20overall%20chart.png)

---

### **Page 2 – Market Share & Ratings (Detailed)**

Toggling to the detailed view replaces the overall chart with a **heatmap matrix** of **Accuracy, Cleanliness, Communication, Location, and Value** ratings per city, so strengths and weaknesses are easy to spot.

![Page 2 – Ratings (Detailed)](Page%202%20%28%20Ratings%20with%20Detailed%20Chart%20%29.png)

> **Note:** The **Overall Rating ⭐** and **Detailed Ratings 🔍** buttons on the left switch between the two views using bookmarks.

---

## **💡 Key Insights**

### **📈 Growth Lifecycle**

- New listings peaked around **2015**, the highest point in Airbnb's growth.
- **2016–2017** saw a slowdown, partly due to tighter local regulations.
- Airbnb became **profitable in the second half of 2016**, and **2017** was its first full year generating income.
- Growth resumed from **2018**, then was cut short in **2019–2020** by the **COVID-19 pandemic**.

### **🌍 Market Concentration**

- **Paris, New York, and Sydney** together account for roughly **48% of all listings** and about **48% of total reviews**.
- **Paris** has the most listings (**23.1%** of the total) and the most reviews.
- The **top 5 cities** (Paris, New York, Sydney, Rome, Rio de Janeiro) cover about **68%** of listings.
- A possible driver for Paris is price: **hotel rooms there cost roughly twice as much** as Airbnb stays.

### **💰 Pricing by Room Type**

| **Room Type** | **Average Price** |
|-----------|---------------|
| **Hotel room** | $800 |
| **Entire place** | $673 |
| **Shared room** | $580 |
| **Private room** | $462 |

### **⭐ Guest Satisfaction**

- **Mexico City (94.8)**, **Rio de Janeiro (94.6)**, and **Cape Town (94.4)** lead on average rating.
- **Hong Kong (89.7)** and **Istanbul (91.1)** rank lowest.
- **Mexico City** scores consistently high across all detailed categories (Accuracy 9.7, Cleanliness 9.6, Communication 9.8, Location 9.8, Value 9.6).
- **Hong Kong** has the lowest Cleanliness (9.0) and Value (9.0) scores, which helps explain its overall rank.

---

## **🧮 Measures Created**

The following **DAX measures** were built in the `Listings` table:

| **Category** | **Measures** |
|----------|----------|
| **Volume** | `Total Listings`, `Cumulative Listings`, `Cumulative %`, `City Rank` |
| **Host Segmentation** | `Superhost Listings`, `No Superhost Listings` |
| **Room Type Counts** | `Entire place`, `Private Room`, `Shared Room`, `Hotel Room` |
| **Pricing** | `Avg Price` |
| **Ratings** | `Avg Rating`, `Accuracy`, `Cleanliness`, `Communication`, `Location`, `Value` |

**Other model features:** a date hierarchy on `host_since` and on the `Reviews[date]` column for time analysis.

---

## **🛠 Tools & Technologies**

- **Power BI Desktop** – data modelling, DAX, and visualisation
- **DAX** – calculated measures
- **Power Query** – data cleaning and transformation
- **Maven Analytics** – data source

**Techniques used:** Pareto analysis, conditional-format heatmaps, bookmarks and buttons for navigation, custom lifecycle annotations.

---

## **📁 Repository Structure**

```
├── README.md
├── Airbnb_Dashboard.pbix                           # Power BI report file
├── data/                                           # Dataset files (or link to the source)
├── Page 1 ( Overview).png
├── Page 2 ( Ratings ) with overall chart.png
└── Page 2 ( Ratings with Detailed Chart ).png
```

> Rename the files and folders above to match your actual repo.

---


## **🔮 Future Improvements**

- Add a **map view** using `latitude` and `longitude` to show listing density.
- Add **host analysis** (response rate, acceptance rate, identity verification vs. rating).
- Add **seasonality** analysis using review dates.
- Add **price-vs-rating** and **property type** breakdowns.
- **Publish** to the Power BI Service and embed a live link.

---

## **👤 Author**

**Aditya Bhosale**

---

## **🙏 Acknowledgements**

- Dataset provided by [**Maven Analytics**](https://mavenanalytics.io/data-playground/airbnb-listings-reviews).
- Airbnb is a trademark of Airbnb, Inc. This project is for **educational and portfolio purposes only** and is not affiliated with Airbnb.

---

⭐ **If you found this project useful, consider giving the repo a star!**
