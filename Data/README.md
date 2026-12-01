
# Dataset: Meal-Subscription Churn (Simulated)

**This dataset is simulated. It does not come from any real company, and it contains no real customers.**

The team (Group-ModelX, ICT336 Section 130) generated it in Python (NumPy, fixed seed 42) for a class project. It copies the kinds of data a meal-subscription company would have: subscription records, order history, delivery records, support tickets and discount use. The generator code is inside the project notebook, so the file can be rebuilt exactly.

Because the data is simulated, model scores on it show that our pipeline works. They are not evidence about how real customers behave.

## Details

- **File:** ICT336_130_Data.csv
- **Size:** 4,025 rows × 17 columns (4,000 rows after removing 25 exact duplicates)
- **Target:** churn_next_month (1 = cancels next month, 0 = stays). Churn rate is 20.8%, so the data is imbalanced.
- **Snapshot months:** 2026-01 to 2026-10 (simulated dates)
- **Missing values:** three numeric columns have missing values and are filled in inside the model pipeline.
- **Privacy:** customer_id is a random code. There are no names, phone numbers, emails or addresses.
- **License:** CC0 1.0 (free to use, no restrictions)

## Columns

customer_id, snapshot_month, age_group, region, plan_type, tenure_months, orders_last_30d, orders_prev_30d, avg_order_value, support_tickets_90d, skipped_deliveries_90d, late_deliveries_90d, discount_used_pct, days_since_last_order, cancel_request_logged, final_month_refund_thb, churn_next_month

## Columns not used for training

- cancel_request_logged and final_month_refund_thb are recorded at or after cancellation. Using them would be data leakage, so they are removed.
- customer_id and snapshot_month are identifiers.
- age_group and region are not model inputs. They are kept only for the fairness check.
