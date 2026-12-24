MERMAID DIAGRAMS NOTES
===
---
## Mermaid.ai
https://mermaid.ai/

## ER - Entity Diagrams
### Create new diagram
New diagram --> ER

---
## Tips
* double click on a box: add fields
---
## Relationships

### Example:
    config:
    look: classic
    ---
    erDiagram
    CUSTOMER }|..|{ DELIVERY-ADDRESS : has
    CUSTOMER ||--o{ ORDER : places
    CUSTOMER ||--o{ INVOICE : "liable for"
    DELIVERY-ADDRESS ||--o{ ORDER : receives
    INVOICE ||--|{ ORDER : covers
    ORDER ||--|{ ORDER-ITEM : includes
    PRODUCT-CATEGORY ||--|{ PRODUCT : contains
    PRODUCT ||--o{ ORDER-ITEM : "ordered in"

#### 1. Configuration

| Element | Meaning |
|---|---|
| `---` ... `---` | Front matter: settings for the diagram |
| `config: look: classic` | Standard drawing style; no effect on the data model |
| `erDiagram` | Diagram type: Entity Relationship |

#### 2. How to read one line

```text
CUSTOMER  ||--o{  ORDER : places
```

| Part | Meaning |
|---|---|
| `CUSTOMER`, `ORDER` | Entities |
| `\|\|` | Each order belongs to exactly one customer |
| `--` | Solid line: identifying relationship |
| `o{` | Each customer has zero or many orders |
| `places` | Label describing the relationship |

The symbol **next to an entity** says how many of that entity there can be. Labels with spaces need quotes, e.g. `"liable for"`.

#### 3. Symbols

| Left side | Right side | Meaning |
|---|---|---|
| `\|\|` | `\|\|` | Exactly one |
| `\|o` | `o\|` | Zero or one |
| `}o` | `o{` | Zero or many |
| `}\|` | `\|{` | One or many |

| Line | Meaning |
|---|---|
| `--` (solid) | **Identifying:** the child's identity depends on the parent |
| `..` (dashed) | **Non-identifying:** both can exist independently |

#### 4. Every relationship

| Relationship | Meaning | Type |
|---|---|---|
| `CUSTOMER }\|..\|{ DELIVERY-ADDRESS` | A customer has one or many addresses; an address belongs to one or many customers | M:N |
| `CUSTOMER \|\|--o{ ORDER` | A customer places zero or many orders | 1:N |
| `CUSTOMER \|\|--o{ INVOICE` | A customer is liable for zero or many invoices | 1:N |
| `DELIVERY-ADDRESS \|\|--o{ ORDER` | An address receives zero or many orders; an order has one address | 1:N |
| `INVOICE \|\|--\|{ ORDER` | An invoice covers one or many orders; an order has exactly one invoice | 1:N |
| `ORDER \|\|--\|{ ORDER-ITEM` | An order includes one or many items | 1:N |
| `PRODUCT-CATEGORY \|\|--\|{ PRODUCT` | A category contains one or many products; a product has one category | 1:N |
| `PRODUCT \|\|--o{ ORDER-ITEM` | A product appears in zero or many order items | 1:N |

`ORDER-ITEM` also resolves the M:N relationship between `ORDER` and `PRODUCT`, and is the place for `quantity` and `unit_price`.

#### 5. What to fix before giving it to an agent

- **Add attributes:** without fields, types and keys, the agent will guess them.
- **Check the invoice rule:** here, an order can't exist without an invoice. If invoices are created later, use `INVOICE |o--|{ ORDER`.
- **Check the category rule:** here, an empty category isn't allowed. Use `o{` if it should be.
- **M:N needs a join table**, e.g. `customer_address`.
- **Rename `ORDER`:** it's a reserved word in SQL. Use `PURCHASE_ORDER` or `orders`, and underscores instead of hyphens.
- **Check the solid lines:** if each table has its own generated `id`, most of these relationships are technically non-identifying (`..`). This doesn't change the cardinality.


