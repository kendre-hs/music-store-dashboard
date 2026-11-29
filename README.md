#🎵 Music Store Data Analysis Dashboard

🗄️ SQL Business Analytics Project

<img width="954" height="512" alt="image" src="https://github.com/user-attachments/assets/6c98b105-6746-4364-af8d-86ac13a74330" />


#🚀 Transforming Music Store Sales Data into Actionable Business Insights

👉 Try the Live Dashboard - https://music-store-dashboard.vercel.app/


#📌 Project Overview

This project presents an SQL-based business analytics case study built on the Music Store database, with an animated, interactive dashboard website.

Using MySQL, we answered 11 business questions across three difficulty levels (5 easy, 3 moderate, 3 advanced). The results are presented as charts, KPI cards and insights so business stakeholders can understand sales performance, customer behaviour, popular music and market opportunities.

The website follows a case-study flow:

Overview & Problem  →  Dashboard  →  Insights & Recommendations  →  Conclusion

Note: popularity in this project means tracks purchased (invoice lines), not streams or listening counts.

#🎯 Business Problem

A digital music store sells thousands of tracks to customers across many countries and records every purchase.

Without proper analysis, it is difficult to see which genres and artists sell best, which markets earn the most, and who the most valuable customers are.

This project solves that problem by converting raw transaction data into SQL-driven business insights and an interactive dashboard.

#🛠 Tech Stack
Tool	Purpose
🗄️ MySQL	Data analysis and business queries
🔗 SQL JOINs, CTEs, Window Functions	Multi-table analysis and rankings
🌐 HTML5, CSS3, JavaScript	Animated, interactive dashboard
📑 CSV files	Dataset (11 tables)
☁️ Vercel	Hosting
📊 Dashboard Highlights

✅ Total Revenue and Invoice Analysis

✅ Genre Popularity (by tracks purchased)

✅ Top Artists by Revenue

✅ Most Purchased Tracks

✅ Revenue by Country and City

✅ Top Customers by Spend

✅ Top Genre and Top Customer in Every Country

✅ Monthly Revenue Trend (2017 to 2020)

✅ One Chart per SQL Query, with the Query Code Included

✅ Animated Charts, Counters and Scroll Effects

#📈 Key Performance Indicators
KPI	Value
💰 Total Revenue	$4,709.43
🧾 Invoices	614
👥 Customers	59 (in 24 countries)
🎧 Tracks Purchased	4,757 units (1,806 of 3,503 tracks sold at least once)
💵 Average Spend per Customer	$79.82
🗂️ Dataset
Table	Rows	Table	Rows
customer	59	track	3,503
invoice	614	album	347
invoice_line	4,757	artist	275
playlist_track	8,715	genre	25
employee	9	playlist	18
media_type	5	Total	18,327

Orders span 2017-01-03 to 2020-12-30.

Main relationship chain: Customer → Invoice → Invoice Line → Track → Album → Artist, with Track also linked to Genre, Media Type and Playlist.

#📷 Dashboard Preview
Overview & Problem Statement
<img width="932" height="526" alt="image" src="https://github.com/user-attachments/assets/ddcff2f6-e87d-4d69-95ba-74a313a3c498" />

🌐 Interactive web version: your live link with animated charts, a country explorer and the SQL code behind every chart.

❓ Business Questions & Results
Level	Question	Result
Easy	Senior-most employee by job title	Mohan Madan, Senior General Manager (L7)
Easy	Countries with the most invoices	USA 131 · Canada 76 · Brazil 61
Easy	Top 3 invoice totals	$23.76 · $19.80 · $19.80
Easy	City with the highest revenue (festival city)	Prague, $273.24
Easy	Best customer	František Wichterlová, $144.54
Moderate	Rock listeners (email, name, genre)	59 of 59 customers
Moderate	Top 10 artists by Rock tracks	Led Zeppelin 114 · U2 112 · Deep Purple 92
Moderate	Tracks longer than the average length	494 tracks (average 393,599 ms)
Advanced	Customer spend on the top-selling artist	Queen; 43 buyers, top: Hugh O'Reilly $27.72
Advanced	Most popular genre in each country	Rock leads 23 of 24 countries (Argentina: Alternative & Punk)
Advanced	Top customer in each country	24 countries (see the Country explorer)


All queries are in sql/music_store_queries.sql.

📂 Repository Structure
Music-Store-Data-Analysis
│
├── index.html                      # Animated dashboard website
│
├── sql
│   └── music_store_queries.sql     # All 11 SQL queries
│
├── Dataset
│   └── *.csv                       # 11 Music Store tables
│
├── assets
│   ├── banner.svg                  # Animated README banner
│   └── *.png                       # Dashboard screenshots
│
├── Presentation
│   └── Music_Store_Data_Analysis.pptx
│
├── Documentation
│   └── Music_Store_Analysis-Questions.pdf
│
└── README.md


#📊 Business Insights
📍 Market Performance
The USA is the top country: 131 invoices and $1,040.49 (22% of revenue) from 13 customers.
Prague is the top city at $273.24 (5.8% of revenue), but from only 2 customers.

🎸 Genre & Artist Analysis
Rock accounts for 55% of tracks purchased and is the top genre in 23 of 24 countries.
Queen earns the most revenue ($190.08), narrowly ahead of Jimi Hendrix ($185.13).
Led Zeppelin has the most Rock tracks (114) but ranks 30th on revenue, so catalogue size is not sales.

👥 Customer Behaviour
The top 10 customers generate only 23.7% of revenue, so sales rest on the whole customer base.
The best customer, František Wichterlová, spent $144.54.

🎧 Track Analysis
"War Pigs" was bought 31 times, over twice any other track.
48% of the catalogue (1,697 of 3,503 tracks) was never purchased.

#📈 Sales Trend
Yearly revenue stays between $1,138.50 and $1,221.66 from 2017 to 2020: the business is flat, not growing.

✅ Business Recommendations
Lead with Rock, then adjacent genres: feature Rock and Metal in campaigns, and test Alternative & Punk in Argentina.
Invest in high-value customers and markets: pilot the festival in Prague and keep the USA as the volume market.
Turn purchase patterns into recommendations: promote top artists and each country's top genre to existing customers.
📌 Features

✔ Animated, Interactive Dashboard

✔ One Chart per SQL Query with Result and Code

✔ Country Explorer with Sorting

✔ Business Storytelling (Problem → Dashboard → Insights → Conclusion)

✔ Light / Dark Theme

✔ Responsive Design

#🎯 Learning Outcomes

Through this project we learned:

Writing multi-table SQL queries with JOINs
Aggregations with GROUP BY, COUNT, SUM and AVG
Subqueries and CTEs
Window functions with RANK() and PARTITION BY
Turning query results into business insights
Dashboard design and data storytelling
Deploying a project with GitHub and Vercel

🚀 Future Improvements
Add sales forecasting
Customer segmentation
Genre and artist recommendation engine
Time-based analysis by month and season
Connect the dashboard to a live MySQL database

🚀 Run Locally
bash
git clone https://github.com/kendre-hs/Music-Store-Data-Analysis.git
cd Music-Store-Data-Analysis

# open index.html in your browser-https://music-store-dashboard.vercel.app/

👨‍💻 Authors

Hanumant and Kinjal

📧 Email: hkdeveloper2025@gmail.com

🔗 LinkedIn: https://www.linkedin.com/in/hanumant-kendre-60378628a/

💻 GitHub: https://github.com/kendre-hs



⭐ If you found this project useful, don't forget to Star the repository ⭐
