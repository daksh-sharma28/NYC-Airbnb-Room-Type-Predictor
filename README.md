# 🏙️ NYC Airbnb Room Type Predictor

A machine learning web app that predicts whether an Airbnb listing in New York City is an **Entire Home/Apartment, Private Room, or Shared Room**.

🔗 **[Live Demo](https://nyc-airbnb-room-type-predictor-1-wqkq.onrender.com)**

*Hosted on Render. Initial loading may take a few seconds if inactive.*

## ✨ Features
- 🤖 Predicts Airbnb room types with class probabilities
- 🌆 Animated skyline-style result visualization
- ⚡ One-click example listings
- 🔌 API status indicator
- 🛡️ Input validation using Pydantic
- 📱 Responsive design with reduced-motion support

## 🛠️ Tech Stack

| Component | Technologies |
|---|---|
| ML Model | Scikit-learn, Pandas, Joblib |
| Backend | FastAPI, Pydantic, Uvicorn |
| Frontend | HTML, CSS, JavaScript |
| Deployment | Render |

## 🧠 Machine Learning Model
- **Algorithm:** Random Forest Classifier
- **Estimators:** 100 trees
- **Criterion:** Entropy
- **Max Depth:** 10
- **Class Weights:** Balanced
- **Preprocessing:** Median imputation, standard scaling, and one-hot encoding

**📊 Input Features:** Location, price, minimum nights, reviews, host listings, and availability.


## 🚀 Run Locally

```bash
# Clone repository
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

# Create virtual environment
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Start backend
uvicorn main:app --reload
```

## 🔮 Future Improvements
- 📈 Add model evaluation metrics
- 📍 Neighbourhood dropdown selection
- 🧪 Automated API testing
