# InventoryManager

InventoryManager is a JavaFX desktop app for managing products, stock levels, and sales in a small shop. It stores records locally with SQLite and uses JDBC for database access.

## Features

- Add, search, and remove products. View product details and stock levels.
- Adjust stock quantities and highlight warning, critical, and out-of-stock items.
- Record sales and search sales history.
- Export product and sales records as CSV.
- Review stock health, top-selling products, and sales trends on the dashboard.

## Application screens

Select a preview to open the full image. Client contact details and the example password are masked.

| Product inventory | Stock and sales dashboard |
| :---: | :---: |
| [![Product inventory](docs/screenshots/products.webp)](docs/screenshots/products.webp) | [![Stock and sales dashboard](docs/screenshots/dashboard.webp)](docs/screenshots/dashboard.webp) |

| Product details and stock adjustments | Product search and stock indicators |
| :---: | :---: |
| [![Product details and stock adjustments](docs/screenshots/details.webp)](docs/screenshots/details.webp) | [![Product search and stock indicators](docs/screenshots/search.webp)](docs/screenshots/search.webp) |

| Record a sale | Search and export sales history |
| :---: | :---: |
| [![Record a sale](docs/screenshots/record-sale.webp)](docs/screenshots/record-sale.webp) | [![Search and export sales history](docs/screenshots/sales-history.webp)](docs/screenshots/sales-history.webp) |

## Technology and source layout

| Area | Implementation |
| --- | --- |
| Desktop interface | Java and JavaFX |
| Data storage | SQLite through JDBC |
| Application entry point | `src/app/InventoryApp.java` |
| Product, sales, and dashboard views | `src/app/` |
| Inventory persistence and CSV operations | `src/service/StockManager.java` |

## Build status

This source snapshot has no Maven or Gradle build file. `StockManager.java` references `service.DatabaseManager` and `model.ProductRepository`, which are absent from the repository. A clean build requires restoring those types and configuring a JDK, the JavaFX SDK, and a SQLite JDBC driver.

[Portfolio](https://aymen-mattoussi-portfolio.pages.dev/#projects)
