# Cluster Sampling Design & Optimization Dashboard

## Project Overview
This repository contains an **R Shiny Application** developed as part of the *Asynchronous Assignment [R Shiny Development - Cluster]*. 

The application is a decision-support tool for survey designers. It simulates a **Cluster Sampling** methodology to estimate a population mean. It allows users to dynamically input population parameters and operational constraints to determine the optimal number of clusters, estimate sampling bias, and calculate the expected cost and time of the survey.

## Repository Structure
* **`app.R`**: The main R script containing the UI and Server logic for the Shiny application.
* **`Whitepaper_Cluster_Sampling.pdf`**:  A document detailing the methodology, formulas, and theoretical framework used in the app.
* **`README.md`**: Project documentation.

## 🚀 Features
The dashboard allows users to adjust the following parameters:

### 1. Sampling Parameters
* Total Clusters in Population ($N$) and Average Cluster Size ($M$)
* Population Standard Deviation ($\sigma$)
* Intra-class Correlation Coefficient (ICC)
* Confidence Level and Margin of Error

### 2. Operational Constraints
* **Cost Analysis:** Fixed costs per cluster vs. variable costs per unit.
* **Time Analysis:** Setup time per cluster vs. survey time per unit.

### 3. Outputs
* **Optimal $k$:** The required number of clusters to meet statistical significance.
* **Visual Design of Experiment:** A 2D spatial plot visualizing selected clusters vs. the total population.
* **Bias Table:** Estimates potential bias based on non-response rates.

## Installation & Usage

### Prerequisites
You need **R** and **RStudio** installed. The application requires the following R packages:
* `shiny`
* `ggplot2`
* `dplyr`

### Author Details -
**Diya Shah
CHRIST (DEEMED TO BE UNIVERSITY)**
