# Riftbound Card CSVs: Every Set Released in CSV Format

Clean, auto-updated CSV checklists for every Riftbound TCG set (**7 sets**, **1,595 cards**).

**Browse the full [Riftbound Card Database](https://riftbound.tradingcarddex.com/database)** with high-res card art, 3D card viewer, set statistics, and filters, completely free.

Maintained by **[Trading Card Dex](https://tradingcarddex.com)**: Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games.

---

## What's Inside

This repository contains CSV files for every Riftbound TCG set. Each set CSV includes four columns:

| Field | Description |
|---|---|
| `Name` | Card name |
| `Number` | Collector / serial number within the set |
| `Rarity` | Official card rarity |
| `URL` | Direct link to the card page on [Trading Card Dex](https://riftbound.tradingcarddex.com/database) (images, text, variants & market prices) |

Updated automatically every week when new sets release.

---

## Quick Start

### Download a Single Set

```bash
curl -O "https://raw.githubusercontent.com/tradingcarddex/Riftbound-Card-CSV/main/sets/Riftbound-Origins.csv"
```

### Use in Google Sheets (No Coding Required)

Paste this formula into any cell to import a set directly into your spreadsheet:

```
=IMPORTDATA("https://raw.githubusercontent.com/tradingcarddex/Riftbound-Card-CSV/main/sets/Riftbound-Origins.csv")
```

### Use in Python

```python
import pandas as pd

df = pd.read_csv("https://raw.githubusercontent.com/tradingcarddex/Riftbound-Card-CSV/main/sets/Riftbound-Origins.csv")
print(df.head())
```

### Use in JavaScript

```javascript
const response = await fetch("https://raw.githubusercontent.com/tradingcarddex/Riftbound-Card-CSV/main/sets/Riftbound-Origins.csv");
const csv = await response.text();
```

---

## Who Uses This

- **Collectors** building personal checklists and tracking their collections
- **Content creators** referencing card data for articles, videos, and guides
- **Data enthusiasts** analyzing rarity distributions and set compositions

---

## About Trading Card Dex

Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games. The [Riftbound Card Database](https://riftbound.tradingcarddex.com/database) covers every Riftbound TCG set with high-res card art, 3D card viewer, rarity, market prices, and full-text search. Track live TCG prices and historical price charts on [Cardlytics](https://cardlytics.app).

### Connect

- 🌐 [Trading Card Dex](https://tradingcarddex.com)
- 🎴 [Riftbound Card Database](https://riftbound.tradingcarddex.com/database)
- 📈 [Cardlytics (TCG Prices & History)](https://cardlytics.app)
- 📌 [Pinterest](https://www.pinterest.com/tradingcarddex/)
- 𝕏 [Twitter / X](https://x.com/tradingcard_dex)
- 📘 [Facebook](https://www.facebook.com/tradingcarddex)
- ⚙️ [GitHub](https://github.com/tradingcarddex)
- ▶️ [YouTube](https://www.youtube.com/@tradingcarddex)
- 🔍 [Google](https://share.google/29KhJqD7Ubp6fCCMZ)
- 📄 [Scribd](https://www.scribd.com/user/949762294/Trading-Card-Dex)
- 🔖 [Substack](https://tradingcarddex.substack.com/)

---

# Riftbound Card CSV Index

**Total: 7 sets (1,595 cards)**

## Sets

| Set Name | Cards | CSV File |
|---|---:|---|
| [Promotional Cards](https://riftbound.tradingcarddex.com/sets/promotional-cards-card-list) | 169 | [`sets/Riftbound-Promotional-Cards.csv`](sets/Riftbound-Promotional-Cards.csv) |
| [Origins](https://riftbound.tradingcarddex.com/sets/origins-card-list) | 352 | [`sets/Riftbound-Origins.csv`](sets/Riftbound-Origins.csv) |
| [Proving Grounds](https://riftbound.tradingcarddex.com/sets/proving-grounds-card-list) | 28 | [`sets/Riftbound-Proving-Grounds.csv`](sets/Riftbound-Proving-Grounds.csv) |
| [Spiritforged](https://riftbound.tradingcarddex.com/sets/spiritforged-card-list) | 302 | [`sets/Riftbound-Spiritforged.csv`](sets/Riftbound-Spiritforged.csv) |
| [Unleashed](https://riftbound.tradingcarddex.com/sets/unleashed-card-list) | 293 | [`sets/Riftbound-Unleashed.csv`](sets/Riftbound-Unleashed.csv) |
| [Vendetta](https://riftbound.tradingcarddex.com/sets/vendetta-card-list) | 224 | [`sets/Riftbound-Vendetta.csv`](sets/Riftbound-Vendetta.csv) |
| [Radiance](https://riftbound.tradingcarddex.com/sets/radiance-card-list) | 227 | [`sets/Riftbound-Radiance.csv`](sets/Riftbound-Radiance.csv) |

---

## License

Licensed under **[CC BY 4.0](LICENSE)** (Creative Commons Attribution 4.0 International).
Free to use in spreadsheets, apps, videos, and commercial projects with attribution to **[Trading Card Dex](https://tradingcarddex.com)**.
