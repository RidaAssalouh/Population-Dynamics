# Population Dynamics Simulation: Galton-Watson Processes

This repository contains a project on simulating population dynamics using **Bienaymé–Galton–Watson (BGW) processes**. The project explores different population growth regimes, survival probabilities, and the effect of random reproduction laws.

## Table of Contents

- [Introduction](#introduction)
- [Sub-critical Case](#sub-critical-case)
- [Super-critical Case](#super-critical-case)
- [Random Reproduction Law](#random-reproduction-law)

## Introduction

The BGW process is a stochastic model for population growth and extinction. Key features:

- Population starts with one individual.
- Each individual reproduces independently following a geometric distribution with mean `m`.
- After reproduction, all individuals die, and the next generation begins.
- Population at generation `n` is denoted `Xn`.

This project studies **sub-critical** (`m < 1`) and **super-critical** (`m > 1`) regimes and includes an extension to random reproduction laws.

## Sub-critical Case

In the sub-critical regime, extinction is likely:

- **Survival probability** `P(Xn > 0)` is estimated using:
  - Monte Carlo
  - Importance Sampling
  - Splitting method
- **Conditional distribution** of population size given survival is analyzed.
- **Trajectory visualization** of surviving populations.
- **Resource consumption**: probability that population exceeds a threshold.

## Super-critical Case

In the super-critical regime, the population tends to grow:

- Estimation of **undergrowth probability** `P(0 < Xn ≤ c^n)` using Monte Carlo and Importance Sampling.
- Visualization of undergrowth scenarios.

## Random Reproduction Law

Population growth in a **random environment**:

- Each generation may have a reproduction rate `m` (unfavorable) or `M` (favorable) with probabilities `1-p` and `p`.
- Survival probability and population trajectories are analyzed.

## Usage

The code is written in Python.