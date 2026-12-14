---
title: I tried to do Transcription with Vision-Language-Models
layout: default
---
# First I obtained my files
I did a nifty little thing with regular expressions and python to generate a list of URLs I needed to download<a href="https://colab.research.google.com/drive/1FwkT_SlSG2gJpjQ9yS9QT9b5TN5j8ZTI#scrollTo=xslDZQmADxDI"> in this Colab notebook.</a>

While this python script was overkill for the purposes of my small experiment, it would be useful in a scaled-up version of this project. I was inspired by <a href="https://programminghistorian.org/en/lessons/applied-archival-downloading-with-wget">Kellen Kurchinski's tutorial for downloading archival material</a> but needed to use some different tools for my purposes. Namely, regular expression capture groups.

I saved my urls in a .txt file and downloaded them with wget. This took an hour because of the low download speed I used in my command, but oh well.

# Then, I tried to do Transcription with Vision-Language-Models

It did not work.

I had high standards, as it was important for this project that I get near-perfect results.

<details style="color:darkred;">
  <summary>Here is a long description of why I think that is important featuring *ahem* ideas from the course readings.</summary>
     
<p>There are real affordances that come from the machine-learning-based ability to look at a gigantic corpus of information - "distant viewing" or "distant reading."</p> 

<p>In some applications, a fuzzy outline of what I am studying would be enough. If you can pile a ton of fuzzy outlines together into some kind of model, that will provide unique kinds of insights that you wouldn't see from closely looking at the thing itself in all its detail.</p> 

<p>But the HBC records are already an extreme abstraction of the world, where the meeting of multiple cultures has been reduced into fixed categories of items and transactions. Every word is a record of hundreds of unique items, not just one. If the word "bead" gets replace by "bread" just once, then all of the beads in an entire year - barley corn beads, wampum beads, venetian beads - they all could get completely erased. I focus on "painted calico shirts" in my research, items that have been erased from collective Canadian impressions of the past but are still represented in these books. I think they record something really important that isn't consistent with settler colonial mythology about what the fur trade was about. Cree traders were concerned with widening and strengthening their networks, and these shirts are a testament to the fact that their trade networks reached all the way to South Asia. </p>

<p>Every single item in these books has some kind of story like that, and the traces of them are already so scarce. I would hate to make something that bulldozes the details that another researcher would find important. </p>

<p>If I were using old-school OCR on type written account books there would be the abstract nature of the account books, and then on top of it the fuzziness of imperfect OCR. In something like letters or a novel this fuzziness might come out in the wash, but in this project errors would be amplified because each word stands for many things (and some digits might stand for 1000 things).</p>

<p>And then *on top of that* there is a whole other kind of fuzziness that comes from VLM transcription. The model needs to predict how I want to interpret an accountant's formatting choices- a visual language that is very different from the kinds of texts it might have been trained on.</p>

<p>On the vision side of things, <a href="https://direct.mit.edu/books/oa-monograph/5674/chapter/4361339/Distant-Viewing-Theory">Arnold and Tilton</a> suggest that vision models are doing a categorically different thing from something like topic modelling. The process of topic modelling is about reducing information to its most basic pieces and transmitting it to a human on the other side of the model, intact but recontextualized. Vision models, on the other hand, do a different kind of transformation: images are only meaningful as an assemblage of elements and some sort of meaning must be decoded (by the vision model) before information can be sent anywhere. In the case of transcription, I'm not sure if this is as applicable as it is in other applications of vision models. I am not asking the model to tell me which images have happy people in them, just to put things in the correct column. That is a kind of meaning I am comfortable having the computer decode if it consistently does it correctly. </p>

<p>The most serious errors in the VLM transcription seemed like they were coming more from the language model side of things. This fuzziness is not blurry, it is moldy. The problems don't manifest as blips in the data, like in Claude Shannon's model of communication, but instead as bizarre growths that are hard to detect. Language models - at least commercial chat-bot-based ones -  want to always present you with a pleasing answer, and this was consistent with the errors I ended up with. Unique words were turned into more common ones, numbers were replaced with ones that seemed more mathematically consistent, bumps were smoothed over. With the earlier problems I mentioned of small transcription errors representing big differences, these large, difficult-to-detect transcription errors would make my data basically meaningless.</p>

<p>In short, I already had structured data, so for my purposes I wanted an exact replica of elements of that data, not an approximation. 
</p>
</details><br>

## Thinking through the problems
I think it certainly *could* work. I experimented with Qwen, LightOnOCR, and Gemini.

Here is a really promising result I got from Gemini:

Input:
<img style="max-width: 100%; height: auto;" alt="ocrsample" src="https://github.com/user-attachments/assets/e2360d27-eb8e-457c-a4c1-c66f6ade975c" />

Output:
```

2
The Overwritten Invojce Continu[ed]

10/2 { Leather Look: Glasses rem:d 109 } ... numb[er] 12[1]
     { Ditto Rec'd . . . . . . . 12 }

10/2 { Ice Chissells remaines 1142 } ... 114[2]
     { Ditto Receiued . . . . . . }

10/2 { Hatchets small & great rem:d 2551 } . 2671
     { Ditto receiued . . . . . . 120 }

12/2 { Nett Lines remaines . 765 } . . 845
     { Ditto Receiued . . . . . 80 }

     { Kniues larg long rem:d 2397
     {        ditto receiued . 300
     {        small ditto rem:d 1130
     {        Larg Roach rem:d 1162
     {        ditto receiued . 120
12/2 {        small roach rem:d 1239 } . . 7707
     {        Ditto receiued . 150
     {        Jack ditto rem:d . 42
     {        Ditto receiued . 103
     { Jack w:th wood: handles rem:d 61
     { Ditto w:th box hafts rem:d 24
     { Kniues of seuerall sorts rem:d } 979

10/2 Romall Handkercheifes rem:d . . 99

11/2 { Scrapers remaines . 856 } . . . . 871
     { Ditto Receiued . . . . 15 }

11/3 { Sword blades remaines 330 } . . 342
     { Ditto receiued . . . . 12 }

11/3 { Larg powder hornes rem:d 1145 } 1268
     { Ditto receiued . . . . 60 }
     { small ditto remaines . . 63 }

11/3 { Ivory Combs remaines 1167 }
     { Ditto receiued . . . . . 24 } 1283
     { Box ditto remaines . . . 92 }
```
It's basically perfect.

But things broke down when I fed it too much stuff at once.
It gave me back things that looked like a transcription of my documents at first glance, but rows and columns and values were mixed up all over the place.

I tried using notebooks for LightOn and Qwen that Shawn made that break things up into little chunks and then feed it to a VLM, but they struggled to accurately transcribe even little chunks of my text. On top of that the errors seemed difficult to detect and fix - values in the wrong columns, extra digits, and hallucinated words. I am confident that between the right model and the right pipeline/prompts it could all work, but the learning curve felt a bit too steep and I wanted to save my messing around energy for something easier to learn.

### If I were to try to get this to work, here are some ideas:
- Do a first pass of a few documents to build up a dictionary of fur trade items.
- Make a data model using these items
- Make sure the OCR was split up into little chunks
- Figure out how to make it return a "structured output" that uses my already-established data model (this is something I read about, but I don't understand how it works)
- Add in some checks to make sure numbers are adding up (i.e. last year's "remaining in inventory" should carry over to the next year) and use those checks to fix mistakes manually


<details>
  <summary>I would also put some thought into what ethical and creative use of AI looks like in the context of a digitization project that aims towards decolonization.</summary>
     
<p>Some research notes from Nov 17 2026</p>
<p>"Just this past weekend I was learning about Kevin O'Leary's datacentre planned for Northern Alberta. The massive project's water use is being challenged by the Sturgeon Lake Cree First Nation, and I imagine this is harbinger of many more projects like this.</p>

<p>"Northern Indigenous groups often haven't faced the same extremity of pressure of settlement as groups to the south have (because climate), but they've instead faced industry - resource extraction, hydroelectric - that interferes with their treaty rights, and I can see the AI frenzy introducing a forceful new wave of industrial colonialism. The north is an attractive setting for these hyperscale data centre projects: low land cost, low energy cost, cold climate, lower population. Thinking about this makes my skin crawl.</p>

<p>"I have a healthy amount of luddic skepticism and I generally hate most things to do with AI. I hate the personal aversion to friction people develop with chatbots, I hate the political role of "AI" as a way to wave away social problems ("we can solve social problems by throwing computing power at them in the future"), I hate inelegant, resource-intensive solutions to simple problems. That said, Gemini is really really really good at OCR. In my situation of being a graduate student who can't hire an RA to do transcription for me, AI OCR is likely a pretty effective labour-saving tool that could make my life easier (if transcription is an important task).</p>

<p>"I started my history practice with research-inflected art projects, so I think about method in a poetic or aesthetic sense sometimes. Since my work focuses on early moments of Northern diplomacy and colonialism, I think extra sensitivity is required here. I don't think using a chatbot to do work for you sometimes is necessarily bad, and I know the computing I'm doing is a drop in the ocean. But since I have the luxury of experimenting and playing around with things, it's worth playing around with my negative feelings about it. It would be super cool to OCR a bunch of early HBC texts with computing power from a project that supports Indigenous sovereignty. It doesn't feel super cool to do it using Gemini."</p>
</details>



These are all very big things to figure out. Instead I decided to just <a href="https://shrmpbzkt.github.io/york-factory-online/transcription">do it the old-fashioned way</a>.
