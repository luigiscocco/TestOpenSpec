# Implementation Tasks

## 1. Update Layout Direction
- [x] 1.1 Change flex-col-reverse to flex-col in Taglio department lot container `src/dashboard v6.html:259`
- [x] 1.2 Change flex-col-reverse to flex-col in Imballo department lot container `src/dashboard v6.html:317`

## 2. Validation
- [x] 2.1 Verify FIFO stacking order in Taglio department charts
- [x] 2.2 Verify FIFO stacking order in Imballo department charts
- [x] 2.3 Verify oldest lot (index 0) appears at top with active indicator
- [x] 2.4 Verify newest lot appears at bottom when added
- [x] 2.5 Test lot consumption - confirm top lot is consumed first
- [x] 2.6 Test multiple lot additions - confirm each new lot stacks at bottom

## 3. Visual Verification
- [x] 3.1 Verify lot bars stack correctly from bottom to top
- [x] 3.2 Verify transition animations work smoothly with new layout
- [x] 3.3 Verify active lot indicator (ring) displays on top-most lot
- [x] 3.4 Verify consumption overlay displays correctly on active lot
