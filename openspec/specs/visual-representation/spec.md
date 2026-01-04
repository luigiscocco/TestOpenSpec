# visual-representation Specification

## Purpose
TBD - created by archiving change update-lot-color-scheme. Update Purpose after archive.
## Requirements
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

### Requirement: FIFO Lot Stacking Order
The system SHALL display lots in a First-In-First-Out (FIFO) visual stacking order where the oldest lot appears at the top and the newest lot appears at the bottom.

#### Scenario: New lot added to empty line
- **WHEN** a lot is assigned to a production line with no existing lots
- **THEN** the lot SHALL appear at the bottom of the lot bar container

#### Scenario: New lot added to line with existing lots
- **WHEN** a new lot is assigned to a production line that already has one or more lots
- **THEN** the new lot SHALL appear at the bottom of the stack, below all existing lots

#### Scenario: Multiple lots stacked chronologically
- **WHEN** multiple lots are stacked on the same production line
- **THEN** lots SHALL be visually arranged from bottom to top in chronological order (oldest at top, newest at bottom)

#### Scenario: Active lot position
- **WHEN** lots are displayed in the stack
- **THEN** the active lot being consumed (first in array, index 0) SHALL appear at the top of the visual stack

#### Scenario: Lot consumption removes top lot
- **WHEN** the active lot is fully consumed and marked as consumed
- **THEN** it SHALL be removed from the stack and the next lot SHALL move to the top position

