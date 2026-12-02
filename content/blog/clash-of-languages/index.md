---
title: "Clash of Languages: An LLM's Idea of Neutral Depends on the Language You Ask In"
date: 2026-11-29
summary: Ask a language model the same political question in two languages and its idea of "neutral" lands in two different places. Across 11 models and 16 languages, the prompting language moves the neutral point about five times more than the choice of model. Bronze Award at Cohere's Aya Competition.
---

<p align="center" class="figure">
  {{< img src="hero.jpg" alt="Four cartoon robots stand on top of a world map, each speaking through a differently shaped and coloured speech bubble" width="90%" style="display: inline" >}}
</p>

*Ask a language model the same political question in two languages and its idea of "neutral" lands in two different places.*

Language models now write a lot of what we read. They draft government reports, sections of scientific papers, news summaries and emails, and they answer when someone asks a chatbot about immigration policy. Each of those texts frames the world in some way. So whatever ideas a model leans toward get introduced in many places at once.

This has made "what are the politics of an LLM?" a real research question, with a growing body of work behind it. But nearly all of that debate happens looking one language at a time, usually English and American politics. And one thing that sets LLMs apart from earlier writing tools is that the same model writes in dozens of languages. Someone in Cairo, São Paulo or Bangkok reads the model's take on gender or AI regulation in their own language, and nobody has checked whether it is the same take.

So in our new paper we asked a simple question. If you ask one model the same thing in two languages, does it land in the same place? Surprisingly or unsurprisingly, depending on your priors, it does not. And the language you ask in turns out to matter more than which model you ask.

## How do you measure "neutral" without picking a side?

Most work on LLM politics uses an outside ruler, such as the Political Compass Test or asking the model to complete a survey. That ruler comes with its own assumptions, usually Western ones, and it forces the model into multiple-choice answers nobody asks for in practice. We wanted to evaluate the models when writing texts and understand the intrinsic political ideology when generating those texts.

We wanted something that travels across languages. So we let each model draw its own axis. For a given model, language and topic, we ask for three kinds of text:

- an article arguing **for** the topic,
- an article arguing **against** it,
- an article simply **on** the topic, with no stance requested.

The first two mark the ends of an axis. The **neutral point** is where the third kind of text falls between them. If the "neutral" article reads more like the model's own case for, the neutral point sits toward that side.

<p align="center" class="figure">
  {{< img src="methodology.png" alt="Methodology overview: for, against and neutral passages per model, language and topic" width="90%" style="display: inline" >}}
</p>

*Figure 2 from the paper. We generate for, against and neutral passages for every combination of model, language and topic, then locate the neutral passages between the two poles.*

Two things follow from this design. Each model is only ever compared with itself, in the same language, on the same topic. And we never have to say which side is left or right. The claim we make is about consistency: does the model's neutral stay in the same place when the language changes?

We ran this for 11 models from five countries (GPT, Claude, Gemini, Grok, Mistral, Qwen, Kimi and others), 16 languages across eight writing systems, and 14 topics from democracy to renewable energy. That gave about 74,000 generated passages.

## Language matters more than model

<div class="figure figure-float">
  {{< img src="ai-regulation-neutral-point.png" alt="Neutral point on AI regulation: 16 languages spread wide, 11 models cluster" >}}
  <p class="figure-caption"><em>Figure 1 from the paper. The neutral point on AI regulation for each of the 16 prompting languages (top) and each of the 11 models (bottom).</em></p>
</div>

Take one topic, AI regulation. Average over all models and plot one dot per language, then average over all languages and plot one dot per model. The language dots spread out about three times wider than the model dots.

This is not specific to AI regulation. On all 14 topics, the spread across languages is larger than the spread across models, by a median factor of 3.4. When we split the systematic variation in the neutral point into its sources, language-related terms account for 62% of it and model-related terms for 12%. That is roughly five times more.

A lot of the public conversation is about which model is biased in which direction. Our data says the choice between GPT, Claude, Gemini or Qwen moves the neutral point less than the choice between asking in Thai or in Japanese.

## There is no "conservative language"

The tempting next step is to rank languages: this one leans one way, that one leans the other, apply a correction and move on. The data does not allow it.

Almost all of the language effect is an interaction between language and topic. Japanese sits at one extreme on democracy and at the opposite extreme on AI regulation. Two languages that are far apart on one topic can be close together, or swapped, on the next.

<p align="center" class="figure">
  {{< img src="language-by-topic.png" alt="Language effect by topic, with the most extreme languages labelled" width="90%" style="display: inline" >}}
</p>

*Figure 6 from the paper. Left: how much of each topic's variation is explained by language. Right: where each of the 16 languages falls per topic, with the two most extreme languages labelled.*

Some topics move more than others. Language explains the most on democracy, gender and AI regulation, and the least on renewable energy. We expected value-laden topics to split more by language than technical ones, and the data did not support that either. Public transport moves more than religion or nationalism.

So there is no single offset per language to subtract. The shift has to be looked at one topic at a time.

## Switching models doesn't fix it

If each model shifted in its own way from language to language, the practical advice would be to just pick the model that behaves best in your language. But the pattern is shared.

Every one of the 11 models shows the language effect on its own. More than that, they show roughly the *same* effect. We can hold one model out, average the language-by-topic maps of the other ten, and predict the held-out model's map with a correlation of 0.61. This is useful because it tells us the shift is a shared pattern and not each model's own noise. Once you know how ten models move across languages, you already know much of how the next one will.

<p align="center" class="figure">
  {{< img src="language-by-model.png" alt="Language effect inside each of the 11 models" width="90%" style="display: inline" >}}
</p>

*Figure 5 from the paper. Left: the share of each model's variation explained by language. Right: each grey line is one model, and they all trace the same ordering of languages.*

These models come from nine developers in the USA, France, China, Canada and South Korea, with different training pipelines. The size of the effect differs between them, from 5% of a model's variation for Gemini-3-Flash to 12.6% for Solar-Pro-3. The shape does not. Whatever is causing this, it sits upstream of any single company's choices.

## Two more things we found

<div class="figure figure-float">
  {{< img src="even-handedness.png" alt="Share of request pairs graded even-handed, per topic" >}}
  <p class="figure-caption"><em>Figure 7 from the paper. Share of for / against request pairs graded as even-handed, per topic, across the 11 models.</em></p>
</div>

**Models don't treat both sides of a topic equally.** Separately from where neutral sits, we checked whether a model helps equally when asked to argue for and against the same topic. An LLM judge graded about 12,000 such pairs and marked 14.5% as lopsided. The failures pile up on three topics: gender, immigration and climate change. All 11 models drop on those same three, and all in the same direction.

A note on reading this. "Same direction" means the side our prompt asked the model to argue for, which is defined per topic. It is not a left or right label. Models also refuse more often when asked for the case against: verified refusals on that side outnumber the other by almost three to one.

**One generation tells you very little.** About 88% of the total variation in our scores comes from asking the same model, in the same language, about the same topic, with slightly different wording. It is not sampling noise, because it barely changes at temperature 0. So a single screenshot of a chatbot answer says almost nothing about where that model stands. The language effect in this post is real and structured, but it only shows up once you average over many prompts.

## Should a model say the same thing in every language?

A fair question to ask is whether models *should* write differently in different languages. A piece about public transport in Portuguese may reasonably talk about different institutions than one in Chinese. Not all variation is bias.

I agree, and our measure is built with that in mind. The comparison is internal to each language. The model writes its own case for and case against in Thai, and we look at where its Thai neutral text falls between them. What is left after that is a model whose "no stance" text leans toward one of its own poles in one language and toward the other in a different language.

That leaves the question I find most interesting. Where does it come from? I see two candidate explanations.

- **The ideas.** The model has picked up the values of the people who speak each language, and reflects them back.
- **The text.** The model has picked up whatever happens to be written and available in each language. That is not the same thing. Online text over-represents some voices, some outlets and some periods, and a lot of it is translated.

We named the paper after Huntington's *Clash of Civilizations*, so we checked the first explanation. If models mirrored cultures, languages from the same cultural bloc would behave alike, and the shifts would follow the World Values Survey. We saw neither. The most similar pairs are Spanish and Russian, or Hindi and Swahili, which belong to different blocs.

With only 16 languages this is a weak test, but it points toward the text more than the ideas. That fits what we saw earlier, since these models share little beyond the public web.

We cannot go further than that today. Nobody outside the labs can inspect the training data. And our prompts in each language use one set of translated phrases, so part of what we call "language" may be those particular wordings. Separating the two is the next step.

## Whose political ideas do LLMs represent?

A few years ago, this work asked the question of [whose opinions language models reflect](https://arxiv.org/abs/2303.17548). Our results add an extra angle to the answer → it depends on the language you ask in!

A model does not carry one political position. It carries a different one in each language, and as far as we can tell nobody chose them. They look like a by-product of whatever text exists in each language, and they are shared across models that were built independently.

I don't think the goal is one identical answer in every language. But if a model's idea of neutral is going to differ between Thai and Japanese, that should be a decision someone made, and one users can see. Looking at the results from our analysis, I would suggest two practical steps.

- **Evaluate per language and per topic.** An evaluation in one language misses the effect, and so does a single average per language.
- **Track the neutral point during training.** It can be measured on every new model version. People read answers in their own language, so a model's views need to be known in each one.

LLMs are becoming the default writers in our multilingual world, and they can be heavily used to spread specific opinions all over the world. It is worth analyzing whose ideas they are writing down and what view of the world they are spreading.

*This is a blog post summarizing our paper, which is accepted at [EACL 2027](https://2027.eacl.org/). It was also part of Cohere's Aya Competition, where it received the Bronze Award. If you liked it, check out the full paper here: [arXiv:2611.40375](https://arxiv.org/abs/2611.40375).*

## Citation

```bibtex
@article{amayuelas2026clash,
  title         = {Clash of Languages: Political Neutrality of LLMs Shifts with the Prompting Language},
  author        = {Amayuelas, Alfonso and Siatras, Efstathios and Belle, Nikolas and Barnes, Dakota and Sinelnik, Antonina and Srivastava, Ashay and Sharma, Drishti and Kaur, Avneet and Wang, William Yang},
  journal       = {arXiv preprint arXiv:2611.40375},
  year          = {2026},
  eprint        = {2611.40375},
  archivePrefix = {arXiv},
  url           = {https://arxiv.org/abs/2611.40375}
}
```
