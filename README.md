# DFT-Informed Machine Learning for Perovskite Band-Gap Prediction

## Overview

This repository presents a data-driven machine learning framework for predicting the electronic band gaps of perovskite materials using **density functional theory (DFT) calculations and materials data from the Materials Project database**.

The objective is to develop reliable machine learning models capable of predicting the band-gap properties of perovskite compounds from their chemical composition and material descriptors. By leveraging a large database of DFT-calculated materials properties, the workflow combines **first-principles computational materials science with machine learning** to enable rapid screening of candidate perovskite materials.

The approach is designed to reduce the computational cost associated with evaluating large numbers of materials using conventional DFT calculations while providing a systematic framework for identifying materials with targeted electronic properties.

## Workflow

The repository includes the following components:

* Retrieval and organization of **DFT-calculated perovskite data** from the Materials Project
* Data cleaning, filtering, and preprocessing
* Chemical and structural feature engineering
* Exploratory data analysis and visualization
* Machine learning model development and training
* Model optimization and hyperparameter analysis
* Cross-validation and independent test-set evaluation
* Prediction of band gaps for candidate perovskite materials
* Model performance assessment using appropriate statistical metrics
* Feature-importance and model-interpretability analysis

## Scientific Motivation

Perovskite materials exhibit highly tunable electronic and optical properties, making them promising candidates for **photovoltaics, light-emitting devices, photodetectors, and other optoelectronic applications**. However, exploring the vast chemical and structural space of possible perovskite compositions using DFT alone can be computationally demanding.

This project explores the use of machine learning as a complementary approach to DFT, where existing first-principles calculations are used to train predictive models capable of rapidly estimating band gaps for unexplored or computationally expensive material candidates.

## Data Source

The primary dataset is obtained from the **Materials Project**, which provides publicly available materials properties calculated using first-principles DFT methods.

## Goal

The overall goal is to establish an efficient **DFT + machine learning workflow for accelerated perovskite materials discovery**, enabling the rapid identification and screening of materials with desirable electronic properties for next-generation energy and optoelectronic technologies.
