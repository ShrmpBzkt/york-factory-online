---
title: Beyond 2D
style: default
---
# A network?
I noticed that my data could be used to generate a weighted edgelist. There were two kinds of nodes, items and employees, and the amount spent could be a weight. I had a really hard time figuring out how to do this, and eventually Gemini gave me an answer that was totally different from anything I tried, but it worked perfectly. This is in the Colab Notebook. I tweaked it and exported it as a csv.

I took the csv file generated in the pandas notebook and opened it in <a href="https://networknavigator.jrladd.com/">Network Navigator</a>

I selected bi-partite, undirected, and weighted. My columns were called "guy" and "item."

This is a small dataset, but nonetheless a few seemingly meaningful connections stood out, though I don't really understand the math that goes on under the hood.

# Items

<img style="max-width: 100%; height: auto;" alt="force_layout_visualization" src="https://github.com/user-attachments/assets/c78edfab-6df5-4421-9bab-24309213f178" />

When I filtered to look only at the items, the strongest connection is between stockings and shoes. I think this means people who were buying stockings tended to also buy shoes.

This seems meaningful, however I think shoes and stockings are some of the most popular items in my dataset, so it might not mean much.

# Guys

<img style="max-width: 100%; height: auto;" alt="arc_diagram_visualization" src="https://github.com/user-attachments/assets/f2a0d2d2-d0c6-45f8-94c7-19655437231e" />

When I filtered to look only at guys, something interesting happened. I played around with the community resolution, and two "communities" were detected. The data contains men stationed at two forts - York and Sevearn. Nearly everyone from the Sevearn post was in just one of the communities. This is encouraging - the model is showing that there is more similarity between the material lives of people at Sevearn than between people at Sevearn and York Fort - something I would expect to see! 

(Not necessarily because of cultural preferences developing at Sevearn. Rather, they just didn't have all the same goods as York. With data from more years, you could probably start to see if different preferences were developing.)

# Another go

I had made a csv where I gave each item a "class" like "tobacco product" or "textile." I did some pandas shenanigans to get another edgelist of servant's consumption.

```
import pandas as pd

df = pd.read_csv("mens_debts.csv")

df3 = pd.read_csv("item_class.csv")

df4 = df.merge(df3, how= "inner", on = ["Item"])

df4 = df4.drop(columns=["Unit"])

df4 = df4.drop(columns = "Type")

# I hadn't noticed that I didn't put brackets, but it seems to have worked fine

edgelist = pd.melt(df4, id_vars=["Class","Item"])

df5 = edgelist.drop(columns= "Item")

df5=df5.fillna(0)

df5 = df5[df5["value"] > 0]

df5.to_csv("item_class_network.csv", index = False)

```
With this edgelist I generated this visualization

<img style="max-width: 100%; height: auto;" alt="force_layout_visualization (2)" src="https://github.com/user-attachments/assets/578c8ad2-fa2b-45f7-9ee3-916a545e3a5b" />

<p style="color:darkred;">This doesn't show that much, but it gives me some ideas about how something like this could be useful. For example, the thick edges coming away from tobacco products represent men who purchased way more than seems like a reasonable amount to consume on their own.
Do those men have other metrics in common? Were they involved in gifting and trade outside of standard company protocols? Did they purchase outdoors-gear indicating time spent away from the fort?</p>

<p style="color:darkred;">With more data, you could see if labourers bought the same things as tailors. You could see if living in the territory for several years made you more or less likely to buy from the company store. You could track institutional rationing policy (some years no men buy soap, suggesting they were instead rationed soap). You could see if someone was buying more of certain goods than they themself could consume (pointing to the development of relationships with Indigenous women/families?). There are a lot of possibilities!</p>

It was time to wrap up my experiment, but <a href="http://shrmpbzkt.github.io/york-factory-online/next">what would I do next</a> if I kept working on it?
