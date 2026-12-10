---
title: doing transcription
layout: default
---
I cut my losses with the OCR stuff and decided to just get myself some data to work with through brute force.

I manually transcribed two spreadsheets containing data from the 1689 York Factory Account Book (HBCA B239/d/1): Men's Debts and For Beaver Traded.

# Men's Debts are the record of company employee's purchases from the company store

They are recorded in quantity and value in pounds. I only transcribed the quantity to avoid redundancy. (We will find a proxy for pounds spent later.)

"Transcription" isn't the right word - I made a lot of transformational decisions in order to get this data into a manageable data model. For example, buttons are recorded in Grosses and Dozens (units of 144 and 12). I decided to do away with the Grosses and just do dozens. But then I had to represent 4 buttons as 0.333 dozen. Lot's of decisions were made.

So we started with this:

<img style="max-width: 100%; height: auto;" alt="Screenshot 2026-12-09 at 10 52 41 PM" src="https://github.com/user-attachments/assets/f48b8fa8-b5f1-4bb2-a29f-5a96a7c41f70" />

And we ended up with something like this:

```
Item,Unit,Unit_Source,Peter_Bridges_York,Francis_Hildsley_York,
Moose Skin,qt,d-1,,2,
Brazil Tobacco,lbs,d-1,,,
Leafe Tobacco,lbs,d-1,,3,
...
```
...but with a lot more rows and columns.

# By Beaver Traded is the amount of goods traded to Indigenous consumers
Included here is also a helpful rate of exchange, and sometimes illegible totals in Made Beaver, the HBC's imaginary accounting unit.

<img style="max-width: 100%; height: auto;" alt="Screenshot 2026-12-09 at 10 52 41 PM" src="https://github.com/user-attachments/assets/921ab2ce-1d4d-4a37-b06b-aaec06d10530" />

<img style="max-width: 100%; height: auto;" alt="Screenshot 2026-12-09 at 10 55 33 PM" src="https://github.com/user-attachments/assets/3530cc7f-1b08-41f1-85dc-f1176c4aebf3" />


Sometimes the exchange rate is at x per beaver. Sometimes its as beavers per x. I made a column for both so I didn't have to do math right now and could just transcribe.
I got something like this:
```
Item,Unit,Traded,Standard_x_per_beaver,Standard_skins_per_x
Powder,lbs,3509.25,1,
Shott Colliver,lbs,1399.25,3,
Shott other sorts,lbs,5150.5,4,
Tobacco Brazil,lbs,812,0.5,
...
```
I didn't bother writing down the totals in beaver, since we should be able to calculate those from the exchange rate.

# I also made a spreadsheet to classify items

It seemed like it would muddy the waters to have different wording in each list. I tried to standardize it across the two csv's, but I also created a third csv that tags each item with a "type" and a "class." I thought this would be useful if I want to, say, know how many knives were sold but I don't care what kind of knives they were.

```
Item,Type,Class
Alchemy Spoons,Spoons,Tools
Allojar Shirts,Shirts,Clothing
Arrow Heads,Arrowheads,Tools
Awles,Notions,Tools
Bayes,Wool Yardage,Textiles
Beads,Beads,Notions
Bellmettle buttons both sorts,Buttons,Textiles
Black Hatts,Headwear,Clothing
Black Lead,Pigment,Adornment
Blankets ,Blankets,Textiles
```

Next was doing <a href="http://shrmpbzkt.github.io/york-factory-online/pandatime">freaky spreadsheet stuff with python.</a>
