# 🔍 Information Retrieval Course Projects

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![LLM](https://img.shields.io/badge/LLM-GenAI-8A2BE2?style=for-the-badge)

> **Course:** Information Retrieval
> **Status:** Complete

This repository documents a 4-phase journey through the architecture of search engines. It progresses from building fundamental data structures (Posting Lists) to implementing modern Retrieval-Augmented Generation (RAG) pipelines.

## 📂 Project Roadmap

| Phase | Topic | Key Concepts |
| :--- | :--- | :--- |
| **Phase 1** | **Boolean Retrieval** | Posting lists, Inverted Indices, Boolean logic queries (AND/OR). |
| **Phase 2** | **Ranked Retrieval** | Vector Space Models, TF-IDF scoring, Jaccard Similarity. |
| **Phase 3** | **Web Search Engine** | Web Crawling (Selenium), Indexing crawled data, Search implementation. |
| **Phase 4** | **Modern AI Search** | Recommender Systems, Large Language Models (LLM), and RAG. |

---

## 1️⃣ Phase 1: The Basics (Boolean)
**Goal:** Implement the low-level data structures required for a search engine.

**Features:**
* **Posting Lists:** Manages dictionary terms and their document occurrences for both English and Persian datasets.
* **Query Processing:** Handles standard Boolean queries to retrieve unranked document sets.

---

## 2️⃣ Phase 2: Similarity & Ranking
**Goal:** Move beyond "matching" to "ranking" by calculating how relevant a document is.

**Techniques:**
* **Jaccard Similarity:** Measures the intersection over union of query terms vs. document terms.
* **TF-IDF:** Implements *Term Frequency-Inverse Document Frequency* to weigh unique terms higher than common ones, allowing for vector-space ranking.

---

## 3️⃣ Phase 3: The Spider (Crawling & Indexing)
**Goal:** Build a mini search engine from scratch, starting with raw web data.

**Components:**
* **Crawler (`selenium.ipynb`):** A bot that navigates a target website (e.g., e-commerce product pages) to scrape titles, descriptions, and metadata.
* **Indexer (`indexing.ipynb`):** Tokenizes the scraped JSON data and builds an inverted index to make it searchable.

---

## 4️⃣ Phase 4: Recommenders & RAG
**Goal:** Apply modern Machine Learning and Generative AI to Information Retrieval.

**Modules:**
* **Recommender System:** Analysis of user/item interactions to suggest relevant content.
* **LLM Integration:** Direct usage of Large Language Models for query understanding.
* **RAG (Retrieval-Augmented Generation):** A hybrid pipeline that:
    1. **Retrieves** relevant context from the local dataset (the JSON files).
    2. **Augments** the prompt with this context.
    3. **Generates** a factual, grounded answer using the LLM.

## 🛠 Tech Stack

* **Core:** Python, Pandas, Numpy.
* **Web Scraping:** Selenium WebDriver.
* **NLP/AI:** Scikit-Learn (TF-IDF), LangChain (potentially for RAG), OpenAI/HuggingFace API.