**Executive Summary**

David Wang, Jorya Yi

This project focuses on collecting and analyzing data from **skiing products (skis only)** to explore relationships between **price, brand, type, and other key attributes**. As two students from Vancouver,Canada, where skiing is an integral part of local culture and lifestyle, we wanted to work with data that reflected something that both of us personally enjoy.

We began by attempting to scrape data directly from **online ski retailers** using **Selenium** and **BeautifulSoup**. However, we quickly ran into obstacles, as many modern e-commerce sites rely heavily on JavaScript rendering, which made it difficult to efficiently collect complete and accurate data. To overcome this, we switched to **SerpAPI**, which has an API for **Google Shopping**. This allowed us to scale our data collection process much more effectively.

Using SerpAPI, we were able to build a **large dataset of over 1,000 rows and 12 columns**, covering key information such as product title, price, brand, retailer, length, number of reviews, and customer rating. While SerpAPI performed well overall, one major challenge was its limited ability to scrape **merchant description data**, which affected the completeness of certain columns — particularly *ski category*, *terrain*, and *bindings*. We explored ways to supplement this data by parsing product pages ourselves, but this proved too inefficient at scale.

Despite these challenges, our final dataset was rich enough to support meaningful analysis. We created **visualizations and comparative analyses** exploring how ski prices vary by brand, reviews, price, and other factors. The end result is interpretable visualizations that highlight market, consumer, and industry trends in ski products.

