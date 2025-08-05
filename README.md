# 📺 Netflix Movies Repository

A comprehensive collection and analysis of Netflix Movies. This repository includes movie data, insights, visualizations, and tools to explore content available on Netflix across various regions and genres.

## 📂 Repository Structure

netflix-movies/
├── data/ # Raw and cleaned datasets
├── notebooks/ # Jupyter notebooks for EDA and analysis
├── scripts/ # Python scripts for scraping or processing
├── visualizations/ # Charts and graphs
├── app/ # (Optional) Web app or dashboard
└── README.md # You're here!

Features:
Automatically detects and loads a CSV file from a ZIP archive
Removes duplicate rows
Strips whitespace from string fields
Fills missing values with "Unknown"
Converts all text columns to lowercase for consistency
