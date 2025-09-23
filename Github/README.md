# Video Game Sales Analysis 🎮

## Project Overview

This project explores **global video game sales data** to uncover trends
by **platform, genre, publisher, and region**. Using Python for
exploratory data analysis (EDA) and visualization, the goal is to
identify factors that drive sales performance and highlight industry
patterns.

------------------------------------------------------------------------

## Dataset

-   **Source**: Video Game Sales dataset (commonly used in Kaggle &
    analytics projects)\
-   **Records**: \~16,000+ video games\
-   **Features**:
    -   `Name` -- Game title\
    -   `Platform` -- Console/platform (e.g., PS4, Xbox, PC)\
    -   `Year` -- Release year\
    -   `Genre` -- Game category (e.g., Action, Sports, RPG)\
    -   `Publisher` -- Publishing company\
    -   `Global_Sales` -- Worldwide sales (in millions)\
    -   Regional sales: `NA_Sales`, `EU_Sales`, `JP_Sales`,
        `Other_Sales`

------------------------------------------------------------------------

## Methods

-   **Data Cleaning**: Handled missing values, standardized year and
    genre formats.\
-   **Exploratory Data Analysis (EDA)**:
    -   Sales trends by platform and genre\
    -   Regional preferences and differences\
    -   Top publishers and blockbuster titles\
-   **Visualization**: Created bar charts, scatterplots, and heatmaps
    using `matplotlib` and `seaborn`.

------------------------------------------------------------------------

## Key Results & Insights

-   **Top Platforms**: PlayStation and Nintendo systems dominate overall
    sales.\
-   **Popular Genres**: Action and Sports lead globally, but regional
    preferences vary (e.g., RPGs in Japan).\
-   **Publisher Influence**: Nintendo consistently ranks among the
    highest-selling publishers.\
-   **Sales Trends**: Peak sales years align with major console
    generations (mid-2000s).

------------------------------------------------------------------------

## Future Work

-   Apply **predictive modeling** (e.g., regression, random forest) to
    forecast future game sales.\
-   Expand analysis with **player behavior datasets** (Steam reviews,
    Twitch data).\
-   Use **clustering** to segment games by performance patterns.

------------------------------------------------------------------------

## Tech Stack

-   **Language**: Python\
-   **Libraries**: pandas, numpy, matplotlib, seaborn, jupyter

------------------------------------------------------------------------

## Repository Structure

    video-game-sales-analysis/
    │── Analysis.ipynb       # Jupyter Notebook (main project)
    │── README.md            # Project documentation
    │── data/ (optional)     # Dataset if shareable
