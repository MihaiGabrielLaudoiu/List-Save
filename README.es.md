[English](README.md) | [Español](README.es.md)

# List & Save

Comparador web de precios de supermercados y gestor de listas de la compra privadas.

> **Estado del proyecto:** Proyecto de demostración / archivado (TFG — Desarrollo de Aplicaciones Web).  
> **Código fuente:** Privado. Este repositorio público recoge únicamente la presentación visual y técnica del proyecto.

---

## Descripción

**List & Save** centraliza los precios de productos cotidianos en distintos supermercados (**Mercadona**, **Carrefour** y **Eroski**) para ayudar a encontrar la opción más económica antes de hacer la compra.

El sistema normaliza nombres y categorías de productos equivalentes entre cadenas, almacena históricos de precios en base de datos y ofrece una interfaz web rápida con buscador, comparador por categorías, estadísticas del catálogo y listas personales por usuario.

---

## Funcionalidades clave

- **Comparador de precios por producto y categoría:** búsqueda libre y filtros rápidos por tipo de producto (lácteos, carnes, frutas, verduras, pan, bebidas, higiene y limpieza).
- **Normalización inteligente de catálogo:** agrupación de productos equivalentes entre diferentes supermercados mediante clave comparable, categoría normalizada e iconos/imágenes asociadas.
- **Integración multi-supermercado:** captura de precios desde API JSON (Mercadona) y scraping automatizado con navegador headless (Carrefour y Eroski).
- **Panel de estadísticas:** métricas del catálogo (productos indexados, precios registrados, supermercados activos) y distribución visual por categoría.
- **Listas de la compra privadas y cuentas de usuario:** registro e inicio de sesión con tokens JWT en cookies `HttpOnly`, gestión de listas personales y preferencias de usuario.
- **Experiencia de usuario cuidada:** interfaz responsive con selector de tema claro/oscuro, soporte multiidioma y aviso de consentimiento de cookies.

---

## Stack técnico

| Capa | Tecnología |
| --- | --- |
| **Frontend** | HTML5, CSS / SCSS, JavaScript (Chart.js para visualización) |
| **Backend** | Node.js + Express (`express`, `cookie-parser`, `dotenv`) |
| **Autenticación y seguridad** | JWT (`jsonwebtoken`) + hash de contraseñas (`bcryptjs`) |
| **Base de datos** | MySQL 8.0 (`mysql2` con consultas preparadas) |
| **Caché** | Redis 7 (`ioredis`) |
| **Scraping / sincronización** | Playwright (`playwright`) + consumo de APIs JSON |
| **Contenedores y despliegue** | Docker & Docker Compose (servicios `app`, `db` y `redis` con healthchecks) |

---

## Capturas de pantalla

### Página de inicio y buscador
![Inicio de List & Save](docs/screenshots/inicio.png)

### Comparador por categorías y búsquedas rápidas
![Comparador de precios](docs/screenshots/comparador.png)

### Estadísticas del catálogo
![Estadísticas del catálogo](docs/screenshots/estadisticas.png)

### Sobre nosotros
![Sobre List & Save](docs/screenshots/nosotros.png)

### Blog y novedades
![Blog de List & Save](docs/screenshots/blog.png)

---

## Licencia

Distribuido bajo la licencia **GNU Affero General Public License v3.0 ([AGPL-3.0](LICENSE))**.
