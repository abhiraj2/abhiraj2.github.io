---
layout: page
title: "Match Cut"
importance: 5
status: ""
stack: [Python, FastAPI, Postgres, pgvector, React, TypeScript]
live: https://matchcut.theabhiraj.com
---

A movie recommender that finds films with the same feel, not the same plot, across about 100,000 films in any language. Likeness is an explicit, auditable score over plot, genre and keywords, director, cast, runtime and critical reception; only the plot signal comes from a model, a multilingual embedding stored with precomputed neighbours in Postgres. Each film opens a map of its nearest neighbours, every match says why, and the weights retune live.
