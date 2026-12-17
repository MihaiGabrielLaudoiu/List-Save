[English](README.md) | [Español](README.es.md)

# List & Save

Web supermarket price comparator and private shopping list manager.

> **Project status:** Showcase / archived project (Final Degree Project — Web Application Development).  
> **Source code:** Private. This public repository contains only the visual and technical presentation of the project.

---

## Overview

**List & Save** centralizes everyday grocery prices across different supermarkets (**Mercadona**, **Carrefour**, and **Eroski**) to help find the most affordable option before shopping.

The system normalizes equivalent product names and categories across chains, stores price histories in a database, and provides a fast web interface featuring search, category-based price comparison, catalog statistics, and per-user private shopping lists.

---

## Key Features

- **Product and category price comparator:** free-text search and quick filters by product type (dairy, meat, fruit, vegetables, bread, drinks, hygiene, and cleaning).
- **Smart catalog normalization:** groups equivalent products across different supermarkets using a comparable key, normalized category, and associated icons/images.
- **Multi-supermarket integration:** price ingestion via JSON API (Mercadona) and automated headless browser scraping (Carrefour and Eroski).
- **Statistics dashboard:** catalog metrics (indexed products, recorded prices, active supermarkets) and visual category breakdown.
- **Private shopping lists and user accounts:** registration and login with JWT tokens in `HttpOnly` cookies, personal list management, and user preferences.
- **Polished user experience:** responsive UI with light/dark theme toggle, multi-language support, and cookie consent banner.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| **Frontend** | HTML5, CSS / SCSS, JavaScript (Chart.js for visualizations) |
| **Backend** | Node.js + Express (`express`, `cookie-parser`, `dotenv`) |
| **Authentication & security** | JWT (`jsonwebtoken`) + password hashing (`bcryptjs`) |
| **Database** | MySQL 8.0 (`mysql2` with prepared statements) |
| **Cache** | Redis 7 (`ioredis`) |
| **Scraping / sync** | Playwright (`playwright`) + JSON API consumption |
| **Containers & deployment** | Docker & Docker Compose (`app`, `db`, and `redis` services with healthchecks) |

---

## Screenshots

### Home page & search bar
![List & Save Home](docs/screenshots/inicio.png)

### Category & quick-search comparator
![Price comparator](docs/screenshots/comparador.png)

### Catalog statistics
![Catalog statistics](docs/screenshots/estadisticas.png)

### About us
![About List & Save](docs/screenshots/nosotros.png)

### Blog & updates
![List & Save Blog](docs/screenshots/blog.png)

---

## License

Distributed under the **GNU Affero General Public License v3.0 ([AGPL-3.0](LICENSE))**.
