# How the fit engine ranks sizes

The recommendation service passes profile measurements and size data to a deterministic scoring engine. The engine compares multiple dimensions against fit tolerances and uses measurement weights to rank candidate sizes. A larger waist can change the result even when the chest measurement stays the same.

Confidence describes the available evidence for a recommendation. The tests distinguish verified garment data from demo values and compare garment-level data with a general brand chart. When presenting a result, use the recommended size and its explanation together.

## Source files

- [Recommendation service](../src/api/src/services/recommendations.ts)
- [Deterministic scoring engine](../src/api/src/engine/deterministic.ts)
- [Recommendation endpoint](../src/api/src/routes/recommend.ts)
