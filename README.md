# Linear regression Code challenge (Maji Ndogo Crop Yield Prediction)

## Project Overview
This project delves into the factors influencing standardized crop yields in Maji Ndogo, utilizing a dataset derived from extensive agricultural surveys. The primary goal is to understand the relationships between environmental and farm management features and crop yield, specifically focusing on linear regression techniques.

## Dataset Description
The dataset includes various features such as geographic characteristics (Elevation, Latitude, Longitude, Location, Slope), weather features (Rainfall, Min/Max/Ave_temperatures_C), soil and crop features (Soil_fertility, Soil_type, pH), and farm management features (Pollution_level, Plot_size, Chosen_crop). The target variable is `Standard_yield`, which is the standardized yield normalized per crop.

## Analysis Objectives
1. **Visualise Relationships**: Explore the linear relationships between `Standard_yield` and potential predictor variables like `Ave_temps` and `Pollution_level` using scatter plots.
2. **Quantify Correlation**: Calculate Pearson correlation coefficients to measure the strength and direction of linear relationships.
3. **Simple Linear Regression**: Build and evaluate simple linear regression models to predict `Standard_yield` based on single predictors.
4. **Model Evaluation**: Assess model performance using metrics such as R-squared, Mean Absolute Error (MAE), Mean Squared Error (MSE), and Root Mean Squared Error (RMSE).
5. **Train-Test Split**: Implement train-test splitting to evaluate model generalization on unseen data.
6. **Residual Analysis**: Perform residual analysis (histograms and scatter plots of residuals) to diagnose model fit and verify linear regression assumptions.

## Key Findings
- **Average Temperature vs. Standard Yield**: Initial scatter plot and Pearson correlation coefficient (approximately 0.007) suggest a negligible linear relationship between average temperature and standard yield.
- **Pollution Level vs. Standard Yield**: A scatter plot indicates a weak negative linear trend between `Pollution_level` and `Standard_yield`. The Pearson correlation coefficient of approximately -0.286 confirms this weak inverse relationship.
- **Linear Regression Model for Pollution**: A simple linear regression model using `Pollution_level` as a predictor explains only about 8% of the variance in `Standard_yield` (R-squared ≈ 0.08).
- **Model Generalization**: Evaluation on a test set showed similar, slightly worse, performance metrics, reinforcing that `Pollution_level` alone is not a strong linear predictor for `Standard_yield`.
- **Residual Analysis**: Residual plots and statistics indicate that while the model is unbiased (mean residual close to zero), the high standard deviation of residuals suggests significant variability in prediction errors, and further analysis would be needed to ensure all assumptions of linear regression are met and to improve model accuracy.

## How to Run the Notebook
1. Ensure `data_ingestion.py` and `field_data_processor.py` are in the same directory as the notebook.
2. Execute the cells sequentially. The notebook uses `pandas`, `numpy`, `matplotlib`, `scipy`, and `sklearn`.
