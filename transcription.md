
---
title: doing transcription
layout: default
---
I cut my losses with the OCR stuff and decided to just get myself some data to work with through brute force. I really scaled back my ambitions and just focused on a couple accounts from the 1689 account book that could be linked together.

I manually transcribed two spreadsheets containing data from the 1689 York Factory Account Book (HBCA B239/d/1): Men's Debts and For Beaver Traded. This 1689 data is what the rest of my experiment is based on.

<a href="https://pam.minisisinc.com/DIGITALOBJECTS/Access/HBCA%20Microfilm/1M665/B239-D-1.pdf">This is what the original 1689 accounts look like, for reference.</a>

These are my transcriptions:<br>
<a href="https://raw.githubusercontent.com/ShrmpBzkt/york-factory-online/refs/heads/main/assets/mens_debts.csv">
mens_debts.csv</a><br>
<a href="https://raw.githubusercontent.com/ShrmpBzkt/york-factory-online/refs/heads/main/assets/traded.csv">
traded.csv</a><br>
And a separate file of metadata that seemed useful (described below)
<a href="https://raw.githubusercontent.com/ShrmpBzkt/york-factory-online/refs/heads/main/assets/item_class.csv">
item_class.csv</a><br>

# Men's Debts are the record of company employee's purchases from the company store

They are recorded in quantity and value in pounds. I transcribed only the quantity and not the value. This was to avoid redundancy and to give myself a little puzzle later. (We will find a proxy for pounds spent later.)

<p style="color:darkred;">"Transcription" isn't the right word - I made a lot of transformational decisions in order to get this data into a manageable format. For example, buttons are recorded in Grosses and Dozens (units of 144 and 12). I decided to do away with the Grosses and just do dozens. But then I had to represent 4 buttons as 0.333 dozen. Lots of decisions were made, but I tried to make my data model as similar as possible to what seemed to be the data model of the 17th century accountant.</p>

So I started with this:

<img style="max-width: 100%; height: auto;" alt="Screenshot 2026-12-09 at 10 52 41 PM" src="https://github.com/user-attachments/assets/f48b8fa8-b5f1-4bb2-a29f-5a96a7c41f70" />

And ended up with something like this:

```
Item,Unit,Unit_Source,Peter_Bridges_York,Francis_Hildsley_York,
Moose Skin,qt,d-1,,2,
Brazil Tobacco,lbs,d-1,,,
Leafe Tobacco,lbs,d-1,,3,
...
```
...but with a lot more rows and columns.

# By Beaver Traded is the amount of goods traded to Indigenous consumers
Included here is also a helpful rate of exchange and totals in Made Beaver(MB), the HBC's imaginary accounting unit. The MB totals are a direct function of the quantities sold, and I didn't bother recording them (again, to give myself a little puzzle).

<img style="max-width: 100%; height: auto;" alt="Screenshot 2026-12-09 at 10 55 33 PM" src="https://github.com/user-attachments/assets/3530cc7f-1b08-41f1-85dc-f1176c4aebf3" />


Sometimes the exchange rate is at x per beaver. Sometimes its as beavers per x. I made a column for both so I didn't have to do too much math right now and could just transcribe.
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

A smarter way to handle the exchange rate would have been to make 2 columns called something like "exchange_item" and "exchange_beaver", and just input what is literally in the text. Then I would avoid doing any math at all while transcribing (and possibly making mistakes). Then the two columns could be mathed together later to make an exchange rate.

so
"39 shoes at 3 per beaver
10 lbs vermillion at 2 beavers per lb"

would be:

```
item, traded, ex_item, ex_beaver
shoes, 39, 3, 1
vermillion, 10, 1, 2 
```

<h1 style="color:darkred;">Trusting 17th century logic</h1>

<p style="color:darkred;">The process of manually transcribing the account books as csv's was really helpful for figuring out a data model and getting to know my source better. I couldn't wave any little theoretical problems away, and instead I had to actually do something when I was confronted with something like "duffels" in Traded but "blue duffels" in Men's Debts. I developed ways of double-checking information in other parts of the account book when there was a smudge, giving me more familiarity with how data was flowing around the book. I also developed a lot of confidence in the accountant. He seems to have been meticulous in his math and copying, and the numbers always add up. I ended up trusting the idiosyncrasies of the text: if he is recording something differently in different places, there is probably a reason. I didn't take many liberties when standardizing different entries.</p>

Since it seemed important to preserve original wording more often than not, I needed a way to smooth out the idiosyncracies:

# I made a spreadsheet to classify items

Leaving quirky wording intact meant that my data would be less useful. "7 long knives, 8 long jack knives and 20 box handle knives" is an odd lump of words and quantities that is hard to derive meaning from. "35 knives" is much more helpful. 

I created a third csv that tags each item with a "type" and a "class." This way I could preserve data for specific types of items while allowing for a way to view all the different kinds of knives as one "type" of item, or "tools" as a class of item.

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
