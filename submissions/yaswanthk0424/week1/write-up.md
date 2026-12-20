# Week1 - WriteUp

Here "close" means the angle between two vectors is small, i.e. they point in the same direction, so the cosine of the angle between them is close to 1. So the papers with the highest cosine similarity to the query are the most similar ones.

I tried 5 queries around Stokes theorem:

1. "Stokes Thoerem" - bad. Only 1 of top 5 was about Stokes theorem, the rest were Navier-Stokes / fluid papers.
2. "Multivariable Calculus Stokes Thoerem" - bad, same problem (Stokes flow papers).        "Multivariable Calculus" did not help (idk why).
3. "Stokes theorem differential forms manifolds" - best. Got the differential forms textbook and the nonabelian Stokes paper at the top, rest were differential geometry papers. Scores were also higher (0.53 to 0.60).
4. "Stokes theorem Maxwell equations electromagnetism" - **highest score (0.62), but nothing matched!!**. The EM words dominated the query.
5. "generalized Stokes theorem chains homology" - okay. Mostly homology papers, the Stokes paper came at rank 3.

Why: the model matches the overall topic of the query, not the exact word. Seems like "Stokes" alone mostly means fluid mechanics in this datase. Adding context words (forms, manifolds) fixes the meaning of Stokes, but too many context words (query 4) shift the topic away from it. The dataset is only 20k papers, so there may be very few papers actually about Stokes theorem.Stokes theorem is too old may be.