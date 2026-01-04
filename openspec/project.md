# Project Context

## Purpose
Altesia Dashboard is a real-time production planning and monitoring system for a poultry processing facility. The application manages order allocation, production line capacity, lot tracking, and provides live simulation of manufacturing operations across cutting (Taglio) and packaging (Imballo) departments.

## Tech Stack
- Vue.js 3 (CDN-based, using Composition API)
- Tailwind CSS (CDN-based for utility-first styling)
- Font Awesome 6.0.0 (for icons)
- Vanilla JavaScript (no build process)
- Single-page HTML application

## Project Conventions

### Code Style
- Italian language for UI labels, variable names, and business domain terms
- camelCase for JavaScript variables and methods
- Component methods organized by functionality (init, selection, simulation, formatting)
- Inline Vue templates with Tailwind utility classes
- Reactive data management using Vue 3's data() and computed properties

### Architecture Patterns
- Single-file Vue application mounted on #app
- Component-based structure within Vue instance
- Reactive state management without external store (Vue's built-in reactivity)
- Event-driven simulation system using setInterval for real-time updates
- Separation of concerns: data generators, UI rendering, business logic

### Testing Strategy
- Manual testing through browser interface
- Live simulation provides visual validation
- No automated test suite currently implemented

### Git Workflow
- Project appears to be in active development
- Version tracking through filename (v6)
- No formal branching strategy documented

## Domain Context

### Manufacturing Process
- **Orders (Ordini)**: Customer orders with target quantities, delivery dates, article codes, and commessa (job numbers)
- **Production Lines (Linee)**: 20 total lines split into 2 departments (10 Taglio cutting lines, 10 Imballo packaging lines)
- **Lots (Lotti)**: Raw material batches tracked by code, weight (Kg), and remaining capacity
- **Tasks**: Work assignments linking orders to specific lines with lot allocations

### Business Rules
- Orders can only be assigned to lines in matching departments
- Lots can be "In Linea" (active on production line) or "Fuori Linea" (in storage)
- Production consumes lot weight based on box weight calculations
- Tasks progress through states: DA_FARE → IN_CORSO → COMPLETATO
- Historical data is read-only (past dates cannot be modified)
- Lines have capacity limits (400 for Taglio, 500 for Imballo)

### Data Model
- **Goods Types**: FRESCO, VENDITA GUIDATA, NON VENDIBILE
- **Line Capacity**: Measured in boxes (cs/cx)
- **Lot Weight**: Measured in kilograms (Kg)
- **Production Date**: Planning date drives data visibility and filtering

## Important Constraints
- Single-page application - all functionality in one HTML file
- No backend/API - all data generated client-side
- CDN dependencies must remain available
- Browser-based execution only
- Real-time simulation requires active browser tab
- Italian locale for number and date formatting

## External Dependencies
- **Tailwind CSS**: https://cdn.tailwindcss.com
- **Vue.js 3**: https://unpkg.com/vue@3/dist/vue.global.js
- **Font Awesome 6**: https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css

All dependencies loaded via CDN - no npm or build tooling required.
