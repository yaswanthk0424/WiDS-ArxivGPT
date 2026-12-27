# Week1 - WriteUp

Here "close" means the angle between two vectors is small, i.e. they point in the same direction, so the cosine of the angle between them is close to 1. So the papers with the highest cosine similarity to the query are the most similar ones.

I tried 5 queries from different fields:

1. "federated learning with heterogeneous client data" - good. All 5 were federated learning papers, 3 of them about different data on different clients (client driven FL, personalized FL, Non-IID data). Top score 0.71.
2. "graph neural networks for node classification" - **weakest.** Only 2 of 5 matched. 2 were graph ML but not node classification (a social network dataset, GNN for images) and rank 3 was not about graphs. Lowest scores (0.55 to 0.60).
3. "gravitational waves from binary black hole mergers" - good. 3 of 5 were about binary black hole mergers, the other 2 were gravitational waves from neutron stars.
4. "topological insulators and edge states" - **best.** All 5 were about topological insulators, scores close together (0.67 to 0.69).
5. "dark matter direct detection experiments" - good. 3 of 5 were detection experiments. Rank 2 was an accelerator experiment and rank 5 was about dark matter in galaxies.

Why: queries 1 and 4 have specific terms that many abstracts use together (64 papers mention federated learning, 53 mention topological insulators), so all results were on topic. In 3 and 5 the model matched the broader topic, not the exact phrase: only 17 papers mention binary black holes, so neutron star mergers came up, and only 36 mention direct detection, so a galaxy paper came up. Query 2 was weakest because "neural networks" and "classification" are very common here and only 11 papers mention node classification. Scores are only a rough guide, the wrong rank 5 of query 5 still scored 0.65.