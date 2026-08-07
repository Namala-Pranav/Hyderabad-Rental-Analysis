# Price and Availability Analysis of Rental Properties in Hyderabad

## Project Overview - 

This project aims to analyze the rental property market in Hyderabad by scraping data from housing.com. The analysis covers key factors influencing rental prices, such as location, property size (Area), number of rooms (BHK), and furnishing status. The entire pipeline includes web scraping, data cleaning, exploratory data analysis (EDA), and visualization.

## Data Source

-   **Website:** `housing.com`
-   **URL:** `https://housing.com/rent/flats-for-rent-in-hyderabad-telangana-P679xe73u28050522`
-   **Note:** The scraping was performed responsibly with delays between requests to avoid overloading the server.

## Project Structure - 

-   `web_scraping_main.ipynb`: The Python script used to scrape rental listings from 100 pages of the website.
-   `Hyderabad_Rental_Analysis.ipynb`: A Jupyter Notebook containing the data cleaning, exploratory data analysis (EDA), and visualizations.
-   `hyderabad_flats.csv`: The raw, un-cleaned data as scraped from the website.
-   `flats_rents_cleaned.csv`: The final, cleaned dataset ready for analysis.
-   `requirements.txt`: A file listing the Python libraries needed to run the project.
-   `README.md`: This file.

## How to Run This Project

1.  **Clone the repository:**
    ```
    git clone <your-repo-link>
    cd <your-repo-folder>
    ```

2.  **Install dependencies:**
    ```
    pip install -r requirements.txt
    ```

3.  **Execute the notebooks in order:**
    1.  Run `web_scraping_main.ipynb` to collect the latest data (optional, as the raw CSV is provided).
    2.  Run `Hyderabad_Rental_Analysis.ipynb` to perform the cleaning and see the analysis. This notebook will load `hyderabad_flats.csv` and save the cleaned data to `flats_rents_cleaned.csv`.

## Key Findings

*   **Price Distribution:** The distribution of rental prices is heavily right-skewed, with the vast majority of properties priced under ₹1,00,000 per month.
*   **Most Expensive Locations:** The analysis reveals that locations like the Financial District, Gachibowli, and Kokapet command the highest average rental prices.
*   **Correlation:** Property `Area` has the strongest positive correlation with `Price` (0.71), indicating that larger properties are significantly more expensive. `BHK` also shows a moderate positive correlation (0.46) with price.
*   **Furnishing:** The majority of available properties are `Semi furnished`, offering a balance between amenities and cost for renters.

## Future Improvements

-   Perform sentiment analysis on property descriptions or amenities to uncover hidden value drivers.
-   Build a predictive model (e.g., linear regression, gradient boosting) to estimate rental prices based on the available features.
-   Analyze the amenities data more deeply to find which specific amenities (like 'Pool', 'Gym', 'Parking') are most correlated with higher prices.

