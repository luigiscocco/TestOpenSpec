# Archive Folder Structure

This document provides a visual overview of the archived changes in the OpenSpec system.

## Directory Tree

```
openspec/changes/archive/
│
└── 2025-12-22-update-lot-color-scheme/
    ├── proposal.md                        # Change proposal document
    ├── tasks.md                          # Implementation checklist
    └── specs/                            # Spec deltas applied
        └── visual-representation/
            └── spec.md                   # Visual representation requirements
```

## Archive Contents

### 2025-12-22-update-lot-color-scheme

**Archived Date**: December 22, 2025
**Status**: ✓ Complete and Deployed
**Specs Created**: 1 (visual-representation)

#### Files Overview

| File | Purpose | Status |
|------|---------|--------|
| `proposal.md` | Change rationale and impact analysis | ✓ Complete |
| `tasks.md` | Implementation checklist (18 tasks) | ✓ All tasks completed |
| `specs/visual-representation/spec.md` | Delta requirements for lot color scheme | ✓ Applied to main specs |

#### Change Summary

**What Changed:**
- Replaced multi-color lot palette with yellow-scale color scheme
- Updated COLORS constant in `src/dashboard v6.html:463`
- Implemented 10 distinct yellow shades for lot visualization

**Requirements Added:**
1. Lot Color Scheme (3 scenarios)
2. Color Palette Definition (2 scenarios)

**Impact:**
- Visual change to lot bars in production line charts
- Updated lot color indicators in sidebar
- Improved visual consistency across dashboard

---

## Archive Naming Convention

Archives follow the pattern: `YYYY-MM-DD-{change-id}`

- **Date prefix**: ISO 8601 date format (YYYY-MM-DD)
- **Change ID**: Original kebab-case change identifier
- **Example**: `2025-12-22-update-lot-color-scheme`

## Related Specifications

Changes in this archive created or modified the following specifications:

- `openspec/specs/visual-representation/` ← Created by update-lot-color-scheme

---

*Generated: 2025-12-22*
*OpenSpec Version: 1.0*
