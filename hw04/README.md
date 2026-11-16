Решение

- All tasks are solved in HW04_numpy.ipynb: base, standard and challenge
- Used only numpy and csv module. clean mask filters out duplicates (via np.unique with return_index), TEST client, and unpaid orders — 4739 rows left out of 5463
- Base: Revenue drop -2.3% confirmed on clean data. Built a 5x2 "category x month" table using a small loop. Found the top category by total revenue (sum(axis=1).argmax()) and the biggest % drop (argmin()). Average check calculated by dividing the revenue table by the count table
- Standard: City shares in each month calculated via table_city / table_city.sum(axis=0). Shymkent's contribution to the total drop is ~62.5%. Fixed AI's code error by adding keepdims=True to sum(axis=1) so broadcasting works correctly
- Challenge: z-score shows very few outliers with |z| > 3. Built a 2-column matrix (amount, days) with np.column_stack and scaled it to [0, 1] via broadcasting (X - min) / (max - min)
- Main insight: Shymkent is the main driver of the revenue drop. Combined with its high cancellation rate and slow delivery from previous homeworks, it's the priority for the manager