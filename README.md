Monitoring Stack Installation (Node Exporter, Prometheus & Grafana)
  Project Overview

This repository contains detailed documentation on how to install and configure a basic Linux monitoring stack using Node Exporter, Prometheus, and Grafana.

The project focuses on explaining how monitoring tools work together, from collecting system metrics to visualizing them on dashboards.

Architecture
Server Metrics
     ↓
Node Exporter (9100)
     ↓
Prometheus (9090)
     ↓
Grafana (Dashboards & Alerts)

The goal is to help beginners and junior SRE/DevOps engineers understand how to effectively and efficiently install these tools and also how to intergrate them Alltogether.
Monitoring Tools Installation Documentation

Tools Covered
Node Exporter – Collects system-level metrics (CPU, memory, disk)
Prometheus – Scrapes and stores metrics
Grafana – Visualizes metrics using dashboards
systemd – Manages services
Ubuntu Linux – Target operating system

What This Repository Contains

Step-by-step installation documentation
Service setup using systemd
Prometheus scrape configuration
Grafana setup and data source integration
Practical notes based on real setup experience

Purpose
This project is intended for:
Beginners learning monitoring and observability
Aspiring SRE / DevOps engineers
Anyone looking to understand Prometheus-based monitoring


Author
Ojua Shalom
Aspiring SRE / DevOps Engineer
