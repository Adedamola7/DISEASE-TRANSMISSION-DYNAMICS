# Epidemic Model with Vaccination and Isolation Controls

This repository contains the implementation of an applied mathematical model for the transmission dynamics of an infectious disease such as COVID-19. The model incorporates vaccination and isolation as control strategies and is analyzed through numerical simulations using Python.

## Overview

The population is divided into the following compartments:

- Susceptible (S)
- Exposed (E)
- Vaccinated (V)
- Asymptomatic Infectious (A)
- Symptomatic Infectious (I)
- Isolated Infectious (Is)
- Recovered (R)

The model is formulated as a system of nonlinear ordinary differential equations (ODEs). Numerical simulations are carried out to study the progression of the epidemic under different intervention scenarios, including varying vaccination and isolation rates.

## Objectives

- To study the dynamics of infectious disease transmission using an applied mathematical framework  
- To investigate the effects of vaccination and isolation on disease spread  
- To compare epidemic outcomes with and without control measures  
- To analyze the sensitivity of infection dynamics to key control parameters  

## Methodology

- The model equations are solved numerically using R.
- Different control scenarios are simulated:
    - No control (no vaccination and no isolation)
    - Combined control (vaccination and isolation)
    - Varying vaccination rates
    - Varying isolation rates
- Time series plots are generated to visualize the behavior of each population compartment.

## Results Summary

- Vaccination significantly reduces the peak and duration of both asymptomatic and symptomatic infections.
- Higher vaccination rates lead to faster epidemic control.
- Isolation effectively reduces symptomatic infections but is insufficient alone due to the influence of asymptomatic carriers.
- A combined strategy of vaccination and isolation provides the most effective control of the epidemic.
