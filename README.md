# Dockerized Book Analysis

**A pandas analysis of book ratings, packaged as a Jupyter container.**

[![Build](https://github.com/mohamedojaheen/docker-book-analysis/actions/workflows/ci.yml/badge.svg)](https://github.com/mohamedojaheen/docker-book-analysis/actions/workflows/ci.yml) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

The notebook cleans the data, picks out the Harry Potter series, ranks it by number of ratings and reports the average rating (4.44).

## Run it

```bash
docker build -t book-analysis .
docker run -p 8888:8888 book-analysis
```

Open the link printed in the terminal.

## Data

`books.csv` comes from the public goodbooks-10k dataset.
