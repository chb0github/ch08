### Exercise 8-1: Analyze the Forest Fires data
This exercise guides you through the process of analyzing the [Forest Fires data](data/fires_by_month.pkl).

#### Read the data

1. Start JupyterLab and open the Notebook named [ex_8-1_fires.ipynb](ex_8-1_fires.ipynb).

2. If necessary, run the **Kernel > Restart Kernel and Clear All Outputs** command.

3. Run the first two cells to read the data into the DataFrame named `fires_by_month`.

4. Display the first five rows of the DataFrame.

#### Group and aggregate the data

5. Group the data by `state` and `year` and assign it to a variable called `fires_grouped`.

6. Sum the grouped data and assign the DataFrame that’s returned to the variable named `fires_by_year`.

7. Drop the `fire_month` column because it doesn’t make sense anymore.

#### Use pivot tables

8. Use the `query()` method to select all the data for the years 2013 and later. Then, reset the index for the DataFrame that’s returned and assign the DataFrame to a variable named `fires_recent`.

9. Use the `pivot()` method to pivot the data so the `state` column provides the values for the row labels, the `fire_year` column provides the values for the column labels, and the `acres_burned` column provides the data for the table.

10. Use the `pivot_table()` method with the `fires_by_month` DataFrame to get the same result as the previous step. Note how this saves you several steps.

#### Work with bins

11. Reset the index for the DataFrame named `fires_by_year`.

12. Use the `cut()` method to bin the rows by decade and store the results in a new column named `decade`.

13. Double-check the values on the edge of each bin to make sure that they are binned properly. To do that, you can display the first 25 or so rows of the DataFrame.

14. Drop the `fire_year` column and assign the DataFrame that’s returned to a variable named `fires_by_decade`.

15. Group the DataFrame by the `state` and `decade` columns and sum the data.

### Exercise 8-2: Analyze the Cars data
This exercise guides you through the process of analyzing the [Cars data](data/cars.pkl).

#### Read the data

1. Open the Notebook named [ex_8-2_cars.ipynb](ex_8-2_cars.ipynb).

2. If necessary, run the **Kernel > Restart Kernel and Clear All Outputs** command.

3. Run the first two cells to read the data into the DataFrame named `cars`.

4. Display the first five rows of the DataFrame.

#### Melt the data

5. Use the `melt()` method to combine the `enginesize` and `curbweight` columns. Name the new variable column `feature` and use the default name of `value` for the value column.

6. Use the `relplot()` method to create a scatterplot for the `feature` and `price` data. Use the `col` parameter to create a different plot for each feature. Use the `facet_kws` parameter to give each subplot an independent x-axis.

#### Rank the data by price

7. Use the `rank()` method to add a `priceRank` column that ranks each row by the `price` value.

8. Display the ten rows with the lowest `price` in ascending order from lowest price to highest, and note that the ranks in row 8 and 9 have been averaged.

#### Bin the data with quantiles

9. Use the `qcut()` method to create three `price` bins for the data: low, medium, and high. Store these bins in a new column named `priceGrade`.

10. Use the `value_counts()` method to display the number of values for each bin in the `priceGrade` column.

#### Group and aggregate the data

11. Group the `cars` data by the `priceGrade` column. Use the `agg()` method to aggregate the `price` data with the `min()` and `max()` methods. This should display the highest and lowest prices for each bin.

12. Group the data by the `carbody` and `aspiration` columns, and get the average `price` for each group. This returns a Series object with an index that’s created from the `carbody` and `aspiration` columns.

13. Unstack the `aspiration` column of the index so the `aspiration` values are displayed as columns.

14. Use the `pivot_table()` method to accomplish the same task as steps 12 and 13.

15. Use the Pandas `plot()` method to create a bar chart from the DataFrame returned by the `pivot_table()` method.