---
title: I tried to do Transcription with Vision-Language-Models
layout: default
---
# I tried to do Transcription with Vision-Language-Models
It did not work.

I think it certainly *could* work. I experimented with Qwen, LightOnOCR, and Gemini.

<a href="https://colab.research.google.com/drive/1FwkT_SlSG2gJpjQ9yS9QT9b5TN5j8ZTI#scrollTo=xslDZQmADxDI">One nifty little thing that did work was using regular expressions to generate a list of URLs to download, back when I thought I would be needing more than one document.</a>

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

But things broke down when I fed it too much stuff at once.
It gave me back things that looked like a transcription of my documents at first glance, but rows and columns and values were mixed up all over the place.


I tried using notebooks that Shawn made that break things up into little chunks and then feed it to a VLM, but the models those used couldn't do accurate transcriptions of even one chunk of my text. I am confident that between the right model and the right pipeline/prompts it could all work amazingly, but the learning curve felt a bit too steep and I wanted to save my messing around energy for something easier to learn.

I think something of a problem is that I doubt these models are used to deal with anything LIKE historical ledgers that aren't historical ledgers. There are important meta-textual squiggles and tables crammed into corners. It is a whole different task from writing letters or modern notes.


### If I were to try to get this to work, here are some ideas:
- Do a first pass of a few documents to build up a dictionary of fur trade items.
- Make a data model using these items
- Make sure the OCR was split up into little chunks
- Figure out how to make it return a "structured output" that uses my already-established data model
- Add in some checks to make sure numbers are adding up (i.e. last year's "remaining in inventory" should carry over to the next year) and use those checks to fix mistakes manually



<details>
  <summary>I would also put some thought into what ethical and creative use of AI looks like in the context of a digitization project that aims towards decolonization.</summary>
     
<p>Some research notes from Nov 17 2026</p>
<p>Just this past weekend I was learning about Kevin O'Leary's datacentre planned for Northern Alberta. The massive project's water use is being challenged by the Sturgeon Lake Cree First Nation, and I imagine this is harbinger of many more projects like this.</p>

<p>Northern Indigenous groups often haven't faced the same extremity of pressure of settlement as groups to the south have (because climate), but they've instead faced industry - resource extraction, hydroelectric - that interferes with their treaty rights, and I can see the AI frenzy introducing a forceful new wave of industrial colonialism. The north is an attractive setting for these hyperscale data centre projects: low land cost, low energy cost, cold climate, lower population. Thinking about this makes my skin crawl.</p>

<p>I have a healthy amount of luddic skepticism and I generally hate most things to do with AI. I hate the personal aversion to friction people develop with chatbots, I hate the political role of "AI" as a way to wave away social problems ("we can solve social problems by throwing computing power at them in the future"), I hate inelegant, resource-intensive solutions to simple problems. That said, Gemini is really really really good at OCR. In my situation of being a graduate student who can't hire an RA to do transcription for me, AI OCR is likely a pretty effective labour-saving tool that could make my life easier (if transcription is an important task).</p>

<p>I started my history practice with research-inflected art projects, so I think about method in a poetic or aesthetic sense sometimes. Since my work focuses on early moments of Northern diplomacy and colonialism, I think extra sensitivity is required here. I don't think using a chatbot to do work for you sometimes is necessarily bad, and I know the computing I'm doing is a drop in the ocean. But since I have the luxury of experimenting and playing around with things, it's worth playing around with my negative feelings about it. It would be super cool to OCR a bunch of early HBC texts with computing power from a project that supports Indigenous sovereignty. It doesn't feel super cool to do it using Gemini.</p>
</details>

These are all very big things to figure out. Instead I will <a href="https://shrmpbzkt.github.io/york-factory-online/transcription">do it the old-fashioned way</a>.
