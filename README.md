# 🏡 AI Smart Home Planner
### AI-Based Construction Cost Prediction, 2D/3D Home Visualization & Vastu Recommendation System

## 📌 Project Overview

AI Smart Home Planner is an intelligent web application designed to simplify the home planning and construction process. It integrates Machine Learning-based construction cost prediction, 2D floor plan generation, interactive 3D home visualization, and Vastu-based recommendations into a single platform.

Users can enter their plot dimensions, number of floors, room requirements, location, and construction preferences to estimate construction costs and visualize their dream home before starting construction.

## 🎯 Objectives

- Predict estimated construction costs using Machine Learning.
- Generate 2D floor plans based on user requirements.
- Provide interactive 3D home visualization.
- Recommend room placements based on Vastu principles.
- Reduce manual effort, planning time, and initial estimation difficulties.
- Help users make informed home construction decisions.

## ✨ Key Features

### 1. 🤖 AI-Based Construction Cost Prediction
- Predicts estimated construction costs using Machine Learning.
- Considers plot size, location, floors, rooms, and construction preferences.
- Provides estimated construction budgets.

### 2. 📐 2D Floor Plan Generation
- Generates floor plans based on user requirements.
- Supports customized room arrangements.
- Helps users understand the house layout.

### 3. 🏠 Interactive 3D Home Visualization
- Displays 3D house models.
- Allows users to explore the planned home.
- Provides a better understanding of the house structure before construction.

### 4. 🧭 Vastu Recommendation System
- Provides direction-based room placement suggestions.
- Offers recommendations for bedrooms, kitchens, entrances, bathrooms, and prayer rooms.
- Uses traditional Indian Vastu principles.

### 5. 💻 User-Friendly Interface
- Simple and responsive web interface.
- Easy navigation and input forms.
- Displays planning results in an understandable format.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Web page structure |
| CSS3 | Styling and responsive design |
| JavaScript | Frontend functionality |
| Python | Backend programming |
| Flask | Web application framework |
| Scikit-learn | Machine Learning algorithms |
| Pandas | Data processing |
| NumPy | Numerical operations |
| SQLite | Database management |
| Three.js | 3D home visualization |
| VS Code | Development environment |
| Git & GitHub | Version control and project hosting |

## 🏗️ System Architecture

The application follows a frontend-backend architecture.

1. **User Input:** Users enter plot dimensions, location, floors, and room requirements.
2. **Frontend Processing:** HTML, CSS, and JavaScript manage user interaction.
3. **Backend Processing:** Flask receives user inputs and processes requests.
4. **Machine Learning:** Scikit-learn processes the required features and predicts construction costs.
5. **Database:** SQLite manages application data.
6. **2D/3D Visualization:** Floor plans and house models are generated and displayed.
7. **Vastu Recommendations:** The system provides room placement suggestions based on directions.
8. **Output:** Users receive estimated costs, floor plans, 3D visualization, and recommendations.

## 📂 Project Structure

```text
AI_SMART_HOME_PLANNER/
│
├── app.py
├── requirements.txt
├── start.bat
│
├── templates/
│   └── index.html
│
├── static/
│   ├── css/
│   ├── js/
│   ├── images/
│   └── models/
│
├── models/
│   └── cost_prediction_model.pkl
│
├── database/
│   └── database.db
│
├── data/
│   └── training_data.csv
│
└── README.md
```

*Note: This is a suggested structure. Actual folders and filenames may differ in your repository.*

## ⚙️ Installation and Setup

### Prerequisites

Install the following software:

- Python 3.10 or above
- Visual Studio Code
- Git
- Modern web browser

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Folder

```bash
cd AI_SMART_HOME_PLANNER-main
```

If the downloaded ZIP contains a nested project folder, enter the inner folder containing `app.py`.

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Run the Application

```bash
python app
