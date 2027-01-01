# Zomato sales dashboard

A three-page Power BI report on food delivery orders from Zomato, covering sales, cities and customers.

![Home page with key figures, top cities and sales over time](images/home.png)

## Pages

**Home:** sales amount, quantity, ratings and orders. You can switch the page between amount and quantity, and choose how many cities to rank, from the top 5 to the top 100.

**Customers:** orders by age, gender and marital status, filtered by occupation.

![Customers page showing orders by age and gender for employees](images/users.png)

**Questions:** uses Power BI's Q&A feature, so people can type a question such as "top occupations by sale value".

![Questions page with a search box and suggested questions](images/qna.png)

## How it's built

![Data model showing how the order, restaurant, menu, food and user tables connect](images/data-model.png)

- **Data model:** the `orders1` table connects to `restaurant`, `users1` and `menu`. `menu` connects to `food`.
- **Clean-up:** Excel for the first formatting, then Power Query to rename, clean and unpivot columns.
- **Measures:** sales value, order count and top-N ranking are written in DAX. So are the chart titles, which change with the filters.
- **Navigation:** bookmarks and buttons switch between pages and views.

## What's not included

This repository has screenshots only. The Power BI file and source data are not included, and the published report isn't public.

This is a personal learning project, and is not connected to Zomato.
