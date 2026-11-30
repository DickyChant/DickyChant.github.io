---
title: "From Rome to LEP"
date: 2026-11-30T00:00:00+01:00
author: "Sitian Qian"
description: "A drink at a CMS workshop in Rome, a detour to DELPHI data, and a new way to look at an old LEP measurement."
figure:
  file: "rome-table.jpg"
  alt: "Anime-styled photo of five friends around a round table, with raised glasses and shelves of wine bottles behind them."
  caption: "At our table in Rome, from left: Sang Hyun, Michael, Jingyu, Ang and me. Photo stylized by Gemini."
---

I have been wondering about something lately: do any of us still remember what we were drinking in Rome?

I mean the drink Sang Hyun, Jingyu and I had together during the CMS EXO workshop. Sang Hyun and I were meeting in person again after our brief overlap at CERN, while Jingyu and I were only just getting to know each other. So there was a little catching up, and a little getting acquainted.

We now have two papers out together, with Kyle Lee, Dietrich Liko and Ian Moult. I can give you both arXiv numbers. What we were drinking may require consulting my coauthors.

The slightly unexpected part is that these are papers about LEP. The experimental work that Sang Hyun, Jingyu and I have been doing uses DELPHI data recorded in 1994. Somehow, people who sat down together at a CMS workshop have ended up looking at collisions from another experiment, from another generation.[^italy]

Some coincidences in life deserve a toast. Our story started in Italy, the birthplace of the [Renaissance](<https://www.metmuseum.org/essays/the-rediscovery-of-classical-antiquity>), and somehow we ended up taking part in a small renaissance of our own in collider physics: finding a new way to ask an old question with data from LEP. LEP is hardly ancient Greece, of course.[^llm-time]

In our case, the subject is the forward–backward asymmetry of bottom production. This is one of those LEP measurements that keeps coming back into the conversation. It tells us something about the weak interaction, and the tension between the old bottom-quark result and other electroweak measurements has given us plenty of reasons to keep thinking about it.

The question sounds simple enough: how often does a bottom quark go forward rather than backward? The difficulty is that a bottom quark never arrives in the detector on its own. It becomes part of a hadron, and we have to decide how to recover its direction from what we actually see. The older measurements used carefully calibrated event axes and charge information to do this.

Our approach follows the bottom hadrons at their own directions. Count a hadron containing a bottom quark with one sign, and one containing an antibottom quark with the opposite sign. Look at how that signed count changes with angle. That is the basic idea of bottom flux.

So we are still interested in the old asymmetry, but we have changed the object we measure. Kyle and Ian’s [work on flavour-flux correlators](<https://arxiv.org/abs/2609.13366>) gives this a precise field-theory description. Our experimental task was to see how it could be made to work with the tracks, vertices and imperfect charge assignments of a real detector.

That last part took rather more explanation than the counting recipe suggests. We have to find the hadrons, estimate their directions and work out how often we assign the wrong sign. The data themselves help us calibrate the tagging, with simulation used for backgrounds and checks. With the 1994 sample and a simple tagger, we reached 10.6% relative precision on the bottom-hadron asymmetry.

{{< paper-figure file="bottom-flux.png" alt="Bottom flux versus polar angle measured with 1994 DELPHI data. Black points with error bars are mostly positive at forward angles and negative at backward angles. A red fitted curve crosses zero at 90 degrees." caption="The bottom flux measured in 1994 DELPHI data at 91.2 GeV. The black points show the data with statistical and calibration uncertainties. The red curve is the theoretical angular shape evaluated at the weak mixing angle extracted from these data." source="https://arxiv.org/html/2611.35105v1#S4.F2" credit="Figure 2 of our short paper" >}}

We wrote up the measurement and its electroweak interpretation in [a short paper](<https://arxiv.org/abs/2611.35105>), and the experimental details in [a longer companion](<https://arxiv.org/abs/2611.35115>). The old tension remains open. For now, we have a new observable that has made it all the way from a theoretical proposal to a measurement in data.

And those data were still there, usable after all this time. I find that rather moving. The DELPHI people kept the data, the software and the knowledge needed to understand them available for people who would come along much later. Dietrich[^vienna] put a lot of work into this with us, and we owe a big thank-you to Ulrich Schwickerath as well. Reconstructing something from the past is much easier when somebody has taken care of the record.

Having the record is one thing. Working with it today is another. Large language models made that part go much more smoothly for us: they helped us work through the legacy software and build a [modern framework around EDM4hep](https://arxiv.org/html/2611.35115v1#S4.SS3). We could work with the data and simulation in the same format, without reprocessing the original DELPHI events.

Perhaps that is enough of a renaissance for now: a familiar physics question, a new way to approach it, and a collaboration that took a slightly unexpected route from Rome.

As for the drink, I should probably ask the others. Between us, we might still be able to reconstruct that.

[^italy]: There is something rather Italian about this detour. [Florence](<https://whc.unesco.org/en/list/174>) gets to be the city we associate with the beginnings of the Renaissance; [Rome](<https://vive.cultura.gov.it/en/vittoriano/history/victor-emmanuel-ii-and-risorgimento-process>) became the capital of modern Italy centuries later. A story is allowed to end up somewhere different from where it began. Apparently, so is a physics collaboration.

[^llm-time]: Though on the timescale of large language models, maybe it’s not so far off.

[^vienna]: Dietrich is affiliated with HEPHY in Vienna, where Ang Li now works. Ang was also at our table in Rome, with Sang Hyun, Jingyu and me. The guest list is becoming easier to reconstruct than the drinks order.
