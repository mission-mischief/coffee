# coffee

Standalone data repo for [Mission Mischief](https://missionmischief.online) — a community discovery game that sends players on real-world missions at real nearby locations.

Covers Starbucks, Dunkin', Dutch Bros, Peet's Coffee, Tim Hortons, Caribou Coffee, and The Coffee Bean & Tea Leaf.

**Live data:** https://mission-mischief.github.io/coffee/data/coffee.json

**Records:** <!-- RECORD_COUNT_START -->26400<!-- RECORD_COUNT_END -->

---

## Schema

```json
{
  "id": "coffee_ny_lindenhurst_dunkin_7ee7bd",
  "name": "Dunkin'",
  "brand": "Dunkin'",
  "type": "coffee",
  "subtype": "dunkin_",
  "address": "1011 RT-109",
  "city": "Lindenhurst",
  "state": "NY",
  "zip": "11757",
  "lat": 40.71598185,
  "lng": -73.393055,
  "phone": "+16312255324",
  "website": "https://locations.dunkindonuts.com/...",
  "hasEvents": false,
  "overtureId": "8292c5d9-4631-45b6-9bd2-31ea0d7ee7bd",
  "lastUpdated": "2025-01-06"
}
```

| Field | Type | Notes |
|---|---|---|
| `id` | string | `coffee_{state}_{city}_{brand}_{suffix}` |
| `name` | string | |
| `brand` | string | Chain brand name |
| `type` | string | Always `coffee` |
| `subtype` | string | Slugified brand name |
| `address` | string\|null | |
| `city` | string\|null | |
| `state` | string\|null | |
| `zip` | string\|null | |
| `lat` | number | |
| `lng` | number | |
| `phone` | string\|null | |
| `website` | string\|null | |
| `hasEvents` | boolean | Always `false` |
| `overtureId` | string\|null | Overture Maps place ID |
| `lastUpdated` | string | ISO date |

> Future fields to consider: `verified`, `active`, `flagged`, `flagCount`, `ratingAvg`, `ratingCount` — for moderation and user ratings once that system is built.

---

## Refresh schedule

GitHub Action runs quarterly. Validates ≥ 20,000 records before committing.

---

## Data source

Location data sourced from the **Overture Maps Foundation Places dataset** via **AWS Athena**.

> Overture Maps Foundation — [CDLA Permissive 2.0](https://cdla.dev/permissive-2-0/)

---

## License

MIT © 2026 Loyal9 LLC
