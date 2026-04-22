# Project 1: Automated Machine Learning Interface

## 🎯 Project Objective
To build a human-centric Django application that allows users to upload datasets, visualize features, and train machine learning models without writing code.

---

## 🏗️ Implementation Details

### Task 1: Team Identification
* **Logic:** Modified the `home/views.py` to pass member data dynamically.
* **Members:** Jesvin Varghese & Shashank Mallappa Gujjal.
* **Route:** Accessible via the root `/` or `/home` URL.

### Task 2: Application Structure
* **App Name:** `project1`
* **Integration:** Registered in `settings.py` and linked via `urls.py`.
* **Templates:** Created specific HTML structures to ensure a consistent User Experience (UX).

### Task 3: Data Handling & Visualization
* **File Support:** `.csv` upload functionality.
* **Dataset Overview:** Automated statistical summary of features and targets.
* **Data Preview:** Interactive table view of the raw dataset structure.
* **Visualization:** 
  * Automated generation of Scatter Plots.
  * Dynamic scatter plots and data distribution charts (via Matplotlib/ChartJS).


### Task 4: Supervised Learning Pipeline (Upcoming)
* **Goal:** Allow users to select target variables and feature columns.
* **Models:** Implementation of Scikit-Learn algorithms (Regression/Classification).

---

