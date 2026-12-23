# 🛡️ Network Security Machine Learning Project

An end-to-end Machine Learning and MLOps project designed to analyze network traffic data and identify potential security threats using multiple machine learning algorithms.

The project implements a complete ML lifecycle, including data ingestion, data validation, data transformation, model training, model evaluation, experiment tracking, and deployment through a FastAPI application.

## 🚀 Key Features

- **Automated Data Ingestion:** Imports network security datasets from CSV files into MongoDB.
- **Data Validation:** Validates incoming data using a predefined schema.
- **Data Transformation:** Performs preprocessing and feature engineering for machine learning.
- **Model Training:** Trains and evaluates multiple classification algorithms.
- **Model Selection:** Selects the best-performing model based on evaluation metrics.
- **Experiment Tracking:** Integrates MLflow and DagsHub for tracking machine learning experiments.
- **Cloud Integration:** Supports AWS S3 for storing model artifacts.
- **REST API:** Exposes prediction and training functionality through FastAPI.
- **Docker Support:** Containerizes the application for consistent deployment.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python 3.10 |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Backend Framework | FastAPI |
| Database | MongoDB |
| Experiment Tracking | MLflow, DagsHub |
| Cloud Storage | AWS S3 |
| Containerization | Docker |
| Serialization | Pickle, Dill |
| Environment Management | Python-dotenv |
| Version Control | Git, GitHub |

## 🧠 Machine Learning Algorithms

The project trains and evaluates multiple classification algorithms:

- Random Forest Classifier
- Decision Tree Classifier
- Gradient Boosting Classifier
- Logistic Regression
- AdaBoost Classifier

The best-performing model is selected based on the model evaluation process and saved for subsequent predictions.

## 🏗️ Project Architecture

The application follows a modular architecture that separates data processing, model training, pipeline orchestration, and API deployment.

```text
Network-Security-Machine-Learning-Project/
│
├── Network_Data/
│   └── Network dataset
│
├── data_schema/
│   └── Schema configuration
│
├── network_security/
│   ├── components/
│   │   ├── data_ingestion.py
│   │   ├── data_validation.py
│   │   ├── data_transformation.py
│   │   └── model_trainer.py
│   │
│   ├── entity/
│   │   └── Configuration and artifact entities
│   │
│   ├── pipeline/
│   │   └── Pipeline orchestration
│   │
│   ├── utils/
│   │   └── Utility functions
│   │
│   ├── cloud/
│   │   └── AWS integration
│   │
│   ├── constants/
│   ├── exception/
│   └── logging/
│
├── final_model/
│   └── Trained model and preprocessor
│
├── prediction_output/
│
├── templates/
│   └── HTML templates
│
├── valid_data/
│
├── app.py
├── main.py
├── push_data.py
├── setup.py
├── requirements.txt
└── Dockerfile
```

## ⚙️ Project Workflow

The complete machine learning pipeline follows these steps:

1. **Data Collection:** Load network security data from CSV files.
2. **Data Ingestion:** Upload the dataset to MongoDB and retrieve it for processing.
3. **Data Validation:** Validate the dataset against the predefined schema.
4. **Data Transformation:** Handle preprocessing and feature engineering.
5. **Model Training:** Train multiple machine learning classification models.
6. **Model Evaluation:** Evaluate models and identify the best-performing model.
7. **Model Serialization:** Save the trained model and preprocessing objects.
8. **Experiment Tracking:** Track experiments using MLflow and DagsHub.
9. **Cloud Storage:** Store model artifacts in AWS S3 when configured.
10. **Deployment:** Serve predictions through a FastAPI application.

## 📦 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/SamarPSingh/networksecurity

cd Network-Security-Machine-Learning-Project
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

Alternatively, install the project in editable mode:

```bash
pip install -e .
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory.

```env
MONGO_URI=your_mongodb_connection_string

AWS_ACCESS_KEY_ID=your_aws_access_key

AWS_SECRET_ACCESS_KEY=your_aws_secret_key
```

Configure the credentials required by your environment. AWS configuration is optional if you are not using S3 storage.

**Important:** Never commit your `.env` file or expose database and cloud credentials publicly.

## 🗄️ MongoDB Configuration

The project uses MongoDB to store and retrieve network security datasets.

1. Set up a MongoDB database.
2. Obtain your MongoDB connection string.
3. Add the connection string to your `.env` file.
4. Execute the data ingestion script.

```bash
python push_data.py
```

This script pushes the CSV dataset into MongoDB.

## 🧪 Model Training

Run the main pipeline:

```bash
python main.py
```

The pipeline automatically executes the following operations:

- Data ingestion
- Data validation
- Data transformation
- Model training
- Model evaluation
- Model artifact generation

The trained model and preprocessing objects are saved for future predictions.

## 🌐 Running the FastAPI Application

Start the application:

```bash
python app.py
```

The application will be available at:

```text
http://localhost:8000
```

### API Endpoints

| Endpoint | Description |
|---|---|
| `/` | Redirects to API documentation |
| `/docs` | Interactive Swagger API documentation |
| `/train` | Triggers the model training pipeline |
| `/predict` | Accepts an uploaded file and generates predictions |

You can access the interactive API documentation at:

```text
http://localhost:8000/docs
```

## 🐳 Docker Deployment

The project includes a Dockerfile to containerize the application.

### 1. Build Docker Image

```bash
docker build -t network-security-ml .
```

### 2. Run Docker Container

```bash
docker run -d -p 8000:8000 --name network-security-container network-security-ml
```

### 3. Access the Application

```text
http://localhost:8000/docs
```

## 📊 MLflow and DagsHub Integration

The project integrates MLflow and DagsHub to support machine learning experiment tracking.

These tools help with:

- Tracking model training experiments.
- Monitoring model evaluation metrics.
- Managing experiment results.
- Maintaining experiment history.
- Supporting collaboration and reproducibility.

## ☁️ AWS S3 Integration

AWS S3 integration provides cloud-based storage for machine learning artifacts.

It can be used to:

- Store trained model files.
- Store preprocessing artifacts.
- Maintain model artifacts outside the local environment.
- Support cloud-based deployment workflows.

## 🎯 Learning Outcomes

This project demonstrates practical implementation of:

- End-to-end machine learning pipelines.
- Modular Python project architecture.
- Data ingestion and validation.
- Feature engineering and preprocessing.
- Supervised machine learning classification.
- Model training and evaluation.
- MLflow experiment tracking.
- MongoDB integration.
- AWS S3 integration.
- REST API development using FastAPI.
- Docker-based application deployment.

## 🔮 Future Improvements

- Add model performance monitoring.
- Implement automated model retraining.
- Introduce CI/CD pipelines.
- Add advanced network intrusion detection algorithms.
- Improve API authentication and security.
- Implement automated data drift detection.
- Deploy the application on AWS.

## 👨‍💻 Author

**Samar Preet Singh**

Developed as part of Krish Naik's Machine Learning Bootcamp.

## ⭐ Acknowledgements

- [Scikit-learn](https://scikit-learn.org/) for machine learning algorithms.
- [FastAPI](https://fastapi.tiangolo.com/) for API development.
- [MLflow](https://mlflow.org/) for experiment tracking.
- [DagsHub](https://dagshub.com/) for ML collaboration and versioning.

---