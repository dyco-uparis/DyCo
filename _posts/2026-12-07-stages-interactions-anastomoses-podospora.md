---
layout: post
title: 'Internship offers: apex–hypha interactions and anastomoses'
---


# Apex–Hypha Interactions and Anastomoses in *Podospora anserina*

We offer two complementary internships on the self-interactions of the mycelial network of the filamentous fungus *Podospora anserina*. **Internship 1** analyses apex–hypha interactions statistically, in whole growing networks, and seeks an effective interaction law. **Internship 2** isolates individual encounters in microfluidic devices to resolve the kinematics of anastomoses (hyphal fusions). Both address the same questions with the same parameters (distance, angle, apex velocity, ages of the hyphae) and feed each other: Internship 1 provides the statistical signatures and candidate laws, Internship 2 tests them under controlled conditions. They can be carried out independently, but applications for both are welcome.

---

## Internship 1 — Nature and Law of Apex–Hypha Interactions

<table>
<tr>
<td valign="top">
<b>— LIED —</b><br>
<i>Université Paris Cité</i><br>
<i>6<sup>e</sup> étage, bât. Lamarck</i><br>
<i>35 rue H. Brion, 75013 Paris</i>
</td>
<td valign="top">
<b>Contacts:</b><br>
<a href="mailto:eric.herbert@u-pariscite.fr">eric.herbert@u-pariscite.fr</a><br>
<a href="mailto:mathieu.riviere@u-pariscite.fr">mathieu.riviere@u-pariscite.fr</a><br>
<a href="mailto:milica.tomasevic@polytechnique.edu">milica.tomasevic@polytechnique.edu</a>
</td>
</tr>
</table>

---

![Podospora anserina thallus and network construction rules](/images/fig1_podospora.png){: width="500px"}

**Figure 1:** **a)** Thallus of the model ascomycete *Podospora anserina* after 48 h of growth in isotropic and uniform conditions. The thallus is made of micrometric hyphae (typical diameter 7 µm) growing at their tip, which can branch and fuse to form a complex macroscopic network. **b–d)** Construction rules of the mycelial network: **b)** apical branching, **c)** lateral branching and **d)** fusion between two hyphae (anastomosis).

---

### Context

Filamentous fungi have colonized a wide diversity of habitats and play a major ecological role, notably in recycling organic matter. Among them, the ascomycete *Podospora anserina* is particularly well suited to laboratory experiments thanks to its easy culture, fast growth, short life cycle and asymbiotic lifestyle. Like all filamentous fungi, its vegetative body, the thallus, takes the form of a dense branching network: the mycelium (Fig. 1a). This network is made of microscopic, cylindrical and septate filaments, the hyphae, which explore the substrate, absorb nutrients and expand the organism. The mycelial network develops according to three rules:

- apical growth and apical branching of hyphae (Fig. 1b);
- creation of hyphae along existing ones (lateral branching, Fig. 1c);
- fusion of hyphae (anastomosis, Fig. 1d).

The same fundamental processes drive the development of very different networks, such as road, vascular or neural networks. In the literature, these simple local rules have mostly been considered passive, i.e. involving no feedback from the environment on the organism. Several observations nevertheless suggest an active adaptation of *P. anserina*: adaptation of biomass to the spatial distribution of nutrients, avoidance of competing organisms, or optimization of network connectivity. Apex–hypha interactions within the same individual could play an important role in the latter. In this internship, we propose to explore the interactions of *P. anserina* with itself during growth.

### State of the art and open questions

Chassereau *et al.* [[1]](#ref1) reconstructed all the apical trajectories from the growth dynamics of five *P. anserina* thalli. They fitted them with a Langevin model of the form

$$
\frac{d\mathbf{v}}{dt} = \gamma\,(v_\infty - v) + \eta + \mathbf{I}
\tag{1}
$$

where $\mathbf{v}$ is the apex velocity, $\eta$ a Gaussian noise and $\mathbf{I}$ the effect of interactions on the apex trajectory. To do so, they separated "free" hyphae from "obstructed" ones, i.e. those with biomass inside an angular sector ahead of the apex ($\alpha = \pi/2$, $r = 180~\mu$m).

Free hyphae are well reproduced by the model without interaction ($\mathbf{I} = 0$): growth is on average almost rectilinear around a Gaussian noise. For obstructed hyphae, the distribution of $\eta + \mathbf{I}$ departs strongly from a Gaussian: abrupt decelerations and brief reorientations are observed. This is the direct signature of an interaction term, $\mathbf{I} \neq 0$. However, the form of $\mathbf{I}$ has not been determined, and attractive and repulsive interactions cannot yet be told apart. Qualitatively, attraction seems to preserve velocity with a strong reorientation, whereas repulsion seems to slow down the apex with a weaker reorientation.

### Objectives and work plan

The main objective is to characterize the nature of the interactions (attractive or repulsive) and to propose an effective interaction law $\mathbf{I}$. We propose the following work plan:

1. **Isolate interaction events.** Decompose the distribution of $\eta + \mathbf{I}$ into a "free + constrained" mixture, or detect events individually as significant deviations from the reference dynamics.
2. **Classify each event** as attractive (approach, possibly anastomosis) or repulsive (avoidance, arrest).
3. **Identify the parameters controlling the sign and intensity of the interaction.** We will systematically test the influence of:
   - the apex–obstacle distance $d$ and angle $\theta$;
   - the apex velocity $\mathbf{v}$;
   - the age of the apex;
   - the age of the obstacle hypha, i.e. the time elapsed since it grew there, which tests the hypothesis of a diffusing chemical signal;
   - the relative age of the two hyphae.
4. **Derive a law.** Propose a form $\mathbf{I}(d, \theta, v, \text{ages})$ from simple hypotheses (potential, diffusive concentration field, threshold), then compare and select models against the data.
5. **Go back to the network.** Include the law $\mathbf{I}$ in a growth model to assess the influence of interactions on the macroscopic properties of the network: connectivity, anastomosis rate, loops, space coverage, robustness. The key question is whether self-interaction improves network connectivity.

Steps 1–3 are mostly numerical; steps 4 and 5 additionally require modelling skills with stochastic processes. Data and code are already available, so the internship can start directly with the analysis, without new experiments.

### Scientific environment

The internship will take place at LIED (Université Paris Cité), where É. Herbert and M. Rivière are based, with frequent exchanges with M. Tomašević at CMAP (École polytechnique). The intern will join a well-established multidisciplinary project, supported by the [ANR NEMATIC](https://dyco.lied.univ-paris-diderot.fr/ANR_NEMATIC/) project (2021–2025, PI É. Herbert, with M. Tomašević among its members). É. Herbert and M. Tomašević have already collaborated on *P. anserina* [[2]](#ref2), and the other works of the consortium (see the [project publications](https://dyco.lied.univ-paris-diderot.fr/ANR_NEMATIC/)) provide a solid basis for this project.

### Profile sought

M2 in applied mathematics, physics or quantitative biology. The topic requires being comfortable with stochastic processes and data analysis in Python.

---

## Internship 2 — Kinematics of Anastomoses in Microfluidic Devices

<table>
<tr>
<td valign="top">
<b>— LIED —</b><br>
<i>Université Paris Cité</i><br>
<i>6<sup>e</sup> étage, bât. Lamarck</i><br>
<i>35 rue H. Brion, 75013 Paris</i>
</td>
<td valign="top">
<b>Contacts:</b><br>
<a href="mailto:eric.herbert@u-pariscite.fr">eric.herbert@u-pariscite.fr</a><br>
<a href="mailto:mathieu.riviere@u-pariscite.fr">mathieu.riviere@u-pariscite.fr</a><br>
<a href="mailto:florence.leclerc@u-pariscite.fr">florence.leclerc@u-pariscite.fr</a>
</td>
</tr>
</table>

![Microfluidic device forcing hyphal crossings](/images/fig2_microfluidic.png){: width="500px"}

**Figure 2:** Microfluidic device designed to drive apical growth.

### Context

Anastomosis, the fusion of an apex with an existing hypha, is the only rule of mycelial growth that creates loops (Fig. 1d). When it occurs, the connectivity of the network is dramatically improved: the paths available for the redistribution of matter multiply, making the network more robust to perturbations. Yet fusion is not a trivial event: it requires the synchronized opening of two cell walls under a turgor pressure of about 4–5 bar, and fusing systematically at every encounter does not seem to be the optimal strategy, especially in the dense central regions of the thallus. An alternative is to let hyphae cross without fusing, which preserves space occupation while keeping a tree structure. Which encounters lead to a fusion, how fast, and with what consequence for connectivity remain open questions.

In whole thalli (Internship 1), encounters occur in a complex and changing environment, and white-light imaging cannot always distinguish a true fusion from a mere growth arrest. Microfluidics overcomes both limits: by confining hyphae in channels designed to force crossings, the geometry of each apex–hypha encounter is controlled and can be repeated many times. A proof of concept of *P. anserina* growth in microfluidic channels was obtained during the PhD of T. Chassereau.

### Objectives and work plan

The main objective is to characterize the kinematics of anastomoses and their success rate under controlled encounter conditions. We propose the following work plan:

1. **Design and fabricate channels** that force encounters between an apex and a target hypha, with tunable crossing angle, distance and timing.
2. **Image encounters** by combining white light and fluorescence (calcofluor white for the chitin wall, GFP for the nuclei), in order to discriminate true fusions from growth arrests and simple crossings.
3. **Measure the kinematics of each encounter**: approach velocity, deceleration, reorientation, delay before fusion. Compare these signatures with those extracted from whole thalli in Internship 1.
4. **Estimate the fusion rate** as a function of the encounter parameters: angle, distance, apex velocity, age of the target hypha and relative age of the two hyphae.
5. **Follow the connectivity process**: characterize how the connection is established after fusion, and provide fusion rates and rules to the network growth models of Internship 1, to assess which fusions matter for global connectivity.

### Scientific environment

The internship will take place at LIED (Université Paris Cité), where É. Herbert and M. Rivière are based. The microfluidic part will be carried out with C. Villard (LIED), an expert in microfluidics applied to the growth of filamentous fungi such as *Candida albicans*. The biological part (strains, culture, fluorescent labelling) will be conducted with F. Chapeland-Leclerc and G. Ruprich-Robert (CiTCoM UMR 8038, Université Paris Cité), specialists in the biology and genetics of *P. anserina*. The intern will join the same multidisciplinary consortium as Internship 1, built around the [ANR NEMATIC](https://dyco.lied.univ-paris-diderot.fr/ANR_NEMATIC/) project.

### Profile sought

M1/M2 in physics, biophysics or bioengineering, with a taste for experimental work (microfabrication, microscopy). Image analysis in Python is expected; no prior background in biology is required.

---

## References

1. <a id="ref1"></a>T. Chassereau, F. Chapeland-Leclerc, É. Herbert, *Direct evidence of apex–hypha interactions during vegetative growth of fungal thallus via comprehensive network and trajectory extraction*, R. Soc. Open Sci. **13**, 260671 (2026).
2. <a id="ref2"></a>L. Kuwata *et al.*, *Quantifying the impact of different forms of stress on fungal growth: an inference method based on high-resolution pictures of the mycelial network*, Theoretical Population Biology **172**, 14–33 (2026).
