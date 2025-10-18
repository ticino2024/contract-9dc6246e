# WeatherFlow API - Service Contract

Service contract for weather forecast API with location-based predictions.

## 📋 Contract Document

The complete service contract specification is available in [CONTRACT.md](./CONTRACT.md).

## 🌤️ Service Overview

**WeatherFlow** is a comprehensive weather forecast API that provides accurate, location-based weather predictions with:

- Real-time current weather conditions
- Hourly forecasts (up to 48 hours)
- Daily forecasts (up to 14 days)
- Severe weather alerts
- Multi-location support
- Global coverage

## 🏗️ Architecture

- **Frontend**: React 18 + TypeScript + Tailwind CSS
- **Backend**: FastAPI (Python 3.11+) + PostgreSQL + Redis
- **External APIs**: OpenWeatherMap, Google Geocoding
- **Deployment**: Docker + Kubernetes

## 📚 What's Included

The service contract includes comprehensive specifications for:

1. **Service Overview** - Business objectives and key features
2. **System Architecture** - Component diagrams and technology stack
3. **Frontend Specifications** - UI/UX requirements and component structure
4. **Backend Specifications** - API endpoints, data models, business logic
5. **Data Models** - Complete database schema with relationships
6. **API Specifications** - REST endpoints with request/response examples
7. **Non-Functional Requirements** - Performance, security, scalability
8. **Development Workflow** - Setup instructions and best practices

## 🚀 Quick Start

See the [CONTRACT.md](./CONTRACT.md) document for detailed:
- Local development setup
- API endpoint documentation
- Database schema
- Deployment instructions

## 📝 Notes

This contract was generated based on the requirement: *"Create a weather forecast API with location-based predictions"*

**Key Design Decision**: No response caching layer to ensure fresh weather data on every request.
