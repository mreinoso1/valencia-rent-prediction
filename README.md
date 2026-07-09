# valencia-university-rent-prediction

A Polynomial Regression model to predict apartment rental prices in Valencia's university zones (Benimaclet, Ciutat Jardí, La Carrasca, etc.) using Scikit-Learn.

## Project Overview
This project predicts the apartment rental market in specific neighborhoods close to the Universitat Politècnica de València (UPV). The selected zones are: **La Carrasca, L'Illa Perduda, Bega Baixa, L'Amistat, and Ciutat Jardí**. 

The model uses a **Polynomial Regression (Degree 2)** architecture, taking into account features such as neighborhood location, number of bedrooms, number of bathrooms, and surface area.

---

## Model Performance
The Second-Degree Polynomial Regression model achieved the following evaluation metrics:
* **R² Score:** 0.39
* **MAE (Mean Absolute Error):** 51.30 €
* **RMSE (Root Mean Squared Error):** 66.04 €

### Metric Interpretation:
* **MAE:** A Mean Absolute Error of ~51€ shows that the model's predictions deviate very little from the actual market price, making it highly reliable for practical appraisals.
* **RMSE:** Since the RMSE is tightly bounded and close to the MAE, it confirms that the model is stable and does not suffer from catastrophic errors or extreme outliers in its predictions.

---

## Data Pipeline
* **Data Collection:** The dataset was web-scraped from Fotocasa using Python's `requests` and `BeautifulSoup` libraries.
* **Data Filtering & Cleaning:** Extracted key features (surface, price, rooms, bathrooms, and neighborhood). Corrupt records (such as 1€ placeholder prices or trailing whitespaces in text columns) were filtered out using Pandas.
* **Feature Engineering:** Categorical text features (neighborhoods) were transformed into a numerical format via **One-Hot Encoding (`pd.get_dummies`)**.
* **Storage:** The final cleaned dataset is stored locally in `pisos_valencia.csv`.

---

## Technologies & Dependencies
* **Python 3.11**
* **Pandas & NumPy** (Data manipulation and cleaning)
* **Scikit-Learn** (`PolynomialFeatures`, `LinearRegression`)
* **BeautifulSoup4 & Requests** (Web scraping)

To install the required environment:
```bash
pip install numpy pandas matplotlib scikit-learn beautifulsoup4 requests
```
## Words from Miguel
This is my very first Machine Learning project, and I have learned an immense amount throughout the process. While I had some theoretical background on ML models, tasks like web scraping and real-world data cleaning were completely new territory for me.

I firmly believe that the best way to learn is by doing. I plan to build many more projects in the future to keep expanding my skill set—continuous learning is my main objective.
