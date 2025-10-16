# Design Guidelines: CRUD API Testing Interface

## Design Approach
**Selected Approach:** Design System with API Testing Tool Inspiration

This is a utility-focused application for testing CRUD operations. Drawing inspiration from professional API testing tools like Postman and Insomnia, combined with Material Design principles for information-dense applications. The interface prioritizes clarity, efficiency, and developer experience.

**Key Design Principles:**
- Clarity over decoration: Every element serves a functional purpose
- Scannable layouts: Clear visual hierarchy for quick comprehension
- Immediate feedback: Visual confirmation of all actions
- Developer-friendly: Code-readable fonts and proper syntax highlighting

---

## Core Design Elements

### A. Color Palette

**Dark Mode (Primary):**
- Background Base: 222 15% 10%
- Surface: 222 15% 15%
- Surface Elevated: 222 15% 18%
- Border: 222 10% 25%
- Text Primary: 220 10% 95%
- Text Secondary: 220 5% 70%
- Primary Action: 210 100% 55% (Blue for primary CTAs)
- Success: 142 70% 45% (Green for GET, successful operations)
- Warning: 38 90% 55% (Orange for PUT/PATCH)
- Error: 0 70% 55% (Red for DELETE, errors)
- Info: 201 90% 50% (Cyan for POST)

**Light Mode:**
- Background Base: 0 0% 98%
- Surface: 0 0% 100%
- Surface Elevated: 220 15% 97%
- Border: 220 10% 88%
- Text Primary: 222 15% 15%
- Text Secondary: 220 5% 45%
- Same accent colors as dark mode with adjusted opacity

### B. Typography

**Font Families:**
- Interface: 'Inter' (Google Fonts) - For all UI elements, labels, buttons
- Monospace: 'JetBrains Mono' (Google Fonts) - For code, JSON responses, IDs

**Type Scale:**
- Hero/Page Title: text-3xl font-bold (30px)
- Section Headers: text-xl font-semibold (20px)
- Card Titles: text-lg font-medium (18px)
- Body Text: text-base (16px)
- Labels: text-sm font-medium (14px)
- Code/Data: text-sm font-mono (14px monospace)
- Helper Text: text-xs text-secondary (12px)

### C. Layout System

**Spacing Primitives:** Use Tailwind units of 2, 4, 6, 8, 12, 16
- Micro spacing (between related elements): 2, 4
- Component internal padding: 4, 6
- Section gaps: 8, 12
- Major layout separations: 16

**Grid Structure:**
- Main container: max-w-7xl mx-auto px-6
- Two-column layout for forms + results: grid-cols-1 lg:grid-cols-2 gap-8
- Card grids: grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-6

---

## D. Component Library

### Navigation/Header
- Fixed header with app title "API CRUD Tester"
- Dark mode toggle (moon/sun icon)
- Subtle shadow: shadow-sm
- Height: h-16
- Background: bg-surface with border-b

### HTTP Method Badge Components
- Small colored pills indicating request type
- GET: bg-success/20 text-success border-success/30
- POST: bg-info/20 text-info border-info/30
- PUT: bg-warning/20 text-warning border-warning/30
- DELETE: bg-error/20 text-error border-error/30
- PATCH: bg-purple-500/20 text-purple-400 border-purple-500/30
- Size: px-3 py-1 text-xs font-mono rounded-full border

### Form Cards
- Background: bg-surface-elevated
- Border: border border-border
- Rounded: rounded-lg
- Padding: p-6
- Shadow: shadow-md
- Input fields with labels above
- Submit buttons color-coded to HTTP method

### Data Display Cards (for listing items)
- Similar container styling to forms
- Header with title and action buttons
- Dividers between items: border-b border-border
- Hover state: hover:bg-surface transition
- Action buttons (Edit/Delete) in flex justify-end

### Response Viewer
- Code block style container
- Background: bg-black/40 (in dark mode)
- Monospace font
- Syntax-highlighted JSON (use simple color coding: keys in cyan, strings in green, numbers in orange)
- Scrollable: max-h-96 overflow-auto
- Border: border border-success (for 2xx), border-error (for errors)

### Tables (for listing all records)
- Full-width with alternating row colors
- Sticky header: sticky top-0 bg-surface
- Compact cells: px-4 py-3
- Monospace for IDs and dates
- Action column with icon buttons

### Buttons
- Primary: bg-primary hover:bg-primary/90 text-white
- Secondary: bg-surface-elevated hover:bg-surface border border-border
- Danger: bg-error hover:bg-error/90 text-white
- Size: px-4 py-2 rounded-md font-medium
- Icons from Heroicons

### Status Indicators
- Small dot + text for record status
- Active: bg-success
- Pending: bg-warning
- Completed: bg-info
- Circle: w-2 h-2 rounded-full inline-block mr-2

### Empty States
- Centered icon + message
- Subdued colors: text-secondary
- Helpful action button below
- Icon size: w-16 h-16 text-border

---

## E. Animations

**Minimal, Functional Only:**
- Fade in for responses: animate-fadeIn (0.2s)
- Loading spinners for API calls
- Button hover transitions: transition-colors duration-150
- NO scroll animations, parallax, or decorative motion

---

## Page Structure

### Main Dashboard Layout
1. **Header** (full-width, fixed)
2. **Main Content Area** (two-column on desktop)
   - Left Column: Forms (Create/Update)
   - Right Column: Response viewer + Recent actions log
3. **Below Fold**: Data grid showing all records
4. **Footer**: Minimal with project info and GitHub link

### Component Sections
- "Create New Record" form (always visible, collapsible on mobile)
- "All Records" table/grid (paginated if >10 items)
- "API Response Log" (last 5 operations)
- "Quick Actions" toolbar (Refresh, Clear, Export)

---

## Images

**No hero image needed.** This is a utility application.

**Icon Usage:**
- Heroicons for all UI icons (check, x, pencil, trash, plus, refresh)
- HTTP method icons in colored badges
- Status indicators as colored dots

---

## Dark Mode Implementation
Maintain consistent dark mode across entire application. All form inputs, text fields, select dropdowns, and textareas must use dark-appropriate styling:
- Input backgrounds: bg-surface
- Input borders: border-border focus:border-primary
- Input text: text-primary
- Placeholder text: placeholder:text-secondary

---

## Key UX Patterns
- Forms auto-clear after successful submission
- Toast notifications for success/error (top-right, 3s duration)
- Confirmation modal for DELETE operations
- Optimistic UI updates with rollback on error
- Real-time validation feedback in forms
- Keyboard shortcuts displayed in tooltips (Ctrl+Enter to submit)

This interface prioritizes developer productivity with clear, functional design that gets out of the way and lets users focus on testing their API.