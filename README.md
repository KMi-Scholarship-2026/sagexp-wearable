# Stress Detection Model with Azure IoT Hub Integration

## Research Context: SAGEXP Project

**Wearable stress detection** holds significant promise for supporting young people. However, traditional tools rely on users tracking their own feelings, which can be difficult before stress becomes a major problem. 

The notebook is part of the **SAGEXP (Stress Awareness and Generative Explanations) research project**, which investigates whether a **stress classifier calibrated to an individual's physiological baseline outperforms a generalised population-trained model**.

### Study Design

- **Hardware**: Wrist-worn prototype built around an **ESP32-S3** microcontroller
- **Sensors**: 
  - Photoplethysmography (PPG) - heart rate variability
  - Electrodermal Activity (EDA) - skin conductance
  - Skin Temperature
  - Accelerometer - motion data
- **Dataset**: WESAD (Wearable Stress and Affect Detection) - multiple subjects, baseline and stress sessions
- **Features**: 5 per-window features extracted from wrist sensor channels
- **Validation**: Leave-one-subject-out cross-validation (robust generalization testing)
- **Edge Deployment**: Small int8-quantised neural network trained in Edge Impulse for on-device inference
- **Personalization Strategy**: Retraining Random Forest on each subject's calibration windows with time-based held-out evaluation split

---

👉 **Live Publication Site:** https://kmi-scholarship-2026.github.io/sagexp-wearable/

## 📜 License
The source code and web layout configuration files in this repository are open-source and licensed under the **MIT License**. See the `LICENSE` file for details.

---

## ✍️ Citation

If you build upon this work, in your own research, please cite our publication:

> Phillips, T. (2026). "Personalised vs. Population-Level Baselines for Stress Detection in Young People: A SAGEXP Feasibility Study." *Knowledge Media Institute, The Open University*.

### BibTeX

```bibtex
@misc{oro112554,
  title     = {Personalised vs. Population-Level Baselines for Stress Detection in Young People: A SAGEXP Feasibility Study},
  publisher = {Knowledge Media Institute, The Open University},
  year      = {2026},
  author    = {Phillips, Temiloluwa},
  keywords  = {Wearable physiological sensing; Personalised machine learning; Stress detection; Youth mental health; WESAD dataset; SAGEXP project},
  note      = {KMi Supervisors: Audrey Ekuban, Alba Morales-Tirado, Harith Alani},
  doi = {10.21954/ou.ro.00112554}
}
```
---
## Notebook Overview

The Jupyter notebook implements a **complete machine learning pipeline** for stress detection that:
1. Builds a population-wide baseline stress detection model
2. Personalizes the model for individual subjects
3. Sends real-time predictions to Azure IoT Hub

The system provides an **interactive UI** using Jupyter Widgets, allowing users to train models and view results with simple button clicks.

<a href="sagexp_demo.html" target="_blank" rel="noopener noreferrer">View the Jupyter Notebook</a>

---

## High-Level Workflow

```
┌─────────────────────────────────────────────────────────────────────┐
│                      INTERACTIVE UI DISPLAYED                       │
│  Subject Selector | [Run Pop Model] [Personalise] [Send to Azure]   │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
                                 ▼
                    ┌────────────────────────┐
                    │  USER SELECTS SUBJECT  │
                    └────────────┬───────────┘
                                 │
                                 ▼
                    ┌────────────────────────────────┐
                    │  CLICKS: Run Population Model  │
                    └────────────┬───────────────────┘
                                 │
         ┌───────────────────────┴────────────────────────┐
         ▼                                                ▼
   ┌──────────────┐                             ┌──────────────────┐
   │ TRAIN MODEL  │                             │   TEST MODEL     │
   │ All subjects │                             │ Selected subject │
   │ EXCEPT one   │                             │      only        │
   └──────────────┘                             └──────────────────┘
         │                                                │
         └───────────────────────┬────────────────────────┘
                                 ▼
              ┌────────────────────────────────┐
              │ DISPLAY: Accuracy, F1, Confusion│
              │          Matrix Heatmap        │
              └────────────┬───────────────────┘
                           │
                           ▼
              ┌────────────────────────────────┐
              │  CLICKS: Personalise Model     │
              └────────────┬───────────────────┘
                           │
         ┌─────────────────┴──────────────────┐
         ▼                                    ▼
   ┌──────────────┐                   ┌──────────────┐
   │ SPLIT DATA   │                   │ TRAIN MODEL  │
   │ 70% train    │                   │ On subject's │
   │ 30% test     │                   │ calib data   │
   │ Per class    │                   │              │
   └──────────────┘                   └──────────────┘
         │                                    │
         └────────────────┬───────────────────┘
                          ▼
         ┌────────────────────────────────────┐
         │ COMPARE: Population vs Personalised│
         │ Show: Confusion matrices, delta %  │
         │ Store: sample_row, personal_model  │
         └────────────┬───────────────────────┘
                      │
                      ▼
         ┌────────────────────────────────────┐
         │  CLICKS: Send Sample to Azure      │
         └────────────┬───────────────────────┘
                      │
         ┌────────────┴────────────┐
         ▼                         ▼
   ┌──────────────┐        ┌──────────────┐
   │ PREDICT      │        │ EXTRACT      │
   │ Classification│       │ Confidence & │
   │ & Confidence │        │ Features     │
   └──────────────┘        └──────────────┘
         │                         │
         └────────────┬────────────┘
                      ▼
         ┌────────────────────────────────────┐
         │ SEND TO AZURE VIA HTTPS            │
         │ POST: classification + confidence  │
         │ + features + subject_id            │
         └────────────┬───────────────────────┘
                      ▼
         ┌────────────────────────────────────┐
         │ DISPLAY: Success/Failure Status    │
         └────────────────────────────────────┘
```
## Results & Performance Visuals

### Interactive Notebook Output Example

The notebook produces interactive visualizations when you click buttons:

![Demo Results - Population and Personalized Models](images/SAGEXP%20Demo%20sample%20result.png)
*Example output showing population model accuracy (~71%) and personalization improvement (+16.7 percentage points). Confusion matrices display baseline vs. stress classification performance.*

---

## Edge Impulse Integration

### Feature Pipeline Architecture

![Edge Impulse Dashboard](images/SAGEXP%20Impulse%20Dashboard.png)
*Edge Impulse pipeline showing feature extraction block (5 inputs: hr_mean, scl_mean, scr_count, temp_mean, acc_mean) flowing to classification block with 2 outputs (baseline/stress).*

### Neural Network Training Results

![Model Training Output](images/SAGEXP%20Model%20training%20test.png)
*Edge Impulse training results showing:*
- *Accuracy: 76.3% on validation set*
- *Confusion matrix with per-class F1 scores*
- *Data explorer: 2D t-SNE projection of features colored by class*
- *On-device performance: 1ms inference, 1.4K RAM, 14.4K flash (ESP32-S3 compatible)*

### Neural Network Configuration

![Neural Network Settings](images/SAGEXP%20Neural%20Network%20settings.png)
*Edge Impulse hyperparameter configuration:*
- *Training cycles: 30*
- *Learning rate: 0.0005*
- *Batch size: 32*
- *Validation set: 20%*
- *Quantization: int8 (for on-device deployment)*
- *Processor: CPU*
- *Auto-weight classes enabled for imbalanced data*

---

## Detailed Component Description

### 1. UI Components

The notebook creates the following interactive elements:

```python
subject_dropdown        # Dropdown to select which subject to analyze
population_button       # Triggers "Run Population Model" function
personalize_button      # Triggers "Run Personalisation" function
send_button            # Triggers "Send Sample to Azure" function
output                 # Display area for results and plots
state                  # Dictionary to persist models & data between interactions
```

**UI Layout:**
- **Top**: Subject selector dropdown
- **Middle**: Three buttons (Run Population, Personalise, Send to Azure)
- **Bottom**: Output display area

---

### 2. Function: `run_population_model(b)`

**Trigger:** Clicking the "Run Population Model" button

**Purpose:** Train a stress detection model on the general population (excluding the selected subject) and evaluate it on the selected subject's data.

**Step-by-Step Process:**

1. **Leave-One-Out Split:**
   - Training data: All subjects EXCEPT the selected one
   - Test data: Only the selected subject's data
   - This creates a truly held-out test scenario

2. **Data Extraction:**
   - Extract feature columns (X) and labels (y) from both train and test sets
   - Labels: 1 = Baseline, 2 = Stress

3. **Train Random Forest Model:**
   - 100 decision trees (n_estimators=100)
   - Random seed for reproducibility (random_state=42)
   - Fits on training data from all other subjects

4. **Make Predictions:**
   - Use trained model to predict labels on test subject's data

5. **Calculate Performance Metrics:**
   - **Accuracy**: Overall correctness (TP+TN)/(TP+TN+FP+FN)
   - **F1 Score**: Harmonic mean of precision and recall (better for imbalanced classes)

6. **Store Results in State:**
   - `state['pop_model']`: The trained population model
   - `state['test_df']`: The test subject's data
   - `state['subject']`: The subject ID

7. **Display Results:**
   - Print accuracy percentage, F1 score, and test set size
   - Generate confusion matrix heatmap showing:
     - True Positives/Negatives on diagonal
     - False Positives/Negatives on off-diagonal
     - Blue color scheme

**Output Example:**
```
=== Population Model — S1 (full test set) ===
Accuracy: 87.5%
F1 Score: 0.835
Test windows: 240

[Confusion Matrix Heatmap displayed]
```

---

### 3. Function: `run_personalization(b)`

**Trigger:** Clicking the "Personalise Model" button

**Prerequisites:** Must run population model first (checks for `'pop_model'` in state)

**Purpose:** Adapt the population model to individual subject data and show improvement over the generic model.

**Step-by-Step Process:**

1. **Data Retrieval:**
   - Gets subject's test data, population model, and subject ID from state

2. **Stratified Time-Ordered Split:**
   
   **Why stratified per-class?**
   - WESAD protocol: Baseline recorded first, stress recorded later in session
   - A single time boundary would put almost all baseline in calibration, almost all stress in evaluation (data leakage)
   - Solution: Split each class's own timeline independently
   
   **Implementation:**
   ```
   For each class (1=Baseline, 2=Stress):
       - Sort by time index
       - Split at 70% mark
       - 70% → Calibration set
       - 30% → Evaluation set
   Combine all calibration windows → calib_df
   Combine all evaluation windows → eval_df
   ```

3. **Train Personalized Model:**
   - Fit new Random Forest (100 trees) on subject's calibration data
   - This model learns subject-specific patterns

4. **Evaluate Both Models:**
   - **Population model**: Predict on eval data (same subset for fair comparison)
   - **Personalized model**: Predict on eval data
   - Calculate accuracy and F1 for both

5. **Calculate Improvement:**
   - **Delta**: (Personalized Accuracy - Population Accuracy) × 100
   - Shows percentage point improvement from personalization

6. **Store Results:**
   - `state['sample_row']`: First row of evaluation data (for Azure send)
   - `state['personal_model']`: The personalized model

7. **Display Comparison:**
   - Print comparison table:
     - Eval set size and class breakdown
     - Population model metrics
     - Personalized model metrics
     - Improvement delta
   - Side-by-side confusion matrix heatmaps:
     - **Left (Blue)**: Population model on eval data
     - **Right (Green)**: Personalized model on eval data

**Output Example:**
```
=== Personalisation Comparison — S1 (held-out eval subset) ===
Eval set: 72 windows (36 baseline, 36 stress)
Population   : accuracy=87.5%, F1=0.830
Personalised : accuracy=92.3%, F1=0.915
Delta: +4.8 percentage points

[Two confusion matrix heatmaps displayed side-by-side]
```

---

### 4. Function: `send_sample(b)`

**Trigger:** Clicking the "Send Sample to Azure" button

**Prerequisites:** Must run personalization first (checks for `'sample_row'` in state)

**Purpose:** Send a sample prediction and extracted features to Azure IoT Hub for real-time cloud monitoring.

**Step-by-Step Process:**

1. **Validation:**
   - Check if `sample_row` exists in state (requires prior personalization)
   - If missing, display error message

2. **Retrieve Data:**
   - Get sample row (first eval window), personalized model, and feature columns from state

3. **Make Prediction:**
   - `predict()`: Returns class label (1 or 2)
   - `predict_proba()`: Returns probability for each class
   - `.max()`: Gets the maximum probability (confidence score)

4. **Convert Label:**
   - 1 → "baseline"
   - 2 → "stress"

5. **Build Payload Dictionary:**
   - Extract feature values from sample row
   - Convert all to float for JSON serialization
   - Create features dictionary

6. **Send to Azure IoT Hub:**
   - Call `send_to_azure()` function with:
     - `classification`: "baseline" or "stress"
     - `confidence`: Probability score (0.0-1.0)
     - `features_dict`: All model input features
     - `subject_id`: Subject identifier
   - Returns HTTP status code and response text

7. **Report Status:**
   - **Status 204**: Success (No Content) - Device received message
   - **Other status**: Display error message and response

**Output Example:**
```
✅ Sent successfully to Azure IoT Hub (status 204)
```

---

## Data Flow & State Management

### State Dictionary

The `state` dictionary persists data across button clicks:

```python
state = {
    'pop_model': RandomForestClassifier,  # Trained population model
    'personal_model': RandomForestClassifier,  # Trained subject-specific model
    'test_df': DataFrame,  # Subject's test data
    'eval_df': DataFrame,  # Held-out evaluation subset
    'sample_row': Series,  # First row to send to Azure
    'subject': str  # Subject ID
}
```

**Why use state?**
- Each button click is independent (they don't share local variables)
- State persists results between clicks
- Functions check state to validate prerequisites
- Prevents redundant retraining

---

## Technical Details

### Algorithm: Random Forest

- **Type**: Ensemble learning (100 decision trees)
- **Why Random Forest?**
  - Robust to outliers
  - Handles non-linear patterns
  - Feature importance built-in
  - Stable across different data splits
- **Parameters**:
  - `n_estimators=100`: Number of trees
  - `random_state=42`: Reproducibility

### Evaluation Metrics

**Accuracy**
- Definition: (Correct predictions) / (Total predictions)
- Use: Overall performance, balanced classes
- Range: 0.0 - 1.0

**F1 Score**
- Definition: 2 × (Precision × Recall) / (Precision + Recall)
- Use: Imbalanced classes, emphasizes both false positives and false negatives
- Range: 0.0 - 1.0

**Confusion Matrix**
- Shows: True Positives, True Negatives, False Positives, False Negatives
- Format:
  ```
           Predicted
  Actual  Baseline  Stress
  Baseline   TP      FN
  Stress     FP      TN
  ```

### Data Stratification

**Problem with single time boundary:**
- WESAD: Baseline → Stress (chronological order)
- Split at 70% → Most Baseline in train, most Stress in test
- Results in class imbalance and poor generalization

**Solution (Stratified per-class split):**
1. Group by class
2. Sort each group by time
3. Split each group at 70%
4. Combine calibration sets
5. Combine evaluation sets

**Result:** Balanced class distribution in both train and test

---

## Azure IoT Hub Integration

### SAS Token Authentication

The notebook assumes `send_to_azure()` function exists (from previous cells) that:
- Generates HMAC-SHA256 signed SAS tokens
- Authenticates device with IoT Hub
- Sends HTTPS POST request with telemetry payload

### Payload Structure

```json
{
  "device_id": "scholarship2026-device01",
  "user_id": "S1",
  "timestamp": 1700000000,
  "classification": "stress",
  "confidence": 0.92,
  "features": {
    "feature_1": 50.3,
    "feature_2": 120.5,
    ...
  }
}
```

### Response Codes
- **204**: No Content (success, device received message)
- **401**: Unauthorized (authentication failed)
- **400**: Bad Request (malformed payload)
- **503**: Service Unavailable (IoT Hub issues)

---

## Usage Guide

### Prerequisites

```python
# Must have these already loaded:
df              # DataFrame with columns: subject, label, feature_cols...
subjects        # List of subject IDs
feature_cols    # List of feature column names
send_to_azure() # Function for Azure IoT Hub communication
```

### Step-by-Step Usage

1. **Run the notebook cell** containing the UI code
2. **Select a subject** from the dropdown
3. **Click "Run Population Model"**
   - Wait for training to complete
   - View accuracy, F1 score, and confusion matrix
4. **Click "Personalise Model"**
   - Wait for split and retraining
   - Compare population vs. personalized performance
   - Observe improvement delta
5. **Click "Send Sample to Azure"**
   - See success/failure status
   - Confirm message reached Azure IoT Hub

---

## Key Technologies Used

| Technology | Purpose |
|-----------|---------|
| **Pandas** | Data manipulation and DataFrame operations |
| **Scikit-learn** | Random Forest classifier and metrics |
| **Matplotlib/Seaborn** | Visualizations (confusion matrices, plots) |
| **Jupyter Widgets** | Interactive UI (buttons, dropdowns, output) |
| **IPython** | Notebook display functions |
| **Requests** | HTTP POST to Azure IoT Hub |
| **HMAC-SHA256** | Cryptographic token generation |
| **JSON** | Data serialization for Azure |

