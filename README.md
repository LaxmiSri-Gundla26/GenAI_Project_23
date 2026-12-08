# 🍽️ MealMind AI
### An Intelligent AI-Powered Personalized Meal Planning and Nutrition Assistant

MealMind AI is an AI-powered meal planning and nutrition assistant designed to help users make smarter food choices, manage available ingredients, reduce food waste, and maintain personalized eating habits.

The application combines **Artificial Intelligence, Computer Vision, Machine Learning, and Generative AI** to recommend recipes, generate meal plans, calculate nutritional information, and prepare grocery shopping lists based on user preferences, available ingredients, and budget.

---

## 🎯 Project Objectives

- Provide personalized meal recommendations based on dietary preferences.
- Identify food ingredients through image uploads.
- Generate customized recipes using Generative AI.
- Calculate nutritional values, including calories, proteins, carbohydrates, and fats.
- Create daily and weekly meal plans.
- Generate grocery lists based on available pantry ingredients.
- Track ingredient quantities and expiry dates.
- Reduce food waste by prioritizing ingredients that need to be used.

## ✨ Key Features

### 1. AI-Based Ingredient Recognition
Users can upload food images to identify ingredients using Computer Vision.

### 2. Personalized Recipe Recommendations
Suggests recipes based on available ingredients, dietary preferences, and exclusions.

### 3. Intelligent Meal Planning
Generates personalized daily and weekly meal plans considering user preferences and budget.

### 4. Nutrition Analysis
Calculates estimated calories and macronutrients using structured food-composition data.

### 5. Pantry Management
Allows users to manage ingredients, quantities, and expiry dates.

### 6. Grocery List Generation
Creates shopping lists by considering ingredients already available in the pantry.

### 7. Food Waste Reduction
Prioritizes ingredients approaching their expiry dates to encourage efficient food utilization.

---

## 🏗️ System Architecture

The proposed system consists of four major layers:

1. **Presentation Layer:** React-based user interface and meal planning dashboard.
2. **Application/API Layer:** FastAPI services for user preferences, pantry management, recipes, and meal planning.
3. **Intelligence & Execution Layer:** Computer Vision, Generative AI, nutrition calculation, and recommendation engines.
4. **Data Layer:** PostgreSQL database, recipe repository, pantry records, and external food-composition datasets.

---

## 🛠️ Technologies Used

| Component | Technology |
|---|---|
| Frontend | React.js |
| Backend | Python, FastAPI |
| Database | PostgreSQL / SQLite |
| AI | Generative AI, LLM |
| Computer Vision | YOLOv8 / EfficientNet (planned integration) |
| Recommendation System | Machine Learning |
| Nutrition Data | USDA FoodData Central / IFCT |
| Development Tools | VS Code, Git, GitHub |

---

## 📂 Project Structure

```text
MealMind_AI/
│
├── backend/
│   ├── app/
│   │   ├── services/
│   │   │   ├── vision.py
│   │   │   ├── llm.py
│   │   │   ├── nutrition.py
│   │   │   └── planner.py
│   │   ├── main.py
│   │   ├── db.py
│   │   ├── models.py
│   │   ├── schemas.py
│   │   └── data.py
│   │
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── style.css
│   ├── index.html
│   └── package.json
│
├── docker-compose.yml
├── README.md
└── .gitignore
```

---

## ⚙️ Installation and Setup

### Prerequisites

Install the following before running the project:

- Python 3.10 or above
- Node.js 20 or above
- npm
- VS Code
- Git

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd MealMind_AI
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows:

```bash
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI server:

```bash
uvicorn app.main:app --reload
```

Backend URL:

```text
http://127.0.0.1:8000
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the React development server:

```bash
npm run dev
```

Open the application:

```text
http://localhost:5173
```

### 4. Database Setup

The starter project uses SQLite by default for easy local execution.

PostgreSQL can also be started using Docker:

```bash
docker compose up -d db
```

Configure the database connection in `backend/.env` when using PostgreSQL.

---

## 🔄 Application Workflow

1. User enters dietary preferences, budget, and food restrictions.
2. User adds available ingredients or uploads a food image.
3. The system processes ingredient information.
4. The recommendation engine identifies suitable recipes.
5. The nutrition engine calculates estimated nutritional values.
6. The meal planner generates a personalized weekly schedule.
7. The grocery module identifies ingredients that need to be purchased.
8. The user receives meal recommendations and a shopping list.

---

## 🔮 Future Enhancements

- Integration of a trained Computer Vision model for accurate ingredient recognition.
- Integration of an LLM with Retrieval-Augmented Generation (RAG).
- Integration of verified USDA FoodData Central and Indian Food Composition Tables.
- Advanced machine-learning-based personalized recommendations.
- Real-time grocery price comparison.
- Mobile application development.
- Improved expiry-date alerts and food waste analytics.
- User authentication and cloud deployment.

---

## ⚠️ Current Implementation Status

This repository contains an academic starter implementation.

- React dashboard and FastAPI endpoints are included.
- Pantry management and preference storage are implemented.
- Recipe recommendation and basic meal-plan generation are implemented using demo data and heuristic logic.
- Image recognition is currently an integration placeholder.
- Live LLM/RAG generation is not yet connected.
- Nutrition values are illustrative and require replacement with verified food-composition records.

The current prototype is not a clinically validated nutrition or medical dietary recommendation system.

---

## 👩‍💻 Project Team

| Roll Number | Team Member |
|---|---|
| 2500031613 | U. MOKSHA RATNA |
| 2520030264 | G. LAXMI SRI |
| 2520030538 | G. SAI LASYA |

---

## 🎓 Project Information

**Project Name:** MealMind AI

**Project Title:** An Intelligent AI-Powered Personalized Meal Planning and Nutrition Assistant

**Domain:** Artificial Intelligence, Machine Learning, Generative AI and Computer Vision

**Project Type:** Academic Project

---

### 💡 Our Vision

To make healthy eating simpler and smarter through artificial intelligence by helping people plan meals, understand nutrition, use available ingredients efficiently, and reduce food waste.

**MealMind AI – Eat Smart. Plan Better. Waste Less.**
