# missionmischief-coffee — Repo Roadmap & Handoff Notes

## What This Repo Is

Brand location data for Mission Mischief — coffee shops.
Pulls from Overture Maps Places dataset via AWS Athena.
Serves flat JSON via GitHub Pages at zero cost.

Fetch URL:
```
https://mission-mischief.github.io/missionmischief-coffee/data/coffee.json
```

---

## Brands Covered

| Brand | Notes |
|---|---|
| Starbucks | Largest coverage, every city |
| Dunkin' | Heavy East Coast, growing nationally |
| Dutch Bros | West Coast heavy |
| Peet's Coffee | West Coast + select markets |
| Tim Hortons | Border states + Northeast |
| Caribou Coffee | Midwest heavy |
| The Coffee Bean & Tea Leaf | West Coast + Southwest |

---

## Missions That Use This Data

- M7 — YOLO: Order coffee as "Bueller", balance pens on head
- M8 — Coffee Stranger: Give coffee to a stranger with your card

confession templates:
```
M7: #iorderedmycoffeeasbuellerat[LOCATION]andwaitedforthatbaristatocallmyname
M8: #iboughtacompletestranger acoffeeat[LOCATION]andgavethemacardlikeaweirdoandilovedit
```

---

## Data Source

**Overture Maps Places Dataset**
- https://overturemaps.org
- Backed by Meta, Microsoft, Amazon, TomTom
- Free, open license, no API key for data access
- Queried via AWS Athena — pay per query (fractions of a cent at this scale)
- Updated quarterly by Overture

---

## Repo Structure

```
missionmischief-coffee/
├── data/
│   └── coffee.json
├── scripts/
│   └── fetch-coffee.js
├── .github/
│   └── workflows/
│       └── refresh.yml
└── ROADMAP.md
```

---

## AWS Athena Setup

Overture provides a public Athena data source. Connect once, query forever.

### One-time setup
1. Open AWS Athena in us-east-1
2. Run this to create the data source connection:
```sql
CREATE DATABASE overture;
```
3. Overture's public S3 bucket is already registered as an Athena data source
   at `s3://overturemaps-us-east-1/release/`
4. No credentials needed — it's a public requester-pays bucket
   Your AWS account pays for data scanned (~$5 per TB, these queries cost cents)

### The query
```sql
SELECT
  id,
  names.primary                                    AS name,
  brand.wikidata                                   AS brand_id,
  brand.name                                       AS brand,
  categories.primary                               AS category,
  addresses.list[1].element.freeform               AS address,
  addresses.list[1].element.locality               AS city,
  addresses.list[1].element.region                 AS state,
  addresses.list[1].element.postcode               AS zip,
  ST_X(ST_GeomFromBinary(geometry))                AS lng,
  ST_Y(ST_GeomFromBinary(geometry))                AS lat,
  websites.list[1].element                         AS website,
  phones.list[1].element                           AS phone
FROM
  overture.release__2025_01_22.place
WHERE
  addresses.list[1].element.country = 'US'
  AND brand.name IN (
    'Starbucks',
    'Dunkin''',
    'Dutch Bros Coffee',
    'Peet''s Coffee',
    'Tim Hortons',
    'Caribou Coffee',
    'The Coffee Bean & Tea Leaf'
  )
```

**Note on Overture release version:**
The table name includes the release date: `release__2025_01_22`
Check https://overturemaps.org/download/ for the latest release and update accordingly.
The GitHub Action should check for new releases quarterly.

---

## Output Schema

```json
{
  "id": "coffee_ca_riverside_starbucks_001",
  "name": "Starbucks",
  "brand": "Starbucks",
  "type": "coffee",
  "address": "3580 Central Ave",
  "city": "Riverside",
  "state": "CA",
  "zip": "92506",
  "lat": 33.9712,
  "lng": -117.3891,
  "website": "https://www.starbucks.com",
  "phone": "(951) 788-1234",
  "verified": false,
  "active": true,
  "flagged": false,
  "flagCount": 0,
  "ratingAvg": null,
  "ratingCount": 0,
  "overtureId": "08f2a100...",
  "lastUpdated": "2025-01-01"
}
```

---

## The Fetch Script — scripts/fetch-coffee.js

```js
import { AthenaClient, StartQueryExecutionCommand, GetQueryExecutionCommand, GetQueryResultsCommand } from '@aws-sdk/client-athena';
import { S3Client, GetObjectCommand } from '@aws-sdk/client-s3';
import fs from 'fs';

const athena = new AthenaClient({ region: 'us-east-1' });
const OUTPUT_BUCKET = process.env.ATHENA_OUTPUT_BUCKET; // e.g. s3://your-bucket/athena-results/

const QUERY = `
SELECT
  id,
  names.primary AS name,
  brand.name AS brand,
  categories.primary AS category,
  addresses.list[1].element.freeform AS address,
  addresses.list[1].element.locality AS city,
  addresses.list[1].element.region AS state,
  addresses.list[1].element.postcode AS zip,
  ST_X(ST_GeomFromBinary(geometry)) AS lng,
  ST_Y(ST_GeomFromBinary(geometry)) AS lat,
  websites.list[1].element AS website,
  phones.list[1].element AS phone
FROM overture.release__2025_01_22.place
WHERE addresses.list[1].element.country = 'US'
AND brand.name IN (
  'Starbucks','Dunkin''','Dutch Bros Coffee',
  'Peet''s Coffee','Tim Hortons','Caribou Coffee',
  'The Coffee Bean & Tea Leaf'
)
`;

async function runQuery() {
  const start = await athena.send(new StartQueryExecutionCommand({
    QueryString: QUERY,
    ResultConfiguration: { OutputLocation: OUTPUT_BUCKET },
    QueryExecutionContext: { Database: 'overture' }
  }));

  const execId = start.QueryExecutionId;

  // Poll until complete
  while (true) {
    const status = await athena.send(new GetQueryExecutionCommand({
      QueryExecutionId: execId
    }));
    const state = status.QueryExecution.Status.State;
    if (state === 'SUCCEEDED') break;
    if (state === 'FAILED') throw new Error('Query failed: ' + status.QueryExecution.Status.StateChangeReason);
    await new Promise(r => setTimeout(r, 2000));
  }

  // Get results
  const results = await athena.send(new GetQueryResultsCommand({
    QueryExecutionId: execId
  }));

  const rows = results.ResultSet.Rows;
  const headers = rows[0].Data.map(d => d.VarCharValue);

  const locations = rows.slice(1).map((row, index) => {
    const vals = row.Data.map(d => d.VarCharValue || null);
    const obj = Object.fromEntries(headers.map((h, i) => [h, vals[i]]));

    const citySlug = (obj.city || '').toLowerCase().replace(/[^a-z0-9]/g, '');
    const stateSlug = (obj.state || '').toLowerCase().replace(/[^a-z0-9]/g, '');
    const brandSlug = (obj.brand || '').toLowerCase().replace(/[^a-z0-9]/g, '');

    return {
      id: `coffee_${stateSlug}_${citySlug}_${brandSlug}_${index}`,
      name: obj.name,
      brand: obj.brand,
      type: 'coffee',
      address: obj.address,
      city: obj.city,
      state: obj.state,
      zip: obj.zip,
      lat: parseFloat(obj.lat) || null,
      lng: parseFloat(obj.lng) || null,
      website: obj.website,
      phone: obj.phone,
      verified: false,
      active: true,
      flagged: false,
      flagCount: 0,
      ratingAvg: null,
      ratingCount: 0,
      overtureId: obj.id,
      lastUpdated: new Date().toISOString().split('T')[0]
    };
  }).filter(l => l.lat && l.lng);

  fs.writeFileSync('data/coffee.json', JSON.stringify(locations, null, 2));
  console.log(`Written ${locations.length} coffee locations to data/coffee.json`);
}

runQuery().catch(console.error);
```

---

## GitHub Action — .github/workflows/refresh.yml

```yaml
name: Refresh Coffee Data

on:
  schedule:
    - cron: '0 2 1 */3 *'   # Quarterly — 1st of Jan, Apr, Jul, Oct at 2AM UTC
  workflow_dispatch:

jobs:
  refresh:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm install

      - name: Fetch coffee locations from Overture
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          AWS_DEFAULT_REGION: us-east-1
          ATHENA_OUTPUT_BUCKET: ${{ secrets.ATHENA_OUTPUT_BUCKET }}
        run: node scripts/fetch-coffee.js

      - name: Commit updated data
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add data/coffee.json
          git diff --staged --quiet || git commit -m "chore: refresh coffee data $(date -u +%Y-%m-%d)"
          git push
```

**Note:** Quarterly refresh matches Overture's release schedule.
Check https://overturemaps.org/download/ when Action runs — update release version in query if new release available.

---

## package.json

```json
{
  "name": "missionmischief-coffee",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "fetch": "node scripts/fetch-coffee.js"
  },
  "dependencies": {
    "@aws-sdk/client-athena": "^3.0.0",
    "@aws-sdk/client-s3": "^3.0.0"
  }
}
```

---

## GitHub Pages Setup

1. Repo Settings → Pages → Deploy from branch → main → /root
2. Add `.nojekyll` file at root
3. Add `_config.yml`: `plugins: []`
4. Live at: `https://mission-mischief.github.io/missionmischief-coffee/data/coffee.json`

---

## Org-Level GitHub Secrets Needed
These are set once at the org level and shared across all brand repos:
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `ATHENA_OUTPUT_BUCKET` — S3 bucket for Athena query results

---

## First Run Checklist

- [ ] Set up Overture Athena connection in AWS (one-time, shared across all brand repos)
- [ ] Create S3 bucket for Athena output results
- [ ] Set org-level GitHub secrets
- [ ] Create repo on GitHub under mission-mischief org
- [ ] Enable GitHub Pages
- [ ] Add `.nojekyll` and `_config.yml`
- [ ] `npm install` + `npm run fetch` locally
- [ ] Commit and push `data/coffee.json`
- [ ] Add GitHub Action
- [ ] Confirm live at GitHub Pages URL

---

## Status
- [ ] Athena connection set up
- [ ] Repo created
- [ ] Initial data seeded
- [ ] GitHub Action running
- [ ] GitHub Pages live
