# ChurnGuard AI: Live Demo

Group-ModelX · ICT336 Section 130

**Live website:** 

This is the demo website for our project on predicting meal-subscription cancellations. It scores a customer and shows the chance they cancel next month, the risk level, an explanation and a recommended retention action.

**Important: the data is simulated. No real customers are used. The predictions are a demonstration of our model, not advice about real people.**

## How to use it

1. Open the website and go to the **Churn Prediction** page.
2. Click one of the four example buttons, or type your own values.
3. Click **Predict Customer Churn**.

Example buttons:
- **Typical loyal customer:** low risk, about 7%. No action needed.
- **Khun Mali (at risk):** high risk, about 91%. Send a retention offer or support call.
- **Edge case: brand new, no orders:** about 77%, with a warning that a human should check it.
- **What-if: fix Mali's problems:** risk drops to about 20%.

## What is inside

- Overview, Customer Analytics, Customer Insights and Retention Strategies pages built from the simulated dataset.
- The model is the Logistic Regression from our
