# Taqa - Industrial Facility Management Platform

A comprehensive web-based platform for managing industrial facilities, field visits, and operational workflows.

## 🚀 Features

- **Industrial Facility Management** - Complete facility registration and data management
- **Field Visit System** - Comprehensive field inspection and reporting workflows
- **Interactive Mapping** - Geographic visualization using Leaflet.js
- **Notification System** - Real-time internal user notifications
- **Analytics & Reporting** - Advanced dashboards and data visualization
- **Role-Based Access Control** - Advanced permission management system
- **Request Workflow** - Streamlined request processing and tracking

## 🏗️ Technical Architecture

### Backend Stack
- **ASP.NET Core MVC** - Main application framework
- **Entity Framework Core** - Database ORM layer
- **Identity Framework** - Authentication and authorization
- **Repository Pattern** - Data access abstraction layer

### Frontend Stack
- **Razor Pages** - Server-side rendered UI components
- **Bootstrap 5** - Responsive CSS framework
- **JavaScript/jQuery** - Client-side interactivity
- **Leaflet.js** - Interactive mapping capabilities

## 📁 Project Structure
```
Controllers/ - Application controllers
├── Admin/ - System administration
├── Charts/ - Reports and analytics
├── FieldVisitForms/ - Field inspection management
├── Maps/ - Interactive mapping
└── Requests/ - Workflow request system

Models/ - Data models and business entities
├── ViewModels/ - Presentation layer models
└── Repositories/ - Data access patterns

Views/ - UI templates and pages
wwwroot/ - Static assets
├── assets/ - Libraries and resources
├── css/ - Custom stylesheets
└── js/ - Client-side scripts
```


## 🔐 Security & Access Control

- Advanced role-based permissions system
- Granular access control for all features
- Custom security policies and authorization handlers

## 🗄️ Data Management

- **SQL Server** - Primary database system
- **EF Core Migrations** - Database version control
- **Multi-model Architecture** - Facilities, requests, users, attachments

## 🛠️ Installation & Setup

### Prerequisites
- .NET 6.0 SDK or later
- SQL Server 2019+
- Modern web browser

### Quick Start
1. Clone the repository
2. Configure database connection in `appsettings.json`
3. Run database migrations:
   ```
   dotnet ef database update
   ```
4. Build and run the application:
   ```
   dotnet run
   ```

## 📈 Modules Overview
Facility Management
- Complete lifecycle management for industrial facilities including:
- Main facility data
- Production capacity tracking
- Workforce management
- Machine and equipment registry

## Field Operations
- Comprehensive field visit system featuring:
- Digital inspection forms
- Technical specialist reports
- Visit approval workflows
- Historical data tracking

## Business Intelligence
- Advanced analytics including:
- Interactive charts and graphs
- Statistical reporting
- Real-time dashboard updates
- Export capabilities
   
