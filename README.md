# Event-Driven Text Analytics & Transport Data Pipeline on GCP

A two-part cloud project built on Google Cloud Platform combining serverless 
text analytics with large-scale transport data analysis using BigQuery and 
Looker Studio.

## What this project does

**Part 1 — Serverless Text Analytics**
A Python text-processing pipeline (word frequency, sentence-start patterns, 
sentence-length statistics) deployed as an event-driven service on Google 
Cloud Run. Uploading a file to a Cloud Storage bucket automatically triggers 
analysis via Eventarc — no manual execution required.

**Part 2 — London Transport Data Analysis**
SQL analysis of the public London Santander Cycles dataset 
(`bigquery-public-data.london_bicycles.cycle_hire`, 24M+ records) in 
BigQuery, surfaced through an interactive Looker Studio dashboard and a 
second Cloud Run service exposing the insights via a simple web interface.

## Key findings

- **Hyde Park Corner** is the busiest station in the network, with 671,000+ hires
- Demand follows a clear commuter double-peak: ~08:00 and ~17:00
- Trip duration varies sharply by station type — short commuter trips vs. 
  80+ minute leisure rides at stations like Stewart's Road

## Architecture

- **Cloud Run** — serverless compute for both the text-analyser and the 
  BigQuery-backed dashboard service
- **Eventarc + Cloud Storage** — event-driven trigger for automatic file processing
- **BigQuery** — SQL analysis on the public cycle hire dataset
- **Looker Studio** — live-connected dashboard, two pages (location analysis, 
  time-series trends)
- **Flask** — lightweight web layer for both services

## Why Cloud Run

Serverless autoscaling means the system processes 100 files in roughly the 
same time as one file, and scales to zero (no cost) when idle. This removes 
the need to provision or manage servers manually.

## Tech stack

Python · SQL (BigQuery Standard SQL) · Flask · Google Cloud Run · Eventarc · 
Cloud Storage · Looker Studio

## What I'd do next

- Add authentication (IAM roles) before any production deployment
- Extend the dashboard with a redistribution recommendation model
- Add automated testing for the Flask endpoints
