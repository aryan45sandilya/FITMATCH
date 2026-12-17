# Verify fit scoring with measurement pairs

For the code path behind this check, see the [walkthrough](fit-ranking.md).

1. From the repo root, install dependencies as documented and run `npm test`.
2. Read the fixture with a 100 cm chest and compare it with the case where a larger waist increases the recommendation. Note which measurements were held constant.
3. Compare how the tests classify a clear match using verified garment data and a match using demo data. Check that the result includes a supported confidence label.

## Expected result

Changing a relevant measurement can change the selected size. Verified garment evidence and demo data should lead to different confidence behavior.

## References

- [Fit engine examples](../src/api/src/engine/deterministic.test.ts)
