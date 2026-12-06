
# Inventory Data Model

## 1. Products

| Field | Type | Description |
|---|---|---|
| productID | String | Unique product ID |
| productName | String | Product name |
| category | String | Product category |
| unitPrice | Decimal | Product price |

## 2. Inventory

| Field | Type | Description |
|---|---|---|
| inventoryID | String | Unique inventory ID |
| productID | String | Related product |
| quantity | Integer | Available stock |
| reorderLevel | Integer | Minimum stock threshold |
| lastUpdated | DateTime | Last stock update |

## 3. StockMovements

| Field | Type | Description |
|---|---|---|
| movementID | String | Unique movement ID |
| productID | String | Related product |
| movementType | String | IN or OUT |
| quantity | Integer | Quantity moved |
| movementDate | DateTime | Movement timestamp |

## Relationships

- One product has one inventory record.
- One product can have multiple stock movements.

## Initial Sample Products

| ID | Product | Quantity | Reorder Level |
|---|---|---:|---:|
| P001 | Laptop | 15 | 10 |
| P002 | Keyboard | 5 | 20 |
| P003 | Mouse | 30 | 10 |
| P004 | Monitor | 8 | 12 |
| P005 | Headphones | 25 | 10 |
