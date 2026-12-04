---
layout: post
title: 'Offre de stage : moteurs moléculaires'
---


# Thermodynamic Modeling of Power Production in Living Systems: Application to Molecular Motors

![Figure 1](/images/stage-moteurs-moleculaires-fig1.png){: width="700px"}

**Figure 1:** **a)** Thermodynamic machine working between 2 temperatures $$T_H$$ and $$T_F$$ [1]. **b)** Thermodynamic machine working at a fixed temperature $$T$$ between an energy source and a sink.

## Practical information

- 🏛️ **Laboratory:** [LIED](https://liedlab.net/), Université Paris Cité
- 📍 **Address:** 6<sup>e</sup> étage, bât. Lamarck, 35 rue Hélène Brion, 75013 Paris
- ✉️ **Contacts:** [martin.blot@etu.u-paris.fr](mailto:martin.blot@etu.u-paris.fr), [eric.herbert@u-paris.fr](mailto:eric.herbert@u-paris.fr), [christophe.goupil@u-paris.fr](mailto:christophe.goupil@u-paris.fr)

## Context

Molecular motors are a large family of biomolecules capable of producing directed motion. Unlike the classical Carnot engine, molecular motors operate at a fixed temperature $$T$$ and use a chemical free-energy difference $$\Delta\mu$$ to produce work. Stochastic physics is commonly used to describe such systems, often relying on a complex and highly specific formalism. Our aim is to describe these motors within a more intuitive thermodynamic framework.

Based on the stochastic formalism [2] and on an energy balance along the trajectories of individual molecules [3], we have shown that an out-of-equilibrium microscopic motor operating at an intensity $$v$$ between two chemical potentials $$\mu_+$$ and $$\mu_-$$, with $$\Delta\mu = \mu_+ - \mu_-$$, follows:

$$
\left\{
\begin{aligned}
\dot{Q}_+ &= \alpha \cdot \mu_+ \cdot v + B \\
\dot{Q}_- &= \alpha \cdot \mu_- \cdot v + R(v) \cdot v^2 + B \\
\mathcal{P} &= \Big[\alpha \cdot \Delta\mu - R(v) \cdot v\Big] \cdot v
\end{aligned}
\right.
\tag{1}
$$

where the incoming (resp. outgoing) energy flux $$\dot{Q}_+$$ (resp. $$\dot{Q}_-$$) are linked to the power produced $$\mathcal{P} = \dot{Q}_+ - \dot{Q}_-$$, with $$\alpha$$ the conversion coefficient, $$B$$ the basal consumption and $$R$$ the intrinsic resistance.

## Objectives

Building on this result, we plan to extend the study in multiple directions:

1. **A review of the experimental literature** on different molecular motors, to show that the relevant thermodynamic observables can be extracted and discussed.
2. **A model of muscle as an assembly (in series/parallel) of motors**, including the mitochondria as the ATP-regenerating stage and coupling ATP hydrolysis to oxidative phosphorylation, in order to connect microscopic parameters to macroscopic measurements.

## Profile sought

Depending on the profile of the intern(s), the internship topic can be more oriented toward Objective 1 or Objective 2, or even toward an original idea. An interest in the physics of living systems and familiarity with common programming languages such as Python are essential. A background in statistical physics is appreciated but not necessary, as the goal of the internship is to describe molecular motors in a framework that physicists from different fields, and even biologists, can appropriate.

**Continuation to a PhD** is possible, but not yet funded.

---

## References

1. Y. Apertet *et al.*, *Revisiting Feynman's ratchet with thermoelectric transport theory* (2014).
2. R. D. Astumian, *Irrelevance of the Power Stroke for the Directionality, Stopping Force, and Optimal Efficiency of Chemically Driven Molecular Machines* (2015).
3. U. Seifert, *Stochastic thermodynamics, fluctuation theorems and molecular machines* (2012).

<script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js" async></script>
