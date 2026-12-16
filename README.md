# Dockerized Book Analysis

**A pandas analysis of book ratings, packaged so it runs the same anywhere.**

[![Build](https://github.com/mohamedojaheen/docker-book-analysis/actions/workflows/ci.yml/badge.svg)](https://github.com/mohamedojaheen/docker-book-analysis/actions/workflows/ci.yml) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## What it does

1. Loads `books.csv` from the public goodbooks-10k dataset.
2. Drops incomplete rows and keeps the useful columns.
3. Selects books by J.K. Rowling and ranks them by number of ratings.
4. Prints the top five and the average rating.

## Result

| Rank | Title | Ratings |
|---|---|---|
| 1 | Harry Potter and the Sorcerer's Stone | 4,602,479 |
| 2 | Harry Potter and the Prisoner of Azkaban | 1,832,823 |
| 3 | Harry Potter and the Chamber of Secrets | 1,779,331 |
| 4 | Harry Potter and the Goblet of Fire | 1,753,043 |
| 5 | Harry Potter and the Deathly Hallows | 1,746,574 |

**Average rating: 4.44.** Ratings measure popularity, not sales, and rows with any missing value are excluded.

## Container

```mermaid
flowchart LR
    B[jupyter/datascience-notebook] --> I[Image<br/>analysis.ipynb and books.csv]
    I -- :8888 --> U[Browser]
```

## Run it

```bash
git clone https://github.com/mohamedojaheen/docker-book-analysis.git
cd docker-book-analysis
docker build -t book-analysis .
docker run -p 8888:8888 book-analysis
```

Open the link printed in the terminal. To run without the browser:

```bash
docker run --rm book-analysis jupyter nbconvert --to notebook --execute --stdout analysis.ipynb
```

GitHub Actions builds the image and executes the notebook on every push.

## Files

| File | Contents |
|---|---|
| `analysis.ipynb` | The analysis |
| `books.csv` | Data |
| `Dockerfile` | Environment |

## Next steps

Pin the base image tag, parameterise the author, and add charts.
