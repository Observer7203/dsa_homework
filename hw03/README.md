Решение

- All tasks are solved in HW03_numpy.ipynb: base, standard and challenge
- Used only numpy and csv module, no pandas and no for loops over orders (except challenge speed test and loop by 6 cities)
- Data loaded into 5 parallel numpy arrays: amount, paid, days, city, cust
- Empty delivery days replaced with np.nan during load so they don't break math
- Base: max order found with amount.argmax(). Paid and unpaid sums done with masks amount[paid] and amount[~paid]. Shymkent share via (city == "Шымкент").mean()
- Standard: 15% discount calculated for orders > 50000 with and without TEST client. Delivery share by city done with np.unique and ~np.isnan(days) to skip empty values
- Fixed AI code for average check: original counted fake TEST orders and cancelled ones. Fixed by mask paid & (cust != "TEST")
- Challenge: time module shows mask is much faster than for loop. A/B test with seed(42) shows B (6%) beats A (5%) only in ~60-70% of 100 tries, meaning 1000 clients is too small to confidently trust 1% difference