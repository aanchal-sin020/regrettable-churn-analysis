# Churn Analysis

# Problem
The Growth & Retention team observed a potential issue of "Regrettable Churn" which stated that the high-value customers of the company who had a good delivery experience in January did not return to place orders in February.
This project analyzes customer behavior and delivery performance to examine that hypothesis using production log data.

#  Dataset Description
The analysis uses four CSV files:
1. users.csv: Customer information 
2. orders.csv: Order details including promised delivery time
3. order_events.csv: Pickup and delivery timestamps for each order
4. feedback.csv: Customer ratings 

#  Approach
1. Loaded and cleaned all datasets using Python and imported pandas library.
2. Calculated actual delivery duration by subtracting pickup time from delivery time.
3. Identified January users with a good experience:
   1. Rating ≥ 4
   2. Actual delivery time ≤ promised delivery time
4. Tracked whether these users returned in February.
5. Calculated retention rate and average delivery time.

#  Results
1. Happy users in January: 4016
2. Retained users in February: 3512
3. Retention Rate (%): 87.45
4. Average Delivery Time (mins): 31.18

# Tools Used
1. Python
2. Pandas
3. Jupyter Notebook

