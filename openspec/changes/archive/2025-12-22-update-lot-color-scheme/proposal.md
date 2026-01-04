# Change: Update Lot Color Scheme to Yellow Scale

## Why
The current lot visualization uses a multi-color palette (red, orange, yellow, green, blue, purple, etc.) which can make it difficult to visually distinguish lots based on their operational characteristics. Using a yellow color scale will provide better visual consistency and improve readability of the lot stack visualization in the production line bar charts.

## What Changes
- Replace the multi-color `COLORS` constant with a yellow-scale palette
- Update lot color assignment to use only yellow color variations
- Maintain existing color randomization logic to ensure lots remain visually distinguishable

## Impact
- Affected specs: `visual-representation` (new capability)
- Affected code: `src/dashboard v6.html:463` (COLORS constant definition)
- Visual change: All lot bars in the production line charts will display in yellow color variations
- No breaking changes to data structure or functionality
