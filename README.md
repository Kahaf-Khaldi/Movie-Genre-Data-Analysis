# Movie-Genre-Data-Analysis

This project focuses on analyzing movies based on **genres, revenues, profits, and popularity trends** over time. The dataset contains movies with multiple genres, release years, revenue, vote scores, and other metadata.  

The main goal is to understand:  
- Which genres are most common?  
- Which genres earn the most profit?  
- How does revenue correlate with audience ratings (vote average)?  
- How have genre profits changed over the years?  

---

## Motivation  
Movies are not just entertainment — they are also big business. By analyzing the data, we can uncover:  
- Which genres dominate the industry.  
- Trends that shift with time (e.g., Action gaining more profit in recent years).  
- The relationship between movie ratings and financial success.  

This kind of analysis can help **production houses, analysts, or even curious movie fans** get insights into the film industry.  

---

## Technologies Used  
- **Python**  
- **Pandas** → Data cleaning, transformation, groupby, pivot tables  
- **Matplotlib** → Charts and custom plots  
- **Seaborn** → Advanced statistical visualizations  

---

## Dataset & Preprocessing  
- **Source:** Movie dataset (contains genres, revenue, budget, release year, vote average, etc.).  
- **Data Cleaning:**  
  - Removed missing values in the `genres` column.  
  - Converted string-based genres like `"Action|Adventure|Sci-Fi"` into **separate rows per genre**.  
- **New Features Created:**  
  - `profit` = `revenue - budget`  
  - `genres_split` column to analyze movies by individual genres.  

---

## Key Analysis Steps  

1. **Movies Per Genre**  
   - Counted number of movies in each genre.  
   - Created a **pie chart** showing distribution in %.  

2. **Average Values by Genre**  
   - Calculated mean profit, revenue, and vote average by genre.  
   - Compared performance across genres.  

3. **Votes vs Revenue**  
   - Plotted a **regression plot** (scatter + trendline) to explore correlation between `vote_average` and `revenue`.  

4. **Trends Across Years**  
   - Grouped by `release_year` and `genres_split`.  
   - Calculated average profit for each year-genre pair.  
   - Built a **pivot table** where:  
     - Rows = genres  
     - Columns = years  
     - Values = average profit  

5. **Visualizations**  
   - Pie Chart → % of movies per genre.  
   - Bar Plots → Comparing profit & revenue across genres.  
   - Regression Plot → Ratings vs revenue.  
   - Pivot Table / Heatmap → Profit trends by genre & year.  

---

## Example Visuals  

- **Movies Per Genre in % (Pie Chart)**  
  Helps identify which genres dominate the dataset.
  <img width="854" height="712" alt="image" src="https://github.com/user-attachments/assets/775466c8-2f83-4184-9259-39737ed55949" />
 

- **Votes vs Revenue (Regression Plot)**  
  Shows whether higher ratings mean higher revenue.
 <img width="852" height="578" alt="image" src="https://github.com/user-attachments/assets/11d6e1f0-7973-47e6-ae94-91d3213384d9" />

 

- **Profit Trends (Pivot/Heatmap)**  
  Reveals how genre profitability has evolved over years.  
<img width="1084" height="710" alt="image" src="https://github.com/user-attachments/assets/26b36643-c273-4866-8314-9ce990d2457d" />

---
