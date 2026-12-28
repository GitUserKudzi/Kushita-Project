<p align="center">
  <img src="docs/images/banner.png" alt="Kushita: e-commerce web app, at the design stage" width="100%">
</p>

An e-commerce web app with two kinds of user: shop owners and customers.

| | |
|---|---|
| **Stage** | Design. There is no code yet |
| **Type** | Web app |
| **Tech stack** | Not chosen yet |

## Domain model

```mermaid
erDiagram
    SHOP_OWNER ||--|| SHOP_PROFILE : has
    SHOP_PROFILE ||--o{ ITEM : lists
    ITEM ||--o{ PICTURE : "shown by"
    SHOP_PROFILE ||--o{ RATING : earns
    CUSTOMER }o--o{ ITEM : browses

    SHOP_PROFILE {
        string name
        string location
    }
    ITEM {
        string type
        decimal price
    }
```

## Main parts

| Part | What it has to do |
|------|-------------------|
| Accounts | Two roles: shop owner and customer |
| Catalogue | Items with pictures, grouped by shop |
| Search | Filter by item type, price and location |
| Ratings | A credibility score for each shop |
