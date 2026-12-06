#MMM Electric Vehicle Energy Consumption Prediction Using Machine Learning

## Project Overview

This project develops a machine learning approach to predict the energy consumption of an electric vehicle (EV) trip using information available before the journey begins.

The objective is to estimate the energy required for a planned trip using trip-related information, helping explore how machine learning can support EV energy planning.

A key focus of this project is evaluating model performance on **unseen vehicles**, rather than relying only on a random train-test split.

## Dataset

The project uses the **Electric Vehicle Trip Energy Consumption** dataset.

- **Total records:** 10,151
- **Total columns:** 13
- **Unique vehicles:** 50
- **Target variable:** Trip energy consumption (kWh)

### Selected Features

The prediction uses information available before a trip:

- Trip Distance
- Time of Day
- Day of Week

Post-trip measurements, such as actual speed, current, voltage, battery temperature and trip duration, were excluded to avoid using information that would not be available when making a pre-trip prediction.

Vehicle ID was used for group-based data splitting and evaluation, not as a prediction feature.

## Methodology

The project follows these main steps:

1. **Data Preparation:** Loaded and inspected the dataset, checked its structure and prepared the relevant features.
2. **Feature Selection:** Selected pre-trip information to predict energy consumption.
3. **Model Development:** Trained and compared three regression models.
4. **Cross-Validation:** Applied five-fold Group Cross-Validation to evaluate model performance across vehicle groups.
5. **Unseen-Vehicle Evaluation:** Used a vehicle-grouped holdout test set to assess performance on vehicles not included in training.
6. **Model Evaluation:** Compared predictions using R², Mean Absolute Error (MAE) and Root Mean Squared Error (RMSE).

## Results

**Linear Regression** achieved the best overall performance in the evaluated models.

### Unseen-Vehicle Test Performance

| Evaluation Metric | Result |
|---|---:|
| R² Score | 0.837 |
| MAE | 0.824 kWh |
| RMSE | 1.217 kWh |

### Five-Fold Group Cross-Validation

| Evaluation Metric | Result |
|---|---:|
| R² Score | 0.847 |
| MAE | 0.732 kWh |
| RMSE | 1.078 kWh |

The results indicate that the selected model captured useful relationships between the available pre-trip features and energy consumption. The group-based evaluation provides a more meaningful assessment of performance on vehicles excluded from model training.

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## How to Run

1. Clone or download this repository.
2. Open the project notebook in Jupyter Notebook or Google Colab.
3. Make sure the dataset file is available in the location specified in the notebook.
4. Install the required Python libraries if they are not already installed.
5. Run the notebook cells in sequence to reproduce the analysis and model evaluation.

## Project Limitations

- The model's performance depends on the available dataset and selected features.
- Evaluation on unseen vehicles does not guarantee the same performance across every EV model, driving condition or geographical region.
- The model is an experimental machine learning project and has not been validated for real-world vehicle energy management or production use.

## Future Improvements

- Explore additional pre-trip features that may improve prediction performance.
- Evaluate the model on independent datasets from different EV types.
- Add actual-versus-predicted and residual visualizations.
- Save the trained model for future inference.
- Develop a simple interface for estimating energy consumption before a trip.

## Author

**Jannatul Ferdous Lima**

- GitHub: [JannatLima](https://github.com/JannatLima)
- Project Repository: [EV Trip Energy Consumption](https://github.com/JannatLima/EV-Trip-Energy-Consumption)

---

*This project was developed as a machine learning study focused on pre-trip electric vehicle energy consumption prediction and vehicle-independent model evaluation.*
