# Project 1: Automated Machine Learning Interface

## Project Objective

To build a human-centric Django application that allows users to upload datasets, visualize features, and train machine learning models.


## Implementation Details

### Task 1: Team Identification
* **Logic:** Modified the `home/views.py` to pass member data.
* **Members:** Jesvin Varghese & Shashank Mallappa Gujjal.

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


### Task 4: Supervised Learning Pipeline
* **Goal:** Provide an end-to-end supervised learning workflow after dataset upload and visualization.
* **Model Selection:** Users can select multiple Scikit-Learn models such as Logistic Regression, Random Forest, KNN, SVM, and Decision Tree.
* **Pipeline Control:** Users can adjust the train/test split and test basic hyperparameters for KNN, Random Forest, and Decision Tree.
* **Evaluation:** Models are evaluated using suitable classification or regression metrics and compared through result cards and a Chart.js performance chart.
* **Validation & Feedback:** The interface includes input validation, loading feedback, and session reset support.

---

