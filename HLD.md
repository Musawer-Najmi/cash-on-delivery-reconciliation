# High-level design: cash on delivery reconciliation

A generic design for matching courier collections against orders, with human sign-off.

## Generic pattern

```mermaid
flowchart LR
  A["Unpaid shipped orders"] --> B["Courier collection report"] --> C["Compare"] --> D["Person approves"] --> E["Mark as paid"]
```

## System context

```mermaid
flowchart LR
  Shop["Shopify"] <--> Check["Collection check"]
  Courier["Courier"] --> Check
  Check --> Pay["Payment marking"]
  Pay <--> TG["Telegram approval"]
  Pay --> Shop
```

## Flow 1: collection check

```mermaid
flowchart TD
  A["Schedule or manual request"] --> B["Fetch unpaid orders and courier report"]
  B --> C{"Delivered and not yet flagged?"}
  C -->|"No"| X["Skip"]
  C -->|"Yes"| D{"Collection record found?"}
  D -->|"Not yet"| E["Wait for later runs, then warn"]
  D -->|"Yes"| F["Compare amounts, note mismatch"]
  E --> G{"Live mode?"}
  F --> G
  G -->|"Yes"| H["Request an approval card"]
  G -->|"No"| I["Send test summary"]
```

## Flow 2: payment marking

```mermaid
flowchart TD
  A["Request"] --> B{"Authorised with order reference?"}
  B -->|"No"| C["Stop"]
  B -->|"Yes"| D{"Request type"}
  D -->|"Card"| E["Send approval card and stop"]
  D -->|"Staff approved"| F["Record payment in the store"]
  F --> G["Report success or error"]
```

## Design decisions

- **Human approval:** staff confirm on the card before an order is marked paid.
- **Failure handling:** a report failure is shown on the card, and a failed card request is retried on a later run.
- **No duplicates:** card-sent and waiting markers are kept.
