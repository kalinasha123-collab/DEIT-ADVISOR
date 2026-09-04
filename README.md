# 🍏 Diet Advisor Pro – Advanced Personal Diet Planner

**Diet Advisor Pro** is an interactive desktop application that acts as your personal dietitian. By inputting your basic health metrics (age, weight, height, gender) and your fitness goal, the app calculates your Basal Metabolic Rate (BMR), recommends a daily calorie target, and generates a customized meal plan with calorie distribution across breakfast, lunch, snack, and dinner.

The application features a modern GUI built with Tkinter and visualizes your meal plan using an interactive pie chart created with Matplotlib.

![Python](https://img.shields.io/badge/Python-3.12-blue.svg)
![Tkinter](https://img.shields.io/badge/Tkinter-GUI-green.svg)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.9.2-orange.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-yellow.svg)

---

## ✨ Features

- **User-Friendly GUI:** Clean and intuitive interface built with Tkinter.
- **Health Metrics Input:** 
  - Name, Age, Weight (kg), Height (cm)
  - Gender selection (Male/Female)
  - Goal selection (Maintain/Lose Weight/Gain Weight)
- **BMR Calculation:** Uses the Mifflin-St Jeor equation for accurate Basal Metabolic Rate.
- **Smart Calorie Targeting:** Adjusts daily calorie intake based on your specific goal:
  - Lose Weight: Deficit of 500 calories/day
  - Gain Weight: Surplus of 400 calories/day
  - Maintain: Maintenance calories
- **Personalized Meal Plan:** Generates a daily meal plan with calorie distribution:
  - Breakfast (25%)
  - Lunch (35%)
  - Snack (10%)
  - Dinner (30%)
- **Health Recommendations:** Provides tailored nutritional advice based on your goal.
- **Visual Analytics:** Displays an interactive donut/pie chart showing calorie distribution per meal.
- **Date Tracking:** Shows the current date on generated plans.

---

## 🚀 Getting Started

### Prerequisites

- Python 3.x installed on your system.
- Jupyter Notebook or any Python IDE.

### Required Libraries

- `tkinter` (built-in with Python)
- `matplotlib`

You can install Matplotlib using pip:

```bash
pip install matplotlib
