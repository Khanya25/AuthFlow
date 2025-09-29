# Overview

This is a Flask-based clinic appointment system with role-based authentication. The application provides user registration and login functionality with support for multiple user roles (admin, user, doctor). After login, users access a clinic appointment dashboard. It uses Flask-Login for session management and SQLAlchemy for database operations with a SQLite backend.

# Recent Changes

**September 29, 2025**
- Updated dashboard to display clinic appointment system interface with stat cards and appointment sections
- Changed color palette from purple gradient to white background with blue accents (#2563eb)
- Added clinic-themed header and improved dashboard layout with responsive grid design

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Web Framework
- **Technology**: Flask (Python web framework)
- **Rationale**: Lightweight, flexible framework suitable for building authentication-based applications with minimal overhead
- **Structure**: Single-file application (`app.py`) with separation of concerns through models module

## Authentication & Authorization
- **Solution**: Flask-Login extension
- **Rationale**: Industry-standard library for handling user sessions, providing decorators for protected routes and user state management
- **Password Security**: Werkzeug's security helpers for password hashing
- **Role System**: Three-tier role-based access control (admin, user, doctor) stored in user model

## Data Layer
- **ORM**: Flask-SQLAlchemy
- **Database**: SQLite (`users.db`)
- **Rationale**: SQLite chosen for simplicity and portability; suitable for development and small-scale deployments
- **Schema**: Single `User` model with fields for id, email (unique), hashed password, and role
- **Note**: While currently using SQLAlchemy with SQLite, the ORM abstraction allows for easy migration to PostgreSQL or other databases if needed

## Frontend Architecture
- **Template Engine**: Jinja2 (Flask's default)
- **Styling**: Inline CSS with white background and blue accents (#2563eb), clean card-based layouts
- **Pages**: Login, Register, and Clinic Dashboard views
- **Design Pattern**: Server-side rendering with form-based interactions
- **Color Palette**: White (#ffffff) background, light gray (#f5f7fa) page background, blue primary (#2563eb), blue hover (#1d4ed8)

## Session Management
- **Secret Key**: Configurable via `SESSION_SECRET` environment variable with fallback to development key
- **Login View**: Automatic redirect to login page for unauthenticated users accessing protected routes

## Application Flow
- **Root Route**: Redirects authenticated users to dashboard, others to login
- **Registration**: Validates role selection, checks for duplicate emails, creates new users
- **Protected Routes**: Dashboard and other authenticated routes use `@login_required` decorator
- **Dashboard**: Displays clinic appointment system interface with stats, upcoming appointments, and user information

# External Dependencies

## Python Packages
- **Flask**: Core web framework
- **Flask-Login**: User session management and authentication
- **Flask-SQLAlchemy**: Database ORM integration
- **Werkzeug**: Security utilities for password hashing (included with Flask)

## Database
- **SQLite**: File-based relational database (`users.db`)
- **Location**: Local filesystem in application directory

## Environment Variables
- **SESSION_SECRET**: Secret key for session encryption and security (optional, defaults to `'dev-secret-key'`)

## No External Services
This application currently operates standalone without external API integrations, third-party authentication providers, or cloud services.