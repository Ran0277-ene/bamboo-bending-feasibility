# Bamboo Bending Feasibility Check

This repository contains the programming logic for evaluating the feasibility of robotic bamboo bending.

The project focuses on using **Grasshopper C# scripts** to:
- Read predefined bamboo material parameters (from literature-based datasets)
- Analyze bending force requirements along extracted force lines
- Perform a feasibility check before robotic fabrication

## Project Context
This work is part of a design research project exploring **robotic bamboo bending** in architectural applications.
The feasibility check acts as an intermediate layer between:
- geometric force-line generation (Grasshopper)
- and robotic execution (industrial robotic arm)

## Main Components
- Grasshopper C# Script: material-based feasibility logic
- Input parameters: bending angle, moisture content, stiffness coefficients
- Output parameters: required force, risk level, bending permission flag

## Purpose
The purpose of this repository is to clearly document and version-control the **programming logic** used in the feasibility evaluation stage.
