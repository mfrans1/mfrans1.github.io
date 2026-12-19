---
permalink: /
title: ""
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

# I'm Mees, a computational climate physicist

<div style="text-align: left;">
I like hard geophysical inverse problems. Right now that means a bayesian optimal estimator framework for short wave infrared satellite retrievals of trace gases like ammonia. But in the past it's included paleontological tomography, wind energy optimization, snow density forecasting, and invasive species management. Bridging the gap between observations and modelling is my thing, always interested in having a conversation!
</div>

<figure style="text-align: center;">
  <video controls autoplay muted loop style="width:100%; max-width: 800px;">
    <source src="../files/cover_timelapse.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
  <figcaption style="margin-top: 8px; font-style: italic; color: #555;">
    Timelapse of sunrise from the summit of Mount Washington, NH (March 12, 2025). Taken by me and my phone!
  </figcaption>
</figure>

# Highlights

Here is a showcase of some projects I am particularly proud of, you can read more about them by going to the [research](research.md) or [projects](projects.md) tabs on the website!

## Navier Stokes solver with Lagrangian Tracers for Distributed Memory Systems
Developed a navier stokes solver in C++ for distributed memory systems using MPI and domain decomposition. Implemented passive lagrangian tracers to follow the fluid flowfield.
<figure style="text-align: center;">
  <video controls autoplay muted loop style="width:100%; max-width: 800px;">
    <source src="../files/tracers_vort.MP4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
  <figcaption style="margin-top: 8px; font-style: italic; color: #555;">
    Simulation of a Microfluidic device. Left boundary is an inlet with a fixed pressure differential, right bottom half is an outlet, all other boundaries are walls. Vorticity field is illustrated. Flow is initialized with lagrangian tracers. 
  </figcaption>
</figure>

## Shortwave Infrared Spectroscopic retrieval of anthropogenic ammonia emissions
Developed an optimal estimation and matched filter retrieval pipeline for anthropogenic ammonia using a bespoke non-scattering atmospheric radiative transfer model using the HITRAN API for line absorptions (independently developed).
![ammonia plumes](../files/ammonia.jpg)
*Top figure is retrieval of anthropogenic ammonia plumes from a fertilizer facility in Uzbekistan.Bottom figure is retrieval of the same facility (and time) done by Balasus et al. Visually the retrievals are identical.*

## Full Waveform Inversion using Devito
Developed a seismic imaging tool using the finite difference DSL stencil for full waveform inversion. Generalizable for any 2D domains with bespoke acquisition geometry and optimization strategies. 
![starting model](../files/models.png)
*True model is illustrated on the right, with U-shaped acquisition geometry around the domain providing adequate illumination. Right shows the starting (a priori) model prior to inversion.*
![final model](../files/inverted.png)
*Comparison of true model (left) and final inversion model (right). Visually many of the key features were retrieved correctly.*

## Monte Carlo Hurricane Track Model with Markov Chains
Statistical hurricane forcasting tool utilizing synthetic hurricane track data to forecast hurricane tracks for 2005-2010. 
<figure style="text-align: center;">
  <video controls autoplay muted loop style="width:100%; max-width: 800px;">
    <source src="../files/output.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
  <figcaption style="margin-top: 8px; font-style: italic; color: #555;">
    Forecasting all hurricanes from 2005-2010 with the statistical model I developed. 
  </figcaption>
</figure>