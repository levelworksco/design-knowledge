# System Overview

**Status:** Draft – Workflow Testing  
**Owner:** Levelworks Design Team  
**Version:** 0.1

## 1. Scope

This document defines the design systems supported by Levelworks, their selection criteria, reference sources and usage guidelines for designers and AI design agents.

All UI/UX design tasks must follow the applicable design system unless an exception is explicitly approved.

## 2. Supported Design Systems

| Design system | Status | Application |
|---|---|---|
| Material Design 3 by Google | Default for testing | Web and mobile applications |
| Client-specific design system | Project dependent | Products with an established design system |
| Other design systems | Requires approval | Based on project requirements |

## 3. Design System Selection

- Use Material Design 3 as the default design system for new application design tasks during the testing phase.
- If the client has an existing design system, follow that system.
- If a design system is explicitly specified in the task, use that system.
- Do not combine components, styles or tokens from multiple design systems without approval.
- Identify and communicate the selected design system before starting the design.

## 4. Reference Sources

### Material Design 3

- Official documentation: https://m3.material.io/
- Official Figma library: https://www.figma.com/community/file/1035203688168086460/material-3-design-kit
- Internal design knowledge: `01_Design_Systems/material_design_3/`

Use the project-approved Figma library and its version. Do not automatically migrate to a newer version of the design system.

If internal documentation is incomplete, refer to official design system documentation and report the missing internal guidance.

## 5. Design System Usage Rules

- Reuse existing design system components before creating custom components.
- Use established component variants and properties.
- Use semantic colour variables instead of hardcoded colour values wherever available.
- Follow the defined typography styles and hierarchy.
- Follow the selected design system's guidance for spacing, elevation, shape and iconography.
- Maintain consistency across screens and interaction states.
- Do not modify master components or existing design tokens without approval.
- Do not detach component instances unless necessary and explicitly documented.
- Consider responsive behaviour and accessibility while designing.

## 6. Custom Components

When a required component is unavailable:

1. Check the existing Figma library.
2. Check the official design system documentation.
3. Explore whether existing components can be combined to meet the requirement.
4. If no suitable solution exists, create a local, reusable custom component consistent with the selected design system.
5. Document why the custom component was required.

Do not represent custom components as official design system components.

## 7. Handling Conflicts and Missing Information

Follow the applicable guidance in this order:

1. Agency-wide mandatory design standards.
2. Approved client-specific requirements.
3. Internal guidelines for the selected design system.
4. Official design system documentation.
5. General UX best practices.

If instructions conflict or required information is unavailable, identify the issue and document any assumptions before proceeding.

Draft instructions must not be represented as approved standards.

## 8. Design Validation

Before completing a design task, verify:

- Correct design system usage.
- Reuse of available components.
- Consistent use of design tokens.
- Appropriate component variants and states.
- Responsive layout behaviour.
- Accessibility requirements.
- Any deviations from the defined design system.

Report each validation item as Passed, Failed, Not Applicable or Unable to Verify.

## 9. Completion Report

After completing the design, provide a summary containing:

- Design system and version used.
- Knowledge repository files accessed.
- Figma libraries used.
- Existing components reused.
- Custom components created.
- Deviations from design guidelines.
- Assumptions and unresolved issues.
- Validation results.
