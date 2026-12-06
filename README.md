# Global-Analysis-of-Conflict-Related-Food-System-Disruptions-2024-2026

## Project Overview

This project investigates global conflict-related incidents affecting food systems using humanitarian incident data provided by Insecurity Insight. The analysis explores geographic distributions, temporal trends, reported perpetrator categories, and patterns of food-system disruptions.

## Dataset

Source: Insecurity Insight – Food Insecurity and Violent Conflict (FIVC)

Time period: 2024–2026

Records: 9,732 incidents

Original variables: 16

Data collection methodology: Open Source Intelligence (OSINT)

## Tools and Technologies

R

R Markdown

dplyr

tidyr

ggplot2

lubridate

openxlsx

stringr

scales

## Analytical Methods

Data cleaning and preprocessing

Missing-value and duplicate assessment

Exploratory data analysis

Geographic distribution analysis

Temporal trend analysis

Year-over-year comparison

Multivariate heatmap analysis

Percentage normalization

Small sample-size filtering

## Key Findings

The Occupied Palestinian Territory, Cameroon, and Ukraine accounted for approximately 51.2% of all reported incidents.

Food Supply was the most frequently reported standalone food-system impact category, accounting for 37.7% of all records.

Non-State Actors were the most frequently reported perpetrator category.

The Occupied Palestinian Territory recorded the largest absolute increase in reported incidents between 2024 and 2025, while Cameroon experienced the largest decline.

Food supply represented 51.5% of impact assignments associated with Non-State Actors and 55.0% associated with Vigilantes.

Food production represented 43.4% of impact assignments associated with Civilians and 42.2% associated with Foreign Military Forces.

## Methodological Considerations

A minimum threshold of 100 impact assignments was applied to the normalized heatmap to reduce potentially misleading interpretations arising from small sample sizes. All perpetrator categories were retained in the absolute-count analysis.

## Limitations

Potential reporting and geographic coverage biases associated with OSINT data.

Missing event descriptions and geographic coordinates.

Potentially incomplete reporting coverage for 2026.

Multiple food-system impacts may be associated with a single incident.

Descriptive findings do not establish causal relationships.

## How to Run

Clone or download this repository.

Install the required R packages.

Open the R Markdown file in RStudio.

Knit the report to HTML.

## Data Source and References

Insecurity Insight – Conflict, Hunger and Aid Security

Global Report on Food Crises 2024

United Nations Security Council Resolution 2417

## Project Type

Independent Data Analytics Portfolio Project
