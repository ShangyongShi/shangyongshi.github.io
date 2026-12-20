---
layout: page
permalink: /research/index.html
title: Research

---

<style>
.fig-right { float: right; width: 38%; margin: 0.3em 0 1em 1.5em; }
.fig-right img { width: 100%; height: auto; }
.fig-right figcaption { font-size: 0.8em; line-height: 1.3; color: #666; margin-top: 0.3em; }
.fig-full { margin: 1em 0; }
.fig-full img { width: 100%; height: auto; }
.fig-full figcaption { font-size: 0.8em; color: #666; }
.project { overflow: auto; margin-bottom: 1.8em; }
.project-links { font-size: 0.9em; }
.todo { display: none; }  /* unfinished bits hidden; use  background: #fff3b0;  to show them */
@media (max-width: 600px) {
  .fig-right { float: none; width: 100% !important; margin: 0.5em 0 1em 0; }
}
</style>


Latest Update: December 19, 2026

Weather and climate are energy-driven cycles of the Earth system. My research asks how energy and radiation shape **whether precipitation falls as rain or snow**, how **regional hydroclimate varies and changes**, and how we can **represent these processes better in Earth system models**. I combine surface and satellite observations, land surface modeling, theory, and AI tools.

**Research themes:**

1. [Precipitation phase: physics, prediction, and impacts](#theme-1-precipitation-phase-physics-prediction-and-impacts)
2. [Hydroclimate variability, extremes, and tipping points](#theme-2-hydroclimate-variability-extremes-and-tipping-points)

---

## Theme 1: Precipitation Phase: Physics, Prediction, and Impacts

Whether precipitation reaches the ground as rain or snow determines if water is released right away or stored in a snowpack, and it shapes hazards such as rain-on-snow floods and freezing rains. Surface-based rain–snow partitioning methods have hit a performance ceiling near freezing. My work moves from **observing** how phase is changing, to **improving** how we predict it, to **quantifying** what that means for snow and water resources.

<div class="project" markdown="1">


### Global patterns and trends in rain–snow partitioning

<figure class="fig-right" style="width:36%">
  <img src="/research/figures/web/sepetrend_map_confs.jpg" alt="Trends in the snow event to precipitation event ratio">
  <figcaption>Trends in the snow-event-to-precipitation-event (SE/PE) ratio.</figcaption>
</figure>


**Question:** How is the share of precipitation falling as snow changing around the globe, and why is it more sensitive to warming in some places than in others?

**Approach:** Land weather stations and ocean ship reports (Shi & Liu, 2021); CloudSat CPR and GPM DPR satellite observations (Shi et al., in revision).

**Key findings:**

- Trends in the SE/PE ratio depend on latitude: **decreasing in the low-to-mid latitudes, small or increasing in the high latitudes**.
- From satellite data, I mapped the global rain–snow partitioning temperature. **Land–ocean contrast, humidity, elevation, and terrain variability** shape where the snow-to-precipitation ratio is most sensitive to warming. 

<p class="project-links">📄 <a href="https://doi.org/10.1038/s41598-021-97451-9">Shi & Liu, 2021, <em>Sci. Rep.</em></a> · 📄 Shi, Liu & Zaitchik, <em>WRR</em> (in revision)</p>

</div>

<div class="project" markdown="1">


### EnergyPhase: rain–snow partitioning using atmospheric energy

<figure class="fig-right" style="width:28%">
  <img src="/research/figures/web/EnergyPhase.jpg" alt="Schematic of the EnergyPhase method">
  <figcaption>The EnergyPhase method.</figcaption>
</figure>


**Question:** Can information about the atmosphere above the surface break the accuracy ceiling of surface-only rain–snow methods?

**Approach:** I developed **EnergyPhase**, which computes melting and refreezing energy from temperature and moisture profiles from IGRA soundings and NCEP ADP surface station measurements. 

**Key findings:** EnergyPhase improves rain–snow classification at North American stations, **especially when there is a near-surface temperature inversion**. The scheme works for both satellite precipitation retrievals and land surface or hydrological models.

<p class="project-links">📄 <a href="https://doi.org/10.1029/2023JD040030">Shi & Liu, 2024, <em>JGR: Atmospheres</em></a> · 💻 <a href="https://zenodo.org/records/15033215">Zenodo</a> · <a href="http://github.com/ShangyongShi/PhaseClassification">GitHub</a></p>

</div>

<div class="project" markdown="1">


### Does atmospheric information improve snowfall estimates?

<figure class="fig-right" style="width:34%">
  <img src="/research/figures/web/Shi2026_GRL_Figure2.jpg" alt="Meteorological regimes where the atmospheric profile based PPM achieve the largest improvements">
  <figcaption>Meteorological regimes where the atmospheric profile based PPM achieve the largest improvements</figcaption>
  <img src="/research/figures/web/Shi2026_GRL_Figure4.jpg" alt="West-East contrast">
  <figcaption>Bias reduction is related to atmospheric profile types</figcaption>
</figure>


**Question:** Beyond classifying single events, does profile information reduce bias in snowfall amounts across the continent?

**Approach:** I compared EnergyPhase and other profile-based schemes against the surface-only partitioning methods widely used in hydrological and land surface models over CONUS, using the CONUS404 data.

**Key findings:**

- Atmospheric information **reduces both the magnitude and the spread of the bias** in the snow-to-precipitation ratio, especially in warm, moderate-to-dry months and in cold, wet months.
- Three EnergyPhase implementations performed best. The gains are largest where near-surface melting or melting–refreezing profiles are common, which **explains differences between the western and eastern U.S.**

<p class="project-links">📄 <a href="https://doi.org/10.1029/2026GL124626">Shi, He, Abolafia-Rosenzweig & Zaitchik, 2026, <em>GRL</em></a></p>

</div>

<div class="project" markdown="1">
### From snowfall to snowpack: impacts in the Noah-MP land surface model


**Question:** How does uncertainty in rain–snow partitioning carry into simulated snowpack and summer water availability?

**Approach:** I implemented EnergyPhase in **Noah-MP** and ran HRLDAS using CONUS404 forcing for water years 2013-2018.

**Early results:** A higher peak snow water equivalent (SWE) from better partitioning **does not always mean a longer snow season**. This points to more complex effects on snowmelt. 

<p class="project-links">🎤 AGU 2026 (oral) · NCAR RAL Research Roundup 2026 · 📄 Shi et al., in preparation</p>

</div>

<div class="project" markdown="1">
### Satellite snowfall retrieval and validation


<figure class="fig-right">
  <img src="/research/figures/web/Jeoung2022_graphical_abstract.jpg" alt="Graphical Abstract">
  <figcaption>Graphical abstract of the novel snow validation method over complex terrains</figcaption>
</figure>


**Question:** How can we retrieve and validate snowfall from space, especially over mountains?

**Approach and findings:**

- At NOAA/UMD CISESS, I worked on improving the machine learning algorithm for **orographic snowfall retrieval from passive microwave sensors**, NOAA20. 
- We developed a new way to **validate satellite snowfall retrievals against ground point measurements**. We applied the elevation dependence of snowfall rates, and conducted elevation corrections before computing the gridded snowfall rates. 

<p class="project-links">📄 <a href="https://doi.org/10.3390/rs14030434">Jeoung, Shi & Liu, 2022, <em>Remote Sensing</em></a> · 🎤 JPSS Hydrology Initiative Telecon, 2024</p>

</div>

<div class="project" markdown="1">


### Urbanization and the cold-season snow-to-rain transition

Question: will urban heat island affect precipitation phase?

Approach: PRISM surface temperature, moisture, and precipitation. Match with station observations. Use the city definition data in Sui et al. (2024) 

Preliminary results:

- urban rings are warmer and drier than rural rings.
- With the closest rural ring at 0–2 °C, urban probability of liquid precipitation is 9–10% higher in precipitating hours, 

<p class="project-links">📄 Liu, Sui, Shi & Cho, in preparation</p>

</div>

---

## Theme 2: Hydroclimate Variability, Extremes, and Tipping Points

At climate scales, I use statistics, energetic theory, reduced-order models, and AI to understand **why regional precipitation varies and how it responds to forcing**.

<div class="project" markdown="1">


### Energetic regimes of regional precipitation change

**Question:** Why does regional precipitation respond so differently to the same climate forcing?

**Approach:** An energy budget framework that splits precipitation changes into contributions from **atmospheric diabatic cooling (dQ)** and **dry static energy divergence (dH)**.

**Key findings:** Atmospheric moisture and land surface aridity decide which term matters most. Over dry land, long-term precipitation trends are driven mainly by local diabatic cooling. In moist regions such as the tropical oceans, local moist convection dominates. A transitional regime lies in between, and at monthly scales the roles of dH and dQ shift with the seasons across monsoon regions. 

<figure class="fig-full">
  <img src="/research/figures/web/Shi_Zhang_graphical_abstract.jpg" alt="Energetic regimes of regional precipitation change">
  <figcaption>Graphical abstract</figcaption>
</figure>


<p class="project-links">📄 Shi & Zhang, in preparation</p>

</div>

<div class="project" markdown="1">


### Tipping points in monsoon systems

<!-- TODO: add WAM figure here (copy a <figure class="fig-right"> block) -->

**Question:** Could the West African state shift abruptly under changes of external forcing or internal feedbacks?

**Approach:** I developed a **reduced-order model of the West African Monsoon** based on Zickfeld (2003), working with the JHU Applied Physics Laboratory and Columbia University. A sister model explores Amazon monsoon tipping.

<!-- **Key findings:** TO FILL -->

<p class="project-links">🎤 AGU 2026 (×2) · 📄 Shi et al., in preparation; Nie et al., in preparation</p>

</div>

<div class="project" markdown="1">


### Extreme rainfall and seasonal hydroclimate in Florida

**Question:** How much do extreme rain events shape seasonal rainfall variability?

**Approach:** I measured how extremes contribute to the mean, standard deviation, skewness, and kurtosis of seasonal rainfall over Peninsular Florida, and to the overall daily rainfall distribution, including ENSO years.

**Key findings:** Extremes matter **more in the dry season (winter and spring)** than in summer and fall, and ENSO modulates the tails of the winter and spring rainfall distributions.

<p class="project-links">📄 <a href="https://doi.org/10.1016/j.jhydrol.2020.125182">Shi & Misra, 2020, <em>J. Hydrology</em></a></p>

</div>

## Tools and Data

**Models:** Noah-MP, HRLDAS, NASA LISF · **Observations:** CloudSat CPR, GPM DPR, soundings, surface and ship reports, passive microwave (NOAA20) · **Computing:** Python, MATLAB, Fortran; NCAR Derecho, NASA Discover, JHU Rockfish

