# CodeAlpha_CarPricePrediction

## Project Overview
This repository contains my third project for the CodeAlpha Data Science Internship. The objective of this project is to build a machine learning regression model to predict the selling price of used cars based on various features such as the car's age, present price, kilometers driven, fuel type, transmission, and the number of previous owners.

## Dataset Information
The dataset used (`car data.csv`) consists of 301 records with the following attributes:
- `Car_Name`: The name/model of the car
- `Year`: The year the car was bought
- `Selling_Price`: The price at which the car is being sold (Target Variable)
- `Present_Price`: The current ex-showroom price of the car
- `Kms_Driven`: The distance the car has traveled in kilometers
- `Fuel_Type`: Petrol / Diesel / CNG
- `Seller_Type`: Dealer / Individual
- `Transmission`: Manual / Automatic
- `Owner`: Number of previous owners

## Technologies Used
- **Python 3.x**
- **Pandas & Numpy** for data preprocessing
- **Matplotlib & Seaborn** for visual analysis
- **Scikit-learn** for modeling and evaluation
- **Jupyter Notebook**

## Installation Steps
1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/CodeAlpha_CarPricePrediction.git
   ```
2. Navigate to the project directory:
   ```bash
   cd CodeAlpha_CarPricePrediction
   ```
3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Open the Jupyter Notebook:
   ```bash
   jupyter notebook Car_Price_Prediction.ipynb
   ```

## Results & Evaluation
I tested three machine learning regression models:
1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor

The **Random Forest Regressor** outperformed the others, achieving the highest R² score and the lowest Mean Absolute Error (MAE). 

### Key Insights:
- The `Present_Price` of the car is the strongest predictor of the `Selling_Price`.
- The `Age` of the car (current year - Year of purchase) negatively impacts the price.
- Automatic transmission cars retain a higher resale value compared to manual cars.

## Screenshots
*(Add screenshots of your EDA pairplot and confusion matrix inside the `screenshots/` folder and link them here)*
- `screenshots/feature_importance.png`
- `screenshots/actual_vs_predicted.png`

## Future Scope
- Scrape real-time data from platforms like Cars24 or CarDekho to test the model against live current market prices.
- Deploy the Random Forest model via a Streamlit web application so users can easily input their car details and get an instant estimated selling price.

## Author
Ritesh Pawar  
Data Science Intern at CodeAlpha
