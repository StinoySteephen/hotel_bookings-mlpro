# Hotel Booking Cancellation Prediction

## 📌 Project Overview
This project addresses a critical challenge in the hospitality industry: **Booking Cancellations**. Using the Hotel Bookings Dataset, I developed a Binary Classification model to predict whether a guest will cancel their reservation. 

The goal is to provide hotels with a predictive tool to manage revenue risk, optimize occupancy, and implement proactive strategies like adjusted deposit policies or targeted outreach.

## 📊 Dataset Features
The model analyzes a wide array of booking attributes:
* **Booking Details:** Lead time (days between booking and arrival), stays in weekend nights, stays in week nights, and number of adults/children.
* **Customer Metadata:** Country of origin, market segment (e.g., Online Travel Agents, Direct), and distribution channel.
* **Logistics:** Deposit type, customer type, and required car parking spaces.

## 🛠️ Machine Learning Workflow
1. **Data Preprocessing:** - Handled complex categorical features using One-Hot Encoding.
   - Cleaned the dataset to ensure high-quality inputs for the model.
2. **Exploratory Data Analysis (EDA):**
   - Visualized correlations to identify key drivers of cancellations (e.g., long lead times).
3. **Modeling:**
   - Implemented a **Random Forest Classifier** to handle the high dimensionality and non-linear relationships within the hotel data.
4. **Evaluation:**
   - Evaluated using **Accuracy, Precision, Recall, and F1-Score**.
   - Focused specifically on **Precision** to ensure the hotel doesn't falsely label reliable guests as "likely to cancel."



[Image of Random Forest for classification]


## 📈 Business Insights
* **Lead Time:** One of the most significant predictors; the further in advance a booking is made, the higher the likelihood of cancellation.
* **Deposit Type:** Non-refundable deposits significantly reduce the probability of cancellation.
* **Strategic Value:** This model allows for data-driven decision-making in pricing and overbooking strategies.

