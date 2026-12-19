---
layout: archive
title: "Projects"
permalink: /projects/
author_profile: true
---

{% include base_path %}

{% for post in site.research reversed %}
  {% include archive-single.html %}
{% endfor %}

This is a collection of personal and volunteer projects that I’ve completed outside of formal research settings. Unlike the work featured in the Research section, these projects were not supervised or funded, nor were they conducted for academic credit. Instead, they reflect my own curiosity and drive to apply and expand my skills in data science through self-directed challenges and hands-on learning. If any of these projects interest you, I recommend looking at the github repos for more detail. 

## Full Waveform Inversion with Devito
I developed a readable 2D acoustic full waveform inversion (FWI) workflow built on Devito. The theory follows Virieux et al. (2017), An introduction to full waveform inversion. This project is still actively being worked on, but here are some preliminary results. 

Consider this entirely synthetic case, 10 gently undulating layers (1.6 to 3.6 km/s) with 4 circular anomalies as illustrated in the figure below. The initial model is a smooth gaussian filtered vertical profile of the edge, clearly missing the circular anomalies and undulating pattern we are interested in.

For adequate illumination, we have a rather ambitious aquisition geometry (following the example from Virieux et al.). Two boreholes are drilled at the left and right sides of the domain, spanning the full depth of the domain. Along these boreholes and along the top of the domain are sources and receivers (at a 1:1 ratio), 31 total.

Notice the approximate alignment of acquisition features and the model layers. This may cause aliasing errors.
![starting model](../files/models.png)
*True model is illustrated on the right, with U-shaped acquisition geometry around the domain providing adequate illumination. Right shows the starting (a priori) model prior to inversion.*
![final model](../files/inverted.png)
*Comparison of true model (left) and final inversion model (right). Visually many of the key features were retrieved correctly.*

The final inverted model resembles the truth fairly well, the surface undulating layers are captured decently, and the four circular anomalies are retrieved correctly. They agree with the truth both in location as well as (broadly) in magnitude. Illumination of the scene struggles more in the lower parts of the domain, consequently it appears the error is larger. In a virtual experiment like this one we could correct it with acquisition geometry along the bottom of the domain... though that would be unrealistic.

## VloeiStof - Python based Navier Stokes Tool
VloeiStof is dutch for "fluid".

Working with big CFD codes is a lot, steep learning curve and expensive to run. The idea of VloeiStof is to have a python based rapid prototyping tool. It solves the 2D incompressible navier stokes equations using Chorins projection methon. It uses a standard scientific python tech-stack, making it feel pretty familiar for most people. Check it out on my github! 
![design](../images/microfluidic_device_design.png)
*Example design of a microfluidic device for which we are interested in finding the flow field. Vloeistof is easily generalizable so rapid prototyping of devices like this is easy.*

Imagine we are designing a mirofluidic device like the one above. VloeiStof lets use simulate how fluid would flow through its geometry. Flow analysis estimates error around 1.23%! Pretty good for a lightweight tool! [Check out the repo!](https://github.com/mfrans1/VloeiStof)
![solution](../images/microfluidic_device_solution.png)
*Solved Flow field of the microfluidic device discussed.*


## Navier Stokes Solver and Distributed Memory Parallelization
<figure style="text-align: center;">
  <video controls autoplay muted loop style="width:100%; max-width: 800px;">
    <source src="../files/tracers_vort.MP4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
  <figcaption style="margin-top: 8px; font-style: italic; color: #555;">
    Simulation of a Microfluidic device. Left boundary is an inlet with a fixed pressure differential, right bottom half is an outlet, all other boundaries are walls. Vorticity field is illustrated. Flow is initialized with lagrangian tracers. 
  </figcaption>
</figure>
Built a parallel Navier-Stokes solver in C++ using MPI using domain decomposition and point-to-point communications. The solver uses a pressure projection method (Chorin projection): at each timestep, an intermediate velocity field is computed, the pressure Poisson equation is solved iteratively via Jacobi relaxation, and the velocities are corrected. The tricky part is doing this across a distributed domain as every Jacobi iteration requires boundary values from neighbouring processes, so non-blocking communications are overlapped with interior calculations to hide latency. The domain decomposition is self-optimising, the grid is divided into sub-domains as close to square as possible to minimise the boundary-to-area ratio and reduce communication overhead.

Tracer particles are stored as a double-linked list. As particles advect across MPI boundaries and ownership transfers between processes, nodes can be inserted and deleted in O(1) without reshuffling memory. The communication procedure serialises the relevant list nodes, ships them to the neighbouring process, and reconstructs them on the other side. Code was validated and scaled using HPC clusters at Imperial College London. 

## Monte Carlo Hurricane Track Model with Markov Chains
<figure style="text-align: center;">
  <video controls autoplay muted loop style="width:100%; max-width: 800px;">
    <source src="../files/output.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
  <figcaption style="margin-top: 8px; font-style: italic; color: #555;">
    Forecasting all hurricanes from 2005-2010 with the statistical model I developed. 
  </figcaption>
</figure>
This project applied 10,000 years of synthetic hurricane track data developed by the Royal Dutch Meteorological Institute to a statistical model aimed at forecasting hurricane tracks between 2005-2010. I developed a Monte Carlo hurricane track model with Markov Chains, applying the synthetic track data to construct the transition matrix. Synthetic track data makes such methods possible, considering the longest period of record for real recorded hurricane tracks would yield far too little data for a reliable transition matrix. Monte Carlo methods were applied, generating ensemble forecasts of Markov chains, approximating a distribution of hurricane tracks, allowing statistics like mean track and model spread to be calculated. This model was then applied to "forecast" all hurricane systems in the north atlantic between 2005-2010. From one single lat-lon initialization, the model is able to forecast the track of near-equator systems with surprising accuracy. Future work may involve analysis steps in forecasting, constraining the model with physical observations (500hPa geopotential), or expanding to other storm basins. 

## Benzie Conservation District Volunteer Data Science Project
![connections](../files/connections3.png)
*Summary of all the boater pathways between major Lakes in the region. Thickness of lines illustrates a high relative flow of boater movement.*

Invasive species pose a serious threat to freshwater ecosystems, yet the state of Michigan currently lacks the infrastructure to effectively assess and manage their spread. As part of the Benzie Conservation District’s long-term initiative to develop an aquatic invasive species (AIS) risk assessment for recreational boating and angling pathways in Benzie, Manistee, Grand Traverse, and Leelanau Counties, this project focused on cleaning and analyzing three years of in-situ boater movement data. The raw dataset, compiled from handwritten records collected at regional boat launches, was standardized using fuzzy matching with cosine similarity to align trip entries with the State of Michigan’s official GIS lake registry, resulting in an 89% successful match rate. A network analysis was then performed to identify high-risk transmission pathways between lakes, with interactive Folium maps used to visualize these relationships and inform spatial risk. The resulting insights contribute to ongoing efforts to model AIS spread and have been incorporated into grant proposals for congressional funding to support boat-washing stations and further research.
<figure style="text-align: center;">
  <div style="position: relative; width: 100%; height: 0; padding-bottom: 60%;">
    <iframe src="../files/connections.html" width="100%" height="600" style="border:none;">
    </iframe>
  </div>
  <figcaption style="margin-top: 10px; font-size: 0.9rem; color: #555;">
    Map illustrating frequent recreational boater and angler pathways (>3 occurances) between regional lakes in Northern Michigan. 
  </figcaption>
</figure> 

