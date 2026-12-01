# Bladys — Restaurant Order & Payment Management

A restaurant order management application built with **Python, FastAPI, and PostgreSQL**, focused on reliable backend operations and data integrity.

## Overview

Bladys explores the technical challenges involved in managing restaurant orders, payment verification, and order lifecycle transitions.

The backend implements mechanisms to protect data consistency, handle repeated requests, and prevent conflicting order modifications.

## Technical Highlights

- **REST APIs:** Order, menu, payment, and authentication-related endpoints.
- **PostgreSQL:** Relational data modeling, constraints, and transactional operations.
- **Idempotency:** Protection against duplicate order creation from repeated requests.
- **Concurrency Control:** Row locking and version checks for conflicting operations.
- **Testing:** Automated tests, including PostgreSQL integration and concurrency scenarios.
- **Deployment:** Docker configuration and Linux service operations.

## Tech Stack

Python · FastAPI · PostgreSQL · SQLAlchemy · Alembic · Pytest · Docker

## Project Status

Independent software development project. The repository contains implemented backend features and development tooling; it should not be interpreted as a certified production payment platform.

## Documentation

Include local setup instructions, environment variables, database migrations, testing procedures, architecture notes, and known limitations.
