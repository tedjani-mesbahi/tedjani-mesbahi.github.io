---
title: Battery management systems are about to change more in the next five years than in the last twenty, and the change will be driven by data, not by new equations
date: 2026-11-30
lang: en
summary: ENERGETIC, the Horizon Europe project coordinated by INSA Strasbourg and ICube, ended in August 2026. Fourteen partners from seven countries worked on a next-generation battery management system built on a data-rich digital twin. This post opens a series on what we learned.
cover: /uploads/news/2026-06-16-energetic-conference-finale-bruxelles.jpg
tags:
  - Battery management systems, Digital twin, Explainable AI, Battery ageing, Horizon Europe, Battery passport •
draft: false
---

For three years, the ENERGETIC project gave us a front-row seat to that shift. Coordinated by INSA Strasbourg and the ICube laboratory, this Horizon Europe research and innovation action ran from June 2023 to August 2026 and brought together 14 partners from 7 countries, from academic laboratories to industrial players such as EDF, Forsee Power, Capgemini Engineering and Typhoon HIL. Its question was simple to state and hard to answer: what would a battery management system (BMS) look like if it were built on a data-rich digital twin rather than on the simplified models that most systems still rely on today?

This article opens a series in which I will share what we learned, one lesson at a time.

## Why today's BMS are reaching their limits

Most battery management systems estimate a battery's state of charge and state of health with semi-empirical models, typically equivalent-circuit models, fed by a limited set of measurements: voltage, current and a few temperatures. These approaches have served the industry well. But they struggle with what matters most once batteries leave the lab: ageing under real, variable conditions, the gradual drift between cells, and the early signs of a safety problem.

These limits matter far beyond the vehicle. Batteries increasingly live several lives: first in transport, then in stationary storage. Each transition requires a reliable answer to one question, which current systems answer poorly: how healthy is this battery, really?

## What we set out to build

ENERGETIC addressed the problem at both the hardware and the software level.

On the hardware side, the consortium developed new sensing at cell level. Ultrasonic sensors were validated on commercial cells to track ageing and to estimate state of charge and state of health. Flexible distributed temperature sensors provide a thermal map of the cells rather than a few isolated readings. These sensors were brought together on a common, scalable platform designed to integrate with existing BMS.

On the software side, we combined multiphysics models, which simulate the electrical, thermal and chemical behaviour of the battery, with artificial intelligence. Transformer-based algorithms and hybrid LSTM architectures were developed for lifetime prediction, with mid-term results showing prediction errors below 1.5%. All of this feeds a cloud-connected digital twin equipped with predictive maintenance tools.

The guiding principle throughout was explainability. An estimate of state of health is only useful if an engineer, an operator or an insurer can understand why the system reached it, and act on it.

[https://www.scitepress.org/Papers/2026/142366/142366.pdf](https://www.scitepress.org/Papers/2026/142366/142366.pdf)

## A new tool for the long term

One of the project's most tangible legacies is a battery ageing platform at INSA Strasbourg, inaugurated in June 2026. With three cyclers, a climatic chamber and a safety cabinet, it can test up to 28 cells in parallel on real driving profiles such as WLTP and Artemis. Testing on realistic profiles rather than on idealised laboratory cycles is precisely what allows models to be trusted in the field.

![](/uploads/news/2026-06-01-plateforme-vieillissement-batteries.jpg)

The platform will outlive the project. It is now available for new research collaborations and for industrial partners who need to understand how their cells age under realistic conditions.

## Five lessons, five posts

Over the coming weeks, I will share one lesson per post on LinkedIn:

1. Why better sensors matter as much as better algorithms
2. What explainable AI really brings to state-of-health estimation
3. How a digital twin moves from the lab to real operating conditions
4. What it takes to turn research results into industrial tools
5. What coordinating a European consortium taught me

Each of these lessons comes from the work of a team. I am grateful to our partners across Europe, to my co-coordinator Ahmed Samet, and to the doctoral and postdoctoral researchers whose work made ENERGETIC possible.

![](/uploads/WIN_20260616_15_17_28_Pro.jpg)

## What comes next

ENERGETIC has ended, but the questions it opened have not. The digital battery passport becomes mandatory in the European Union on 18 February 2027 for electric vehicle, light means of transport and industrial batteries above 2 kWh. The data a passport should carry, and in particular a trustworthy state of health, is exactly the kind of information that a next-generation BMS can provide.

If you are working on battery ageing, safety or management, in industry or in research, and see a link with your own challenges, I would be glad to talk. The next European calls on batteries open in December, and the best consortia are built well before the deadlines.

_This project has received funding from the European Union's Horizon Europe research and innovation programme under grant agreement No 101103667._
