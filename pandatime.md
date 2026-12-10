---
title: is this a relational database?
layout: default
---

I made a <a href="https://colab.research.google.com/drive/17eR1ihmZmhKWyGz8P9TlBW13de3934b1?usp=sharing">Colab Jupyter notebook</a>. That's where all these charts come from.


# Table 1: just the data

I made a table showing the quantities of goods that were traded for beaver. I filtered to just return the top sellers.

<img style="max-width: 100%; height: auto;" alt="table1" src="https://github.com/user-attachments/assets/fe096df1-b6ab-4bce-97ec-1752e647a024" />

# Table 2: the data + math

I used Pandas to generate a new column in my dataframe that shows the total value (in Beaver) of goods purchased by Indigenous consumers.
This was a bit tricky, as I had two different columns with two different kinds of price conversions.

<img style="max-width: 100%; height: auto;" alt="table2" src="https://github.com/user-attachments/assets/ad972d3f-6979-4bc6-a7dd-10a3b7de0d33" />

# Table 3: a comparison

Here is the previous data plus the same items by quantity - you would get a totally different picture depending on how you looked at it.

<img style="max-width: 100%; height: auto;" alt="table3" src="https://github.com/user-attachments/assets/781b2001-91b3-468f-8f88-ad263442d321" />

# Table 4: funny business

Here, I obtained _unique insights_ by taking the price data from the Traded table and plopping it into the Men's Debts table. I used the Items as an index to find rows that were in both sheets, kept those rows and got rid of the rest. 

The result is a much smaller Item list, since this is only the items that both servants and Indigenous consumers purchased.

<img style="max-width: 100%; height: auto;" alt="table4" src="https://github.com/user-attachments/assets/724e1f52-f261-42fe-8b3c-3821b817b302" />

I am now melding spreadsheets together! Have I attained "relational database"?

<img style="max-width: 100%; height: auto;" alt="database" src="https://github.com/user-attachments/assets/efea0ad3-c46e-477a-98fd-bb1f355c8368" />

This is only beginning to approach the goals of the project I set out with, and I could keep plugging away...

...but <a href="https://shrmpbzkt.github.io/york-factory-online/beyond2D"> the void </a> was calling me to go beyond the spreadsheet.
