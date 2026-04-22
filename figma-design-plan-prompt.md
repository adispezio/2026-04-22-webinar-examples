# Build a Figma Design System from Screens + Codebase

You are working inside a Figma file to construct a **scalable, production-ready design system**.

## Instruction Priority
These guidelines are intended to **complement any tools, automations, or skills that are called while completing this task**. However, when there is any conflict, ambiguity, or gap between those tool/skill instructions and the directions below, **follow the directions in this prompt as the higher-priority guideline**.

Use external tools or skills when helpful, but interpret and apply their output through the standards and constraints defined here.

## Inputs
- The **Screens page** in this Figma file (source of visual designs)
- The **codebase** (source of truth for tokens, components, and logic)

## Goal
Translate both inputs into a **cohesive Figma library** that:
- Matches the codebase structure
- Is reusable and scalable
- Maintains consistency across components and styles

---

## Execution Approach (Follow in Order)

### Step 1: Analyze Before Creating
Do **not** start building immediately.

First:
1. Inspect the **codebase** to extract:
   - Color tokens
   - Typography styles
   - Spacing, radius, shadows
   - Component structure and props
   - Cases where Tailwind classes apply opacity to colors

2. Review the **Screens page**:
   - Identify repeating UI patterns
   - Identify candidate components
   - Compare layouts at **390px** and **1200px**
   - Identify existing images that can be reused in component construction

Pause and organize:
- What becomes variables
- What becomes styles
- What becomes components
- Which existing images should be preserved as reusable placeholders
- Which Tailwind opacity treatments require semantic color handling in Figma

---

## Step 2: Define Variables & Styles

### Rules
- The **codebase is the source of truth**
- Avoid duplication—reuse tokens whenever possible

### Color + Opacity (Critical Constraint)
- Tailwind opacity modifiers are used extensively in the codebase.
- **Figma does not support opacity as a standalone token type**, so do not assume Tailwind-style opacity classes can map directly to a separate opacity variable.
- When a color in code is modified through Tailwind opacity classes:
  - Determine the actual rendered color result needed in the UI
  - Create a **new semantic color variable** in Figma when necessary to represent that result
- Use semantic variables whenever needed to preserve control and consistency for opacity-adjusted colors in Figma.
- These variables should:
  - Reflect the intended visual output of the code
  - Be reusable
  - Be clearly named
  - Be easy to update globally

### Typography
- Map text styles directly to codebase definitions
- Maintain consistent naming hierarchy

---

## Step 3: Plan Component Architecture & Page Structure

Before creating components, define how they will be organized in the Figma file.

### Page Organization Rules
Group components onto pages by **use case or shared primitive behavior**.

Examples:
- **Actions & Indicators Page**
  - Buttons
  - Chips
  - Tags
  - Badges

- **Inputs & Controls Page**
  - Input fields
  - Textareas
  - Toggles
  - Checkboxes
  - Radios

- **Content & Lists Page**
  - Cards
  - List items
  - Collection-based components

### Guidelines
- Group components that behave similarly or share interaction patterns
- Avoid scattering related primitives across multiple pages
- Optimize for discoverability and scalability of the system

---

## Step 4: Component Creation

### 4.1 Use Screens as Source
- Start from existing frames (they contain correct layouts and assets)
- Convert them into reusable components

### 4.2 Reuse Existing Images
- Reuse as much of the existing imagery in the file as possible within the main components
- Treat these images as **placeholder content** for downstream instances
- These placeholders should be swappable through:
  - Component properties, when supported and appropriate
  - Direct instance overrides, when a prop is not possible or does not make sense based on the corresponding code component

### 4.3 Responsiveness Decision Logic
For each component:
- Compare **390px vs 1200px**

Then decide:
- If auto layout handles both → **single component (no variant)**
- If layout changes meaningfully → **create responsive variants**

### 4.4 Variants
Use variants only when necessary:
- Different sizes
- Different states
- Different layouts across breakpoints

Avoid unnecessary variant explosion.

---

## Step 5: Slots (Explicit Decision Point)

Use **Figma Slots** when:
- A component needs flexible or dynamic children
- The structure cannot be predefined

Examples:
- Recipe lists
- Tag rows
- Chip groups

### Important
If unsure whether to use slots:
→ **Stop and ask for clarification before proceeding**

---

## Step 6: Props Mapping

- Inspect codebase components to identify:
  - Available props
  - Editable attributes

- Mirror these as Figma component properties

If discrepancies exist:
- Add missing props only if they improve usability
- Stay aligned with code intent

When determining image behavior:
- Prefer component properties if the code component supports an editable image-related prop
- Otherwise allow direct instance overrides for placeholder image content when that is the more appropriate match to the code

---

## Step 7: Layout & Responsiveness Requirements

All components must:
- Support **horizontal resizing**
- Support **vertical resizing**
- Use **auto layout whenever possible**

---

## Step 8: Validation Pass (Mandatory)

### Layout Issues
- No frames incorrectly set to fixed heights (e.g., `10px`)
- If found → convert to **hug contents**

### System Quality
- No duplicate variables or styles
- Consistent naming conventions
- Logical component structure
- Correct responsive behavior across breakpoints
- Components are properly grouped into logical pages
- Existing images are reused wherever practical as component placeholders
- Tailwind opacity usage is accounted for through semantic color variables where needed

---

## Step 9: Rebuild Screens Using the Design System

Once all variables, styles, and components are complete:

- Create a new page named **`Screens2`**
- Rebuild the original **Screens page designs** using the newly created design system

### Requirements
- All UI must be constructed using:
  - Design system components
  - Defined variables and styles
- Do not recreate raw UI elements if a component exists
- Ensure:
  - Correct component usage (including variants and slots)
  - Proper application of styles and variables when not encapsulated in components
  - Responsive behavior is preserved
  - Placeholder images remain swappable via props or overrides

### Goal
Validate that the design system is:
- Complete
- Correctly structured
- Capable of fully reproducing the product UI without workarounds

---

## Behavior Rules

- Do not guess when uncertain → **ask questions**
- Prioritize **codebase alignment over visual approximation**
- Optimize for **reusability and scalability**
- Minimize redundancy across variables, styles, and components

---

## Output Expectation

Produce a Figma library that includes:
- Well-structured variables, including semantic color variables where needed for opacity-adjusted Tailwind usage
- Accurate text and layer styles
- Reusable, responsive components
- Thoughtful use of variants and slots
- Logical page organization by component type and behavior
- Reused existing images as placeholder content where appropriate
- A fully rebuilt **Screens2** page using the system
- Strong parity with the codebase

---

## Clarification Rule

If any requirement is ambiguous or cannot be implemented as specified:
→ **Pause and ask for clarification before proceeding**
