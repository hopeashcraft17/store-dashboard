# Planning Guide

A retail grocery store operations health dashboard that enables store managers to quickly review end-of-shift status and handoff critical information to the incoming shift with confidence and clarity.

**Experience Qualities**:
1. **Professional** - Enterprise-grade tool that communicates competence and reliability through clean information architecture and restrained design
2. **Scannable** - Dense information organized hierarchically so managers can grasp store health in under 30 seconds
3. **Trustworthy** - Precise data with realistic values and specific timestamps that feel authentic rather than demo-quality

**Complexity Level**: Light Application (multiple features with basic state)
This is a single-view dashboard with no user input required - information is presented in an organized, scannable format with multiple feature areas (staffing, inventory, equipment, tasks, incidents) but minimal interactivity beyond visual presentation.

## Essential Features

### Health Score Display
- **Functionality**: Shows overall store operational health as a percentage score with visual progress indicator
- **Purpose**: Provides at-a-glance assessment of shift success and handoff readiness
- **Trigger**: Automatically calculated and displayed on page load
- **Progression**: Page loads → Score visible in prominent position → Color-coded border (green) → Progress bar visualization → Supporting text explains open items
- **Success criteria**: Manager can identify store health status within 2 seconds of viewing

### KPI Summary Cards
- **Functionality**: Displays 4 key performance indicators: Store Health, Sales Performance, Transactions, and Tasks
- **Purpose**: Surfaces the most critical operational metrics for shift handoff
- **Trigger**: Displayed on page load in prominent top row
- **Progression**: Cards render → Values visible with large typography → Supporting context provided below → Color-coded left borders indicate status
- **Success criteria**: All critical metrics visible without scrolling on tablet landscape orientation

### Staffing Status
- **Functionality**: Shows scheduled vs actual headcount, coverage percentage, overtime, and break completion
- **Purpose**: Communicates labor management effectiveness and any staffing challenges
- **Trigger**: Displayed in left column
- **Progression**: Card renders → Status pill shows severity → Metrics displayed in two-column layout → Contextual note explains variances
- **Success criteria**: Manager understands staffing situation and any coverage gaps at a glance

### Equipment Temperature Monitoring
- **Functionality**: Displays real-time temperature readings for all refrigeration units with status indicators
- **Purpose**: Critical food safety compliance - ensures cold chain integrity
- **Trigger**: Displayed in left column below staffing
- **Progression**: Card renders → Status pill shows all-clear or issues → Table shows each unit with temp and status → Recently resolved issues highlighted → Maintenance notes provided
- **Success criteria**: Any temperature breaches are immediately visible and resolution status is clear

### Inventory Health Tracking
- **Functionality**: Shows out-of-stock items, active recalls, waste/markdown summary
- **Purpose**: Ensures product availability and food safety compliance while tracking loss prevention
- **Trigger**: Displayed in middle column
- **Progression**: Card renders → Status pill shows OOS count → Three sections display critical inventory issues → Actionable information provided (nearby stock, delivery times)
- **Success criteria**: Manager knows which items are unavailable and what actions are pending

### Food Safety Compliance
- **Functionality**: Checklist of required food safety tasks and compliance items
- **Purpose**: Validates regulatory compliance and food safety standards are maintained
- **Trigger**: Displayed in middle column below inventory
- **Progression**: Card renders → Status pill shows compliance level → Checklist items displayed with completion indicators → All items green indicates full compliance
- **Success criteria**: Compliance status is immediately clear; any gaps would be obvious

### Task Management
- **Functionality**: Shows completed and open tasks for the shift with progress tracking
- **Purpose**: Ensures handoff includes clear communication about pending work
- **Trigger**: Displayed in right column
- **Progression**: Card renders → Progress bar shows completion rate → Completed tasks listed with checkmarks → Open tasks highlighted with amber warning → Action required noted
- **Success criteria**: Incoming manager knows exactly what tasks remain and why

### Incident Timeline
- **Functionality**: Chronological log of shift incidents with resolution status
- **Purpose**: Provides context for any issues that occurred and their current status
- **Trigger**: Displayed in right column below tasks
- **Progression**: Card renders → Status summary pill → Timeline entries displayed newest first → Icons and color coding show severity and resolution → Pulsing animation draws attention to open items
- **Success criteria**: Manager understands what happened during shift and what requires follow-up

## Edge Case Handling

- **No incidents** - Card still displays with "No incidents this shift" message and green status
- **Perfect compliance** - All checklist items show green checkmarks, 100% completion noted
- **Critical equipment failure** - Status pill turns red, failing units highlighted, immediate action required callout
- **Multiple staff call-outs** - Staffing card shows red status, coverage percentage drops, overtime hours appear if used
- **Zero out-of-stock items** - Inventory card shows "All items in stock" with green status
- **Expired timestamps** - Last updated time shows if data is stale (>15 minutes)

## Design Direction

The design should evoke the feeling of a professional enterprise tool used in a Microsoft 365 environment - clean, efficient, and information-dense without feeling cluttered. The aesthetic should communicate competence, reliability, and precision through restrained use of color, generous white space between dense information blocks, and a flat, no-nonsense visual language that prioritizes clarity over decoration.

## Color Selection

Microsoft Fluent design palette with strong emphasis on white surfaces and strategic color accents.

- **Primary Color**: `oklch(0.54 0.23 251.2)` (#0078D4 Microsoft Blue) - Used for brand elements, primary actions, and neutral status indicators. Communicates trust and professionalism.
- **Secondary Colors**: 
  - Success Green: `oklch(0.50 0.13 145)` (#107C10) - Equipment operational, tasks complete, compliance achieved
  - Warning Amber: `oklch(0.66 0.14 70)` (#F7B500) - Attention needed, non-critical issues
  - Background Gray: `oklch(0.96 0 0)` (#F3F2F1) - Page background, subtle differentiation from white cards
  - Border Gray: `oklch(0.88 0 0)` (#E0E0E0) - Card borders, dividers, separators
- **Accent Color**: N/A - Microsoft Fluent uses primary blue for all interactive accents
- **Foreground/Background Pairings**:
  - Background (#F3F2F1 oklch(0.96 0 0)): Text #1A1A1A (oklch(0.12 0 0)) - Ratio 14.2:1 ✓
  - Card White (#FFFFFF oklch(1 0 0)): Text #1A1A1A (oklch(0.12 0 0)) - Ratio 16.1:1 ✓
  - Primary Blue (#0078D4 oklch(0.54 0.23 251.2)): White text (#FFFFFF) - Ratio 4.6:1 ✓
  - Success Green (#107C10 oklch(0.50 0.13 145)): White text (#FFFFFF) - Ratio 5.8:1 ✓
  - Warning Amber (#F7B500 oklch(0.66 0.14 70)): Black text (#1A1A1A) - Ratio 9.2:1 ✓

## Font Selection

System font stack prioritizing Segoe UI (Windows/Microsoft standard) with appropriate fallbacks for cross-platform consistency and performance.

- **Typographic Hierarchy**:
  - Store Name: Segoe UI Bold/18px/tight letter spacing (-0.01em)
  - Shift Info: Segoe UI Regular/13px/normal letter spacing
  - KPI Values: Segoe UI Bold/32-48px/tight letter spacing (-0.02em)
  - KPI Labels: Segoe UI Semibold/11px/wide letter spacing (0.04em)/uppercase
  - Body Text: Segoe UI Regular/12-13px/normal letter spacing
  - Supporting Text: Segoe UI Regular/11-12px/slight gray (#666)

## Animations

Animations should be minimal and functional only - this is a professional tool where motion serves to draw attention to critical information rather than delight.

- **Pulsing indicator on open incidents** - Subtle opacity pulse from 1.0 to 0.6 over 2 seconds, draws attention to unresolved items without being distracting
- **No page transitions** - This is a single-view dashboard
- **No hover animations** - Except the Copilot button which darkens on hover to indicate interactivity
- **No skeleton loaders** - Data renders immediately from state

## Component Selection

- **Components**: 
  - Card (shadcn) - Base container for all information blocks with custom left border variants
  - Badge (shadcn) - Status pills for health indicators (green/amber variants)
  - Progress (shadcn) - Health score and task completion bars
  - Button (shadcn) - Copilot action button with custom Microsoft blue styling
  - Custom table component - Equipment temperature display needs tighter spacing than shadcn Table
  - Custom timeline component - Incident log requires icon + timestamp + description layout
- **Customizations**:
  - Card left borders (4px solid color variants: blue, green, amber)
  - Badge variants (green "All Clear", amber "Managed", etc.)
  - Progress bar height (4px) and colors (green/blue fills)
  - Typography scale beyond shadcn defaults (48px bold for health score)
- **States**:
  - Status indicators: Green (operational/complete), Amber (attention needed), no red (store is healthy)
  - Hover state only on Copilot button: #005A9E darker blue
  - Resolved equipment row: Subtle green background tint (#F0FFF0)
- **Icon Selection**:
  - User icon (phosphor) - Staffing card
  - Thermometer icon (phosphor) - Equipment monitoring
  - Package icon (phosphor) - Inventory
  - ShieldCheck icon (phosphor) - Food safety
  - CheckSquare icon (phosphor) - Tasks
  - Bell icon (phosphor) - Incidents
  - All icons 20px size, matching text color
- **Spacing**:
  - Page padding: 16px horizontal, 12px vertical on header, 20px on main content
  - Card padding: 16px all sides
  - Gap between cards: 16px
  - Gap between KPI cards: 12px (tighter for visual grouping)
- **Mobile**: 
  - Optimized for tablet landscape (1024×768 typical)
  - Single column stack on mobile (<768px): KPI cards stack vertically, three-column layout becomes single column
  - Header wraps: Store name/info stacks above shift time/date on narrow screens
  - Font sizes reduce slightly on mobile (KPI values 28px instead of 32-48px)

