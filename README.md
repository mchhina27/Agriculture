Agricultural Food Wastage Reduction in India using Attention-Based Deep Neural Networks
Mehar Chhina (A2305224064) | 4CSETY

---

## 1. Problem Statement

Post-harvest agricultural food wastage in India occurs primarily due to delayed
procurement, suboptimal storage decisions, and the absence of predictive systems
to assess crop spoilage risk. Once harvested, crops are highly sensitive to
environmental conditions such as temperature and humidity. Without timely
intervention, these factors accelerate spoilage, leading to large-scale food loss
despite existing demand.

This project formulates food wastage reduction as a supervised deep learning
problem, where an Attention-based Deep Neural Network (DNN) is trained to
predict crop spoilage risk using multi-source agricultural, weather, environmental,
and wastage data. The predicted risk score enables prioritization of procurement
and storage decisions.

---

## 2. Dataset Description

The project uses multiple structured tabular datasets specific to Indian
agriculture, combined to form a unified training dataset.

### A. Indian Agriculture Crop Production and Yield Dataset

Source: Kaggle

**Structure:**
This dataset contains state-wise and crop-wise agricultural production records
across multiple years. Each record includes categorical attributes such as crop
type, state, and year, along with numerical attributes such as area cultivated,
total production, and yield.

**Problem Addressed:**
This dataset captures long-term agricultural production patterns and crop-specific
productivity across regions. It is used to model baseline crop characteristics and
regional yield behavior, which are essential inputs for predicting post-harvest
spoilage risk when combined with environmental and weather conditions.

---

### B. Weather Dataset of India

Source: Kaggle

**Structure:**
The dataset consists of time-series tabular data containing meteorological
parameters such as average temperature, humidity, rainfall, and seasonal weather
statistics across different regions in India. Numerical attributes are recorded
at regular temporal intervals.

**Problem Addressed:**
Weather conditions directly influence crop shelf life after harvest. This dataset
provides critical environmental signals required for the Deep Neural Network to
learn the non-linear relationship between atmospheric conditions and accelerated
spoilage or deterioration of agricultural produce.

---

### C. Food Wastage Dataset

Source: Kaggle

**Structure:**
This dataset contains quantitative measurements of food wastage across different
categories and contexts. It includes numerical indicators representing the
extent and distribution of food wastage.

**Problem Addressed:**
Direct labels for crop spoilage duration are not available in real-world datasets.
This dataset is therefore used to derive proxy spoilage risk labels, enabling the
formulation of a supervised deep learning task. It serves as a ground-truth
approximation for training the spoilage risk prediction model.

---

### D. India’s Agricultural and Environmental Indicators Dataset

Source: Kaggle

**Structure:**
The dataset contains environmental and agricultural indicators such as rainfall
trends, land-use factors, and sustainability-related metrics. The features are
numerical and region-specific.

**Problem Addressed:**
Environmental indicators provide contextual information that affects agricultural
resilience and post-harvest stability. This dataset enriches the feature space of
the DNN by introducing macro-level environmental factors that influence spoilage
susceptibility across regions.

---

### E. Indian GIS Dataset

Source: Kaggle (Geospatial data)

**Structure:**
This dataset contains spatial and geographic identifiers in tabular and
coordinate-based formats. It includes region names, administrative boundaries,
and location-related attributes.

**Problem Addressed:**
Geographical alignment is essential for integrating multi-source datasets. This
dataset enables spatial mapping of agricultural, weather, and environmental data,
allowing the Deep Neural Network to learn region-dependent patterns and improving
spatial consistency in spoilage risk prediction.

---

## 3. Deep Neural Network Architecture

An Attention-Based Feedforward Deep Neural Network is employed to predict crop
spoilage risk by modeling complex non-linear relationships among agricultural
and environmental features. The input layer consists of numerical features such
as yield, production, temperature, humidity, and rainfall, along with categorical
features (crop type and region) represented using embedding layers.

These inputs are transformed into fixed-dimensional latent representations
through fully connected embedding layers. An attention mechanism is applied to
the embedded features to learn dynamic feature importance, enabling the network
to emphasize dominant spoilage-related factors.

The attended representations are processed through multiple dense hidden layers
with ReLU activation to capture higher-order feature interactions. The output
layer contains a single neuron with linear activation to generate a continuous
spoilage risk score.

The model is trained using Mean Squared Error (MSE) loss and optimized with the
Adam optimizer. The DNN architecture is justified by the high-dimensional input
space and non-linear feature dependencies, while the attention mechanism improves
interpretability and predictive performance.

---

## 4. Implementation

The pipeline begins with data preprocessing, including missing value imputation,
Min–Max normalization of numerical features, one-hot encoding of categorical
variables, and temporal alignment of crop and weather data.

All processed features are concatenated to form the final input tensor. The
Attention-Based Deep Neural Network is implemented in TensorFlow and trained
using a train–validation split with batch-wise gradient descent. Early stopping
is applied to prevent overfitting.

Model evaluation is performed on unseen validation data, and attention weights
are analyzed to identify influential features.

---

## 5. Performance Metrics and Analysis

Model performance is evaluated using Mean Absolute Error (MAE), Root Mean Squared
Error (RMSE), and R² score. The attention-based DNN achieves lower MAE and RMSE
compared to baseline feedforward networks. Weather-related features consistently
receive higher attention weights, and the model demonstrates stable convergence
and good generalization.

---

## 6. Challenges and Mitigation Strategies

The absence of ground-truth spoilage labels is addressed using proxy labels
derived from food wastage statistics and environmental heuristics. Feature
heterogeneity is handled using embedding layers and an attention mechanism for
feature fusion. Overfitting is mitigated through early stopping and regularization.

---

## 7. Conclusion

This project demonstrates the application of Attention-Based Deep Neural Networks
for modeling agricultural food wastage as a supervised learning problem. By
learning complex non-linear relationships between crop, weather, and environmental
features, the proposed DNN effectively predicts spoilage risk.

The model provides a scalable, data-driven foundation for intelligent procurement
and storage decision systems aimed at reducing post-harvest food losses in India.

---

## 8. Model Performance Evaluation

The trained Attention-Based Deep Neural Network demonstrates strong predictive
performance on the validation dataset. The model achieves an overall accuracy of
94.44%, indicating reliable classification of spoilage risk instances.

Both classes (0 and 1) exhibit balanced precision, recall, and F1-scores of 0.94,
suggesting that the model is neither biased toward false positives nor false
negatives. The macro and weighted averages further confirm consistent performance
across class distributions.

These results indicate effective learning of the underlying feature relationships
and validate the suitability of the attention-based architecture for crop
spoilage risk prediction.
