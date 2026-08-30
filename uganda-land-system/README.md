# Uganda Land Verification & Property Transaction Management System

An immutable land verification and property transaction management system designed for Ugandan land ownership tenure types (Mailo, Freehold, Leasehold, Customary).

## Features

- **GIS Mapping Integration**: GPS boundary plotting using PostGIS
- **Verified Checklists**: Standardized verification workflows for lawyers and buyers
- **SMS Notifications**: Real-time alerts for title search updates and transaction status changes
- **Dispute History Log**: Immutable audit trail for all land disputes
- **Multi-Tenure Support**: Full support for all Ugandan land tenure types

## Project Structure

```
uganda-land-system/
├── docs/
│   └── database_erd.sql          # Complete database schema with ERD
├── wireframes/
│   └── figma_wireframe_instructions.md  # Detailed Figma design specifications
└── README.md                     # This file
```

## Database Schema

The database ERD (`docs/database_erd.sql`) includes:

### Core Tables
- **users**: System users (lawyers, buyers, sellers, surveyors, verifiers, admins)
- **land_parcels**: Property records with GIS boundaries (PostGIS geometry)
- **ownership_history**: Historical ownership tracking for immutability
- **transactions**: Property transaction records
- **transaction_documents**: Document management for transactions

### Verification System
- **verification_checklist_templates**: Standardized checklists per tenure type
- **verification_checklist_items**: Individual checklist items
- **parcel_verifications**: Verification instances for specific parcels
- **verification_results**: Results for individual checklist items

### Dispute Management
- **disputes**: Active dispute records
- **dispute_history_log**: Immutable audit trail of all dispute actions

### Notification System
- **sms_notifications**: SMS alert queue
- **sms_delivery_log**: Immutable delivery tracking

### Audit & Immutability
- **boundary_audit_log**: Track all boundary changes
- **system_audit_log**: System-wide immutable action log

### Key Features
- PostgreSQL with PostGIS extension for GIS functionality
- Automatic triggers for immutable logging
- Views for dashboard data aggregation
- Sample data for testing

## Figma Wireframe Instructions

The wireframe specifications (`wireframes/figma_wireframe_instructions.md`) include:

### Design System
- Color palette (Ugandan flag-inspired)
- Typography (Inter + Roboto Mono)
- Component library (Atoms, Molecules, Organisms, Templates)

### Page Specifications
1. **Dashboard**: Stats cards, recent transactions, active disputes, quick actions
2. **Land Parcels**: List/map view toggle, filters, parcel cards with GIS thumbnails
3. **Transaction Details**: Two-column layout, parties involved, documents, timeline
4. **GIS Map View**: Full-screen map with boundary overlays, layer controls
5. **Verification Checklist**: Queue management, detailed checklist modal
6. **Disputes**: Dispute table, detail page with immutable history log
7. **SMS Alerts**: Notification management, compose modal, delivery tracking
8. **Mobile Responsive**: Bottom navigation, adaptive layouts

### Technical Specs
- Desktop: 1440x1024px
- Mobile: 375x812px (iPhone X/11/12)
- WCAG 2.1 AA accessibility compliance
- Interactive prototyping flows
- Developer handoff notes with design tokens

## Tenure Types Supported

1. **Mailo**: Traditional land tenure unique to Uganda
2. **Freehold**: Absolute ownership with no time limit
3. **Leasehold**: Time-bound ownership through lease agreement
4. **Customary**: Traditional community-based land ownership

## Immutability Features

- All dispute changes automatically logged to `dispute_history_log`
- Boundary modifications tracked in `boundary_audit_log`
- System-wide audit trail in `system_audit_log`
- Database triggers prevent unauthorized modifications
- Visual indicators in UI for immutable records

## SMS Alert Types

- Title Search Initiated
- Verification Complete
- Dispute Logged
- Transaction Status Change
- Boundary Confirmed

## Technology Stack Recommendations

### Backend
- **Database**: PostgreSQL 14+ with PostGIS 3.0+
- **API**: Node.js/Express or Python/FastAPI
- **SMS Gateway**: Africa's Talking, Twilio, or local Ugandan provider

### Frontend
- **Framework**: React.js or Vue.js
- **Maps**: Leaflet or Mapbox GL JS
- **UI Library**: Material-UI or custom implementation from Figma specs

### Infrastructure
- **Hosting**: AWS/Azure with Uganda region proximity
- **Offline Support**: Service workers for poor connectivity areas
- **Security**: SSL/TLS, role-based access control, audit logging

## Getting Started

### Database Setup

```bash
# Install PostgreSQL with PostGIS
sudo apt-get install postgresql postgresql-contrib postgis

# Create database
createdb uganda_land_system

# Enable PostGIS
psql -d uganda_land_system -c "CREATE EXTENSION postgis;"

# Run schema
psql -d uganda_land_system -f docs/database_erd.sql
```

### Figma Setup

1. Create new Figma file
2. Set up frames: Desktop (1440x1024) and Mobile (375x812)
3. Import color styles from design tokens
4. Create component library following the specifications
5. Build pages according to wireframe instructions
6. Set up interactive prototypes for key user flows

## Compliance & Standards

- Ugandan Land Act Cap 227
- National Land Policy 2013
- WCAG 2.1 AA Accessibility
- GDPR-style data protection principles
- Ugandan Data Protection and Privacy Act, 2019

## License

This system design is provided for implementation by authorized Ugandan land registry authorities and licensed developers.

---

**Version**: 1.0  
**Created**: 2024  
**Contact**: For questions about this system design, refer to the Uganda Ministry of Lands, Housing and Urban Development.
