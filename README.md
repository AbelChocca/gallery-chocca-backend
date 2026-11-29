
# Galería Chocca — E-commerce & Retail Management Platform

Backend platform designed and developed for a real clothing business in Peru, integrating e-commerce, inventory management, order processing, and retail operations into a centralized system.

The project focuses on maintainability, business domain modeling, application security, and the continuous evolution of a real-world software product.

**[Live Platform](https://www.chocca.com.pe/)**

---

## Overview

Galería Chocca started as a digital product catalog for a clothing business in Gamarra, one of Peru's largest commercial textile districts.

As the business requirements evolved, the platform expanded beyond product discovery into a broader commerce and retail management system.

The project addresses operational challenges such as:

- Centralizing product and inventory information.
- Managing product variations, sizes, colors, and SKUs.
- Tracking stock across different business locations.
- Reducing manual processes and improving data consistency.
- Supporting digital sales and customer orders.
- Integrating external payment and electronic invoicing services.
- Providing administrative tools for day-to-day business operations.

The platform is continuously evolving alongside the needs of the business.

---

## Product Showcase

<!-- Add a product overview image here. -->

<!-- Add a demo video or a link to the recorded demonstration here. -->

### Public Storefront

<!-- Add storefront screenshots here. -->

### Administration Dashboard

<!-- Add administration dashboard screenshots here. -->

### Inventory Management

<!-- Add inventory management screenshots here. -->

### Order Management

<!-- Add order management screenshots here. -->

---

## Core Features

### Product Management

- Product catalog management.
- Product categories and brands.
- Product variants with different colors and sizes.
- SKU and barcode management.
- Product image management through Cloudinary.
- Advanced search, filtering, and pagination.
- Promotional banners and storefront content management.

### Inventory Management

- Inventory tracking across multiple locations.
- Support for stores, warehouses, and workshops.
- Stock movements and inventory adjustments.
- Product and material inventory management.
- Barcode-based product identification.
- Inventory movement history and traceability.
- Inventory-related business rules and validations.

### E-commerce & Order Management

- Shopping cart management.
- Product pricing and availability validation.
- Customer favorites.
- Guest and authenticated customer workflows.
- Customer address management.
- Order creation and lifecycle management.
- Payment service integration.
- Shipping quotation workflows.
- Electronic invoicing integration.

### Authentication & Authorization

- JWT-based authentication.
- Secure HTTP-only cookies.
- Role-based access control.
- Administrative and operational permissions.
- Redis-backed rate limiting.
- Google reCAPTCHA integration.
- Anonymous session management.

### Business Administration

- Administrative dashboard.
- User and permission management.
- Product and inventory administration.
- Business reporting and Excel exports.
- Operational workflows for internal business users.

---

## System Architecture

The backend is designed as a modular application, separating business logic, application workflows, infrastructure, and HTTP interfaces.

The architecture applies domain-driven design principles where appropriate, without introducing unnecessary complexity for the current scale of the business.

<!-- Add the system architecture diagram here. -->

### Architectural Principles

- Separation of concerns.
- Explicit business rules and domain boundaries.
- Dependency inversion.
- Modular feature organization.
- Transactional consistency.
- Infrastructure-independent business logic.
- Testability and maintainability.
- Incremental architectural evolution.

### Design Patterns

The backend uses architectural and design patterns to address specific engineering requirements.

| Pattern | Purpose |
| --- | --- |
| Repository | Abstract persistence operations from business logic. |
| Unit of Work | Coordinate transactional database operations. |
| Use Case | Encapsulate application-specific business workflows. |
| Dependency Injection | Decouple components and improve testability. |
| Saga-inspired Workflows | Coordinate multi-step operations where compensating actions are needed. |
| Domain Modeling | Represent business entities, rules, and relationships. |

Patterns are introduced according to business and technical requirements rather than applied indiscriminately.

---

## Technology Stack

### Backend

| Technology | Purpose |
| --- | --- |
| Python | Primary programming language |
| FastAPI | REST API development |
| Pydantic | Request validation and data serialization |
| SQLAlchemy | Database persistence and ORM |
| Alembic | Database schema migrations |
| PostgreSQL | Primary relational database |
| Redis | Caching and rate limiting |
| Uvicorn | ASGI application server |

### Infrastructure & DevOps

| Technology | Purpose |
| --- | --- |
| Docker | Application containerization |
| Docker Compose | Local development and testing environments |
| GitHub Actions | Continuous integration and deployment workflows |
| Railway | Backend and database hosting |
| Vercel | Storefront hosting |
| Upstash | Managed Redis infrastructure |

### External Integrations

| Service | Purpose |
| --- | --- |
| Cloudinary | Product image storage and delivery |
| Google reCAPTCHA | Automated abuse protection |
| Openpay | Online payment processing |
| FactuSmart | Electronic invoicing workflows |

The platform has also evolved through different cloud deployment approaches, including Microsoft Azure, as infrastructure requirements and operational costs changed.

---

## Project Structure

The repository is organized around application features and shared infrastructure.

```text
gallery-chocca-backend/
├── .github/
│   └── workflows/
├── app/
│   ├── api/
│   ├── assets/
│   ├── core/
│   ├── features/
│   ├── infra/
│   ├── shared/
│   └── main.py
├── docs/
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── e2e/
│   ├── factories/
│   ├── fixtures/
│   └── helpers/
├── Dockerfile.dev
├── Dockerfile.prod
├── docker-compose.dev.yml
├── docker-compose.prod.yml
├── docker-compose.test.yml
├── alembic.ini
├── pyproject.toml
├── Makefile
└── README.md
```

### Architectural Boundaries

- `api/`: HTTP interfaces and API routing.
- `features/`: Business capabilities and feature-specific logic.
- `core/`: Application configuration, authorization, migrations, and core components.
- `infra/`: Infrastructure and external service implementations.
- `shared/`: Reusable components shared across application features.
- `tests/`: Automated verification of application behavior.
- `docs/`: Technical documentation and business workflows.

---

## Database Design

PostgreSQL is used as the primary source of truth for the application.

The database design focuses on:

- Relational data integrity.
- Explicit relationships between business entities.
- Transactional consistency.
- Unique constraints for business identifiers.
- Inventory movement traceability.
- Schema evolution through versioned migrations.
- Search and filtering capabilities.

<!-- Add the database entity relationship diagram here. -->

---

## API Documentation

The backend exposes REST APIs for the storefront and internal administrative operations.

API contracts are documented using OpenAPI and FastAPI's interactive documentation.

Main API domains include:

- Authentication and user management.
- Products and product variations.
- Inventory and stock movements.
- Shopping carts.
- Customer orders.
- Business administration.
- External service integrations.

<!-- Add Swagger UI screenshots here. -->

---

## Testing Strategy

Automated testing is used to validate business rules, application workflows, and infrastructure behavior.

The testing strategy is divided into three levels.

### Unit Tests

Validate isolated business logic, domain rules, and application components.

### Integration Tests

Verify interactions between application components, database persistence, and infrastructure boundaries.

### End-to-End Tests

Validate application behavior across complete API workflows.

The repository includes dedicated test configurations, fixtures, factories, helpers, and container-based testing infrastructure.

---

## Security

Security is considered across the application lifecycle.

Implemented mechanisms include:

- JWT-based authentication.
- Secure HTTP-only cookies.
- Role-based authorization.
- Input validation.
- Rate limiting.
- Automated abuse protection.
- Environment-based configuration.
- Database integrity constraints.
- Separation of public and administrative operations.

Production credentials and sensitive configuration must never be committed to the repository.

---

## Observability

The platform incorporates observability practices to improve operational visibility and troubleshooting.

The engineering approach includes:

- Structured application logging.
- Request correlation.
- Error tracking through application logs.
- Monitoring of external service failures.
- Application-level error handling.

Observability requirements continue to evolve alongside the operational needs of the platform.

---

## Development & Deployment

The application uses containerized environments to maintain consistency across development, testing, and production.

Separate Docker configurations are maintained for different environments.

GitHub Actions provides automated CI/CD workflows to support repeatable builds, validation, and deployment.

<!-- Add the CI/CD pipeline diagram here. -->

<!-- Add the production infrastructure diagram here. -->

### Local Development

Requirements:

- Python
- uv
- Docker
- Docker Compose
- PostgreSQL
- Redis

Clone the repository:

```bash
git clone https://github.com/AbelChocca/gallery-chocca-backend.git
cd gallery-chocca-backend
```

Install the Python dependencies:

```bash
uv sync
```

Configure the required environment variables for the local environment before starting the application.

The repository includes development and testing Docker Compose configurations, along with a Makefile for project-specific workflows.

Review these configurations before running the services.

---

## Engineering Challenges

Developing and maintaining a real-world retail platform introduces challenges beyond implementing basic CRUD operations.

Some of the engineering areas addressed throughout the project include:

### Inventory Consistency

Maintaining consistent stock information across product variants, physical locations, and inventory movements.

### Business Workflow Coordination

Coordinating operations that involve orders, payments, inventory, and external service integrations.

### Security Boundaries

Separating customer-facing functionality from administrative and operational capabilities.

### Infrastructure Costs

Evaluating cloud deployment alternatives while balancing reliability, performance, maintainability, and operational costs.

### Evolving Business Requirements

Adapting the application architecture and data model as new operational requirements emerge.

---

## Project Status

**Active development and continuous improvement.**

Galería Chocca is a real-world software product that continues to evolve alongside the business.

Future development focuses on:

- Expanding retail and inventory management capabilities.
- Improving operational automation.
- Enhancing application reliability and observability.
- Increasing automated test coverage.
- Improving business reporting and analytics.
- Refining architecture as business requirements grow.

---

## Author

**Abel Chocca**

Software Engineering Student — Backend Engineering, Cloud & Applied AI.

This project is part of my ongoing experience designing, developing, deploying, and maintaining software for real business requirements.

[GitHub](https://github.com/AbelChocca) ·
[LinkedIn](https://www.linkedin.com/in/abel-chocca/) ·
[Email](mailto:abel.chocca.dev@gmail.com)
