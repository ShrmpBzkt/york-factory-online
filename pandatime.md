---
title: is this a relational database?
layout: default
---

I played around with my csv files in this <a href="https://colab.research.google.com/drive/17eR1ihmZmhKWyGz8P9TlBW13de3934b1?usp=sharing">Colab Jupyter notebook</a>. I used the Pandas and Matplotlib Python libraries to do most of the stuff I did.

# Getting used to Pandas and Matplotlib

Before I started on this notebook, I played around with my personal gym data to get a feel for these tools. That is the only interaction I have with spreadsheets in my day-to-day life. I know that data really well and I know what it means, so it was easy to know when changes I made screwed up my analysis. For example, changing null values to zeros resulted in my average bench press getting absurdly small - this showed me how null and 0 are not the same thing in a pandas dataframe.

<p style="color:darkred;">>After that, I played around with the HBC data. I ran into a lot of confusing issues that turned out to be because of a "/" in my numeric data. I only discovered this with Shawn's help. I somehow missed that in my small dataset that I manually transcribed, so that impressed upon me how important clean-up is when working with a larger amount of data. </p>

<h1 style="color:darkred;">
Process </h1>
<p style="color:darkred;">
I built up my toolkit through a couple youtube tutorials (<a href="https://www.youtube.com/watch?v=VXtjG_GzO7Q&t=2876s">Bro Code</a> and <a href="https://www.youtube.com/watch?v=TPivN7tpdwc&t=584s">Alex the Analyst</a>). Then, I googled issues as they came up, which was often. I ended up on stack overflow and in the documentation for pandas and matplotlib a lot. I found helpful answers in google's AI overview frequently (usually I just scroll past this, but I found when I was searching a new error message every few minutes, it was hard to ignore the easy answers, and they were often right.) If these sources weren't helpful, I asked the Gemini thingy that is built in to Colab. If I was just copying code from somewhere (Stack Overflow, Google AI overview, or Gemini), I tried to play around with the code a little so I at least knew what it was doing.</p>
<p style="color:darkred;">
I'm not used to having so many little questions that AI tools are actually helpful for, and it makes sense that AI answers are better for basic coding questions than they are at historical research. Language models have access to everything that happens online, and a lot of teaching and learning about coding happens online.</p>
<p style="color:darkred;">
Since I don't know the terminology of what I'm trying to do, AI suggested tools that would have been really hard to find on my own without building up a lot of background information (specifically, the pandas "melt" function). In the Pandas documentation, it explains "melt" as similar to "unpivoting" a table. I do not know what that means. I think that the documentation assumes that Pandas users are seasoned spreadsheet wizards who need a tool that is more capacious than Excel.</p>
<p style="color:darkred;">
I was really grateful to the YouTube tutorials, as they explained the tools without assuming that I have that background. I wouldn't even say that the YouTube tutorials were more basic, they just have a different target audience and therefor make different assumptions about what you already know.
</p>

# Some Outputs
This is all in the Colab notebook too.

## Table 1: just the data

I made a table showing the quantities of goods that were traded for beaver. I filtered to just return the top sellers.

<img style="max-width: 100%; height: auto;" alt="table1" src="https://github.com/user-attachments/assets/fe096df1-b6ab-4bce-97ec-1752e647a024" />

## Table 2: the data + math

I used Pandas to generate a new column in my dataframe that shows the total value (in Beaver) of goods purchased by Indigenous consumers.
This was a bit tricky, as I had two different columns with two different kinds of price conversions.

<img style="max-width: 100%; height: auto;" alt="table2" src="https://github.com/user-attachments/assets/ad972d3f-6979-4bc6-a7dd-10a3b7de0d33" />

## Table 3: a comparison

Here is the previous data plus the same items by quantity - you would get a totally different picture depending on how you looked at it.

<img style="max-width: 100%; height: auto;" alt="table3" src="https://github.com/user-attachments/assets/781b2001-91b3-468f-8f88-ad263442d321" />

## Table 4: Merged data

Here, I obtained _unique insights_ by taking the price data from the Traded table and plopping it into the Men's Debts table. I used the Items as an index to find rows that were in both sheets, kept those rows and got rid of the rest. 

The result is a much smaller Item list, since this is only the items that both servants and Indigenous consumers purchased.

<img style="max-width: 100%; height: auto;" alt="table4" src="https://github.com/user-attachments/assets/724e1f52-f261-42fe-8b3c-3821b817b302" />

I am now melding spreadsheets together! Have I attained "relational database"?

<img style="max-width: 100%; height: auto;" alt="database" src="https://github.com/user-attachments/assets/efea0ad3-c46e-477a-98fd-bb1f355c8368" />

This is only beginning to approach the goals of the project I set out with, and I could keep plugging away...

...but <a href="https://shrmpbzkt.github.io/york-factory-online/beyond2D"> the void </a> was calling me to go beyond the spreadsheet.
