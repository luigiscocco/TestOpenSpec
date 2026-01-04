# Visual Representation - Spec Delta

## ADDED Requirements

### Requirement: Lot Color Scheme
The system SHALL use a yellow-based color scale for all lot visualizations to provide consistent and readable visual representation across the dashboard.

#### Scenario: Lot bar colors in production lines
- **WHEN** lots are displayed in the production line bar charts (Taglio and Imballo departments)
- **THEN** each lot bar SHALL be rendered using a color from the yellow color scale palette

#### Scenario: Lot color indicators in sidebar
- **WHEN** lots are displayed in the right sidebar (In Linea and Fuori Linea tabs)
- **THEN** the lot color indicator stripe SHALL use a color from the yellow color scale palette

#### Scenario: Multiple lots visual distinction
- **WHEN** multiple lots are stacked on the same production line
- **THEN** each lot SHALL have a distinct yellow shade to allow visual differentiation

### Requirement: Color Palette Definition
The system SHALL define a yellow color scale palette with sufficient variations for lot identification.

#### Scenario: Color palette size
- **WHEN** the color palette is initialized
- **THEN** it SHALL contain at least 8 distinct yellow-scale color values in hexadecimal format

#### Scenario: Random color assignment
- **WHEN** a new lot is created
- **THEN** a color SHALL be randomly selected from the yellow color scale palette and assigned to the lot
