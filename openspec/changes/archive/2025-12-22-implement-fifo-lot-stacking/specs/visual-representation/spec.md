# Visual Representation - Spec Delta

## ADDED Requirements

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
