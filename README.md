# Flipkart Product Recommender System

This is a Flask-based web application that provides product recommendations using a Retrieval-Augmented Generation (RAG) chain.

## Prerequisites

- Python 3.12 or higher
- pip (Python package installer)

## Setup Instructions

### Step 1: Clone or Navigate to the Project Directory

Navigate to the project directory:

```
cd c:/Users/cttcv/OneDrive/Desktop/project/FLIPKART-PRODUCT-RECOMMENDER-SYSTEM-main
```

### Step 2: Create a Virtual Environment

Create a new virtual environment named `flip`:

```
python -m venv flip
```

### Step 3: Activate the Virtual Environment

Activate the virtual environment:

On Windows:
```
flip\Scripts\activate
```

On macOS/Linux:
```
source flip/bin/activate
```

### Step 4: Install Dependencies

Install the required packages from `requirements.txt`:

```
pip install -e .

pip install -r requirements.txt

```

### Step 5: Set Up Environment Variables

Ensure you have a `.env` file in the root directory with necessary environment variables (e.g., API keys for Groq, AstraDB, etc.). The application loads these using `python-dotenv`.

### Step 6: Run the Application

Run the Flask application:

```
python app.py
```

The application will start on `http://0.0.0.0:5000`.

### Step 7: Access the Application

Open your web browser and go to `http://localhost:5000` to access the product recommender interface.

## Additional Notes

- The application uses ChromaDB for vector storage and Prometheus for metrics.
- Data ingestion is handled by `flipkart/data_ingestion.py`.
- The RAG chain is built using LangChain components.

## Deactivating the Virtual Environment

When done, deactivate the virtual environment:

```
deactivate
