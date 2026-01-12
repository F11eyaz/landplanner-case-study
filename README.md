# landplanner-case-study
Overview of my contributions to Landplanner, an internal geospatial land management system: responsibilities, tech stack and architecture notes

# Landplanner – Geospatial Land Management Platform

## Overview

Landplanner is an internal web platform used at BI Group, a large construction and development company in Kazakhstan.  
The idea is simple: put all information about land plots, projects and zoning rules on one interactive map, so planners and analysts don’t have to jump between cadastral portals, Excel files and internal systems.

## Context

Before Landplanner, a lot of data lived in different places and formats.  
People relied on:

- government cadastral websites,
- separate internal databases,
- spreadsheets maintained by different departments.

This made it hard to answer basic questions like:

- what exactly we own in a given area,
- how it overlaps with existing or competitor projects,
- what restrictions apply to a specific land plot.

Landplanner was created to centralize this information and give non-technical users a single map-based tool for analysis and decision making.

## My role

I worked as a full-stack developer on Landplanner.

In practice:

- backend: NestJS, PostgreSQL, TypeORM, plus some Python/FastAPI microservices;
- frontend: React, TypeScript, Redux Toolkit, Material UI;
- a lot of work around geospatial data, map layers and filters;
- end-to-end ownership: from database schema and API design to UI components and UX on the map.

I was responsible for taking features from idea to production and keeping them usable for people who are not developers.

## Tech stack

- **Frontend:** React, TypeScript, Redux Toolkit, Material UI, Leaflet  
- **Backend:** NestJS (TypeScript), TypeORM, PostgreSQL (with geometry columns and indexes)  
- **Microservices:** Python, FastAPI for data processing and integrations  
- **Messaging:** Apache Kafka for syncing data with other internal systems  
- **Storage:** S3-compatible object storage for imports/exports  
- **Infra:** Docker, GitLab CI  

## Key contributions

### 1. Map and geospatial features

- Exposed land plots, zoning layers and project geometries through REST APIs using PostgreSQL geometry types.
- Added server-side filtering and pagination for large map layers (by city, status, area, project, etc.) so the UI stays responsive even on big datasets.
- Built React components to:
  - render different layers on the map,
  - show or hide them,
  - open a detailed view of a land plot or project on click.

### 2. Linking land plots and projects

- Designed the data model and API to connect land plots with internal projects (junction tables, validations, business rules).
- Implemented NestJS services to:
  - assign projects to plots,
  - update areas,
  - remove links,
  - validate edge cases (over-allocation of area, duplicates, missing entities),
  - log all actions for audit.
- On the frontend, added views and tables where users can manage these links directly from the map or a document screen.

### 3. Imports, exports and file handling

- Implemented endpoints to upload and download files (for example, Excel reports and map extracts).
- Used S3-compatible storage for file content and PostgreSQL for metadata (file name, size, mime type, author).
- Built export flows so analysts can select a set of plots or projects in the UI and download a ready-to-use Excel report.

### 4. Kafka-based data sync

- Helped integrate Apache Kafka to keep Landplanner in sync with other systems (for example, CRM or accounting).
- Wrote NestJS consumers that:
  - read events from Kafka,
  - validate payloads,
  - apply changes to PostgreSQL (with transactions where needed),
  - handle and log errors instead of silently failing.

### 5. Python/FastAPI microservices

- Used Python and FastAPI for small microservices when it was faster or more convenient than adding everything into the main NestJS app.
- Typical tasks:
  - preprocessing and normalizing input data from other systems,
  - running specific geospatial or data cleaning jobs,
  - exposing this functionality via internal HTTP APIs or Kafka.

## Technical choices

### Server-side everything for lists and maps

All heavy lists and map data are paginated, sorted and filtered on the server. Queries are built with TypeORM, and we rely on appropriate indexes (including GIST for geometry) to keep response times acceptable.

### Explicit joins and computed fields

Complex screens often show data from multiple related entities. We use explicit joins and computed columns in SQL for sorting and filtering, instead of trying to handle everything in memory on the backend or frontend.

### Audit and safety

Operations that change links between plots and projects are always logged with action type, status and user. This matches the business expectation: people need to know who changed what when decisions worth a lot of money depend on this data.

## Impact and metrics

| Metric | Value |
|--------|-------|
| Cities covered | 6 |
| Monthly exports/reports | 30+ |
| Land plots analyzed per month | 40 |
| Competitor polygons identified per month | 30 |

For the business, Landplanner became the single source of truth for land plots and projects. Analysts can prepare reports much faster - before, they had to manually collect data from multiple sources. Now they can see restrictions and risks directly on the map in real-time. Automated data sync means fewer manual errors and less time spent on data entry.

## Outcome and what I learned

For the business, Landplanner became a single place where planners, analysts and managers can:

- see an up-to-date picture of land plots and projects,
- understand restrictions and risks directly on the map,
- prepare analytical reports much faster than before.

For me, this project was a practical school in:

- production full-stack development with React, NestJS and PostgreSQL,
- using Python/FastAPI for focused microservices,
- working with geospatial data and performance,
- event-driven integrations via Kafka,
- building APIs and UIs that non-technical users rely on every day.


