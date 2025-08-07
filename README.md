<h1> 📄 House Price Predictor System</h1>

## Overview
- The House Price Predictor System is a machine learning project designed to predict house prices based on various features. This system utilizes advanced algorithms to analyze historical data and provide accurate price predictions for real estate properties.

## Table of Contents
- Features
- Installation
- Usage
- Data
- Contributing
- License

## 🚀 Features
- Predicts house prices based on input features.
- Utilizes machine learning algorithms for accurate predictions.
- Easy to use with a simple interface.
- Supports data analysis and visualization.

## 📦 Installation
- To set up the project locally, follow these steps:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Deepanshu8560/House-Price-predictor-System.git
2. **Navigate to the project directory:**
   ```bash
   cd House-Price-predictor-System
3. **Install the required dependencies:**
   ```bash
   pip install -r requirements.txt
4. **Install Zenml** using link https://docs.zenml.io/getting-started/installation
5. If you are running the run_deployment.py script, you will also need to install some integrations using ZenML:
   ```bash
   zenml integration install mlflow -y
6. The project can only be executed with a ZenML stack that has an MLflow experiment tracker and model deployer as a component. Configuring a new stack with the two components are as follows:
   ```bash
   zenml integration install mlflow -y
   zenml experiment-tracker register mlflow_tracker --flavor=mlflow
   zenml model-deployer register mlflow --flavor=mlflow
   zenml stack register local-mlflow-stack -a default -o default -d mlflow -e mlflow_tracker --set




## 🛠️ Usage
- To run the prediction model, execute the following command:
  ```bash
  python run_pipeline.py

- To run the deployment model, execute the following command:
  ```bash
  python run_deployment.py
  
  
- You can also use the sample prediction script to test the model:

  ```bash
  python sample_predict.py

  
## 📊 Data
- The project uses a dataset that includes various features related to house prices. Ensure that the data is properly formatted and preprocessed before running the model.

## 🤝 Contributing
- Contributions are welcome! If you would like to contribute to this project, please follow these steps:
  - Fork the repository.
  - Create a new branch (git checkout -b feature-branch).
  - Make your changes and commit them (git commit -m 'Add new feature').
  - Push to the branch (git push origin feature-branch).
  - Create a pull request.
