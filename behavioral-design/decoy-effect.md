# Decoy Effect

Adding an option that is plainly worse than one alternative but not another can shift preferences toward the alternative that beats it. Treat that as a risk to audit, not a reason to add a bad option.

## How to Add It

1. List the need each choice serves. A personal plan might cover one workspace, while a team plan adds shared permissions. Remove or redesign any plan that adds no meaningful trade-off for an identifiable audience.
2. Compare the same rows across plans: total price, limits, and key features. Recommend by need (“For teams that need approvals”) instead of implying one plan suits everyone.

## Copy-Ready Prompt

```text
Audit the [plans or options] in [product] for decoy effects. For each option, identify its intended user, unique value, total cost, and trade-offs. Flag options that exist only to steer users toward another choice. Propose a simpler comparison with equal access to all choices, a clear recommendation by use case, and a short usability test for decision quality.
```

## Check Before Shipping

- Can a tester explain why someone might legitimately choose each option?
- Do people with different needs find different suitable options without relying on a “recommended” badge?

Research: [Huber, Payne, and Puto, Adding Asymmetrically Dominated Alternatives](https://doi.org/10.1086/208899).
