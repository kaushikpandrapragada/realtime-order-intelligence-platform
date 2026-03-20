# Real-Time Order Intelligence Platform

## Overview
A real-time streaming data platform that simulates large-scale order events, ingests them through Kafka, processes them in Databricks using Structured Streaming, handles late-arriving data, and powers an operational analytics dashboard.

## Architecture
Synthetic Event Generator -> Kafka -> Databricks Bronze/Silver/Gold -> Dashboard

## Key Features
- Real-time event ingestion
- Window aggregations
- Late data handling with watermarking
- Deduplication
- Dashboard-ready gold layer
- Scalable synthetic data generation

## Tech Stack
- Python
- Apache Kafka
- Docker Compose
- Databricks
- Delta Lake
- SQL
- Dashboard layer

## Project Status
Phase 1: Foundation
