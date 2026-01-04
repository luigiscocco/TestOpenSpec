# Change: Implement FIFO Lot Stacking in Bar Charts

## Why
The current lot stacking visualization does not follow a consistent FIFO (First-In-First-Out) pattern. When new lots are added to a production line, they should appear at the bottom of the stack and push existing lots upward, creating an intuitive visual representation of the lot queue where the oldest lot is on top (being consumed first) and the newest lot is at the bottom.

## What Changes
- Change the visual stacking order from reverse-chronological to chronological (FIFO)
- Update the flex layout direction from `flex-col-reverse` to `flex-col`
- Ensure the first lot added appears at the bottom, with subsequent lots stacking above it
- Maintain the "active lot" indicator (index 0) as the top-most lot being consumed

## Impact
- Affected specs: `visual-representation` (existing capability)
- Affected code: `src/dashboard v6.html:259, 317` (flex layout direction for lot bar containers)
- Visual change: Lot stacking order will be reversed - newest lots at bottom, oldest at top
- No breaking changes to data structure or functionality
- Active lot consumption logic remains unchanged
