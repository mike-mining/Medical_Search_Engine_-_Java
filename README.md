# Medical Search Engine - Java

This is elements of a University project that I completed when studying BSc Computer Science in 2012.
The crawler, Lucene integration, ranking implementations and GUI were written as a single application; the ranking comparison was the assessed core of the work.

A Java search Engine that ranks medical documents against a user query using three Machine Learning algorithms.

| Algorithm | Role |
|---|---|
| **TF-IDF** | Converts documents and queries into weighted term vectors |
| **Cosine Similarity** | Measures angle-based similarity between vectors |
| **K-Means Clustering** | Group related documents to apply a relevance boost |

---

```
src/
├── Search_Engine/
│   ├── Display.java            GUI entry point (main). Query box, algorithm selector, result list, menus.
│   ├── Input.java              Query validation and hand-off to Search.
│   ├── Search.java             Lucene query execution; dispatches to the selected ranking algorithm.
│   ├── tfidf.java              TF-IDF re-ranking.
│   ├── cosineSimilarity.java   Cosine similarity re-ranking.
│   ├── KMeans.java             K-Means clustering and cluster-based boost.
│   ├── Index.java              Indexing entry point (main). Corpus dir -> Lucene index.
│   ├── Crawl.java              Seed-site crawler: body/meta extraction, visit queue.
│   ├── findlink.java           Link extraction and URL exclusion rules.
│   ├── storage.java            Per-URL local file naming and creation.
│   ├── submitLink.java         "Submit Website" menu: emails a suggested URL.
│   └── Browse.java             Opens the chosen result in the default browser.
├── class diagram.JPG / .ucls   UML class diagram (ArgoUML source + export)
└── CD.PNG / CD.ucls            Additional design diagram (ArgoUML source + export)
```

---
