# RIVET Design System Collaboration

Protocol for requesting design system changes from RIVET (Design System Guardian).

## When to Request from RIVET

Request from RIVET when you need:
- New component not in the design system
- New variant of existing component
- New icon or illustration
- New layout pattern or grid system
- Modified component behavior or API
- New design token (color, spacing, typography)

## Request Format

```markdown
## Request to RIVET

**Component**: [ComponentName] or "New Component"
**Need**: [Brief description of what you need]
**Use case**: [Where and how this will be used]
**Proposed API**: [Props/variants you expect]
**Visual differences**: [How it differs from existing]
**Priority**: [High/Medium/Low]
```

## Request Examples

### New Variant

```markdown
## Request to RIVET

**Component**: EventCard
**Need**: Compact variant for dense list views
**Use case**: Sidebar event list showing 20+ events, dashboard widgets
**Proposed API**: 
- `<EventCard variant="compact" />`
- Same props as default, just different visual treatment
**Visual differences**:
- No description text
- Smaller padding (p-2 vs p-4)
- Inline status badge instead of corner position
- Single-line layout
**Priority**: High (blocking dashboard implementation)
```

### New Component

```markdown
## Request to RIVET

**Component**: New - TimelineStepper
**Need**: Visual timeline for event steps/milestones
**Use case**: Event detail page showing event lifecycle
**Proposed API**:
```tsx
<TimelineStepper
  steps={steps}
  currentStep={2}
  orientation="vertical" | "horizontal"
  onStepClick={(stepId) => void}
/>
```
**Visual requirements**:
- Connecting line between steps
- Status indicators (pending/active/completed/skipped)
- Step labels and optional descriptions
- Clickable steps for navigation
**Priority**: Medium
```

### New Icon

```markdown
## Request to RIVET

**Component**: Icon
**Need**: New icon for "crew assignment" action
**Use case**: Crew assignment button, crew section headers
**Proposed API**: `<Icon name="crew-assign" />`
**Visual requirements**:
- Should suggest "person + plus" or "group + action"
- Works at 16px, 20px, 24px sizes
- Matches existing icon stroke width
**Priority**: Low
```

### Modified Behavior

```markdown
## Request to RIVET

**Component**: Table
**Need**: Sticky header option for long scrollable tables
**Use case**: Crew list, catalog list with 50+ items
**Proposed API**: `<Table stickyHeader />`
**Behavior**:
- Header row stays visible when scrolling
- Should work with existing sorting/selection features
- Needs z-index management for overlapping elements
**Priority**: Medium
```

## After Submitting Request

1. **Wait for RIVET response** – RIVET may approve, adjust, or reject
2. **Use exactly what RIVET provides** – Don't modify the component yourself
3. **Provide feedback** – If the provided solution doesn't work, explain why
4. **Update your screens** – Replace any placeholders with the real component

## What NOT to Do

- ❌ Create custom styled components that bypass the design system
- ❌ Copy-paste and modify design system component code
- ❌ Import icons directly from icon libraries
- ❌ Use arbitrary Tailwind classes for spacing/colors (use tokens)
- ❌ Implement "temporary" solutions that become permanent

## Temporary Workarounds

If you must proceed before RIVET responds:

1. Use the closest existing component with a TODO comment
2. Document the workaround clearly
3. Track in a "design debt" list
4. Replace immediately when RIVET provides the real component

```tsx
// TODO: Replace with EventCard variant="compact" when available (RIVET request pending)
<EventCard className="[&>p]:hidden [&]:p-2" {...props} />
```
