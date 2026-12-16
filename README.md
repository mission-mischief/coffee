# missionmischief-coffee

Flat JSON feed of US coffee shop locations for the Mission Mischief app. Covers Starbucks, Dunkin', Dutch Bros, Peet's Coffee, Tim Hortons, Caribou Coffee, and The Coffee Bean & Tea Leaf.

Served via GitHub Pages at zero cost:
```
https://mission-mischief.github.io/missionmischief-coffee/data/coffee.json
```

## How it works

A GitHub Action runs quarterly, querying the Overture Maps Places dataset via AWS Athena and writing the results to `data/coffee.json`. No backend required.

## Data Source

Location data is sourced from the **Overture Maps Foundation Places dataset**.

> Overture Maps Foundation. *Places Dataset*. https://overturemaps.org
> Backed by Amazon, Meta, Microsoft, and TomTom. Licensed under [CDLA Permissive 2.0](https://cdla.dev/permissive-2-0/).
> Queried via AWS Athena against the public Overture S3 release bucket.

## License

MIT © 2026 Loyal9 LLC
