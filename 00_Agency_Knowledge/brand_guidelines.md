Levelworks Brand Guidelines
Status: Draft – authorised for workflow testing only after design team review
Owner: Levelworks Design Team (proposed)
Version: 0.2
Reference: https://www.levelworks.co/
Source reviewed: 14 December 2026 – Levelworks Webflow colour and font variables, selected global typography and button styles, and public website content.
1. Scope
Use these guidelines for Levelworks internal designs and designated Claude-to-Figma workflow tests. Do not apply Levelworks branding to client projects unless explicitly requested.

The website values below are source-derived unless marked as proposed. The user-directed test overrides are to use Orange (#F58635) as the primary colour and exclude the former Dark Tone (#1F271B), including its opacity variants. The Material Design 3 (M3) mappings and Figma implementation rules are proposed test conventions, not an approved production brand system.
2. Brand colour foundations
Brand token	Value	UI usage	Source
Orange	#F58635	Primary actions, selected controls and brand emphasis	Webflow; primary role user-directed
Light Tone	#F8F6F2	Default page background	Webflow
Mid Tone	#EAE3D7	Supporting surfaces and containers	Webflow
White	#FFFFFF	Cards, elevated surfaces, text on black	Webflow
Black	#000000	Primary text, icons and neutral contrast	Webflow; role proposed
Border - Neutral	#000000 at 20% opacity	Decorative dividers and borders on light surfaces	Proposed replacement
Border - White	#FFFFFF at 20% opacity	Decorative dividers and borders on dark surfaces	Webflow
Light Tone - Text	#F8F6F2 at 85% opacity	Supporting text on black	Webflow
Light Tone - Faded	#F8F6F2 at 15% opacity	Subtle overlays on black	Webflow
White - Faded	#FFFFFF at 60% opacity	Muted elements on black; check contrast	Webflow
Black - Faded	#000000 at 60% opacity	Secondary text on light surfaces where contrast permits	Proposed replacement
White - Extra Faded	#FFFFFF at 10% opacity	Decorative overlays on black	Webflow


Proposed Material Design 3 light theme mapping
Semantic role	Test value
primary	#F58635
on-primary	#000000
primary-container	#EAE3D7 (neutral test container)
on-primary-container	#000000
secondary	#EAE3D7
on-secondary	#000000
secondary-container	#F8F6F2
on-secondary-container	#000000
tertiary / on-tertiary	Not specified; use appropriate accessible system tokens only when required
background / surface	#F8F6F2
on-surface / on-background	#000000
surface-container-lowest	#FFFFFF
surface-container	#EAE3D7
on-surface-variant	#000000 at 60% opacity where contrast passes; otherwise #000000
outline-variant	#000000 at 20% opacity (decorative only)
outline	#000000 at 60% opacity where contrast passes; otherwise #000000


These are intentionally limited test mappings, not a complete generated M3 tonal scheme. For undefined semantic roles (including error, success, warning, inverse and remaining surface levels), reuse the selected design system's appropriate accessible tokens, document them as system defaults and do not invent brand values. Do not introduce an unrelated default purple brand accent or use the excluded Dark Tone through a fallback.
Colour usage rules
- Use Orange (#F58635) for primary filled buttons, selected controls and key brand emphasis. Use Black (#000000) for text and icons on Orange. White text on Orange does not meet normal-text contrast requirements.
- Do not use the excluded Dark Tone or its derived opacity variants in any new design, variable, text style, fill, stroke or icon. Leave unrelated existing content unchanged.
- Use Orange deliberately; it does not need to dominate all surfaces. Do not use Orange for ordinary text or as the sole focus or selection indicator on light backgrounds; use a contrasting border, icon or other indicator where needed.
- Use Light Tone as the default canvas, White for cards, and Mid Tone for supporting containers.
- Preserve alpha values for decorative tokens. Do not use low-opacity borders as the only visual indication of interactive controls when contrast is insufficient.
- Check contrast on the actual composited background: 4.5:1 for normal text, 3:1 for large text and relevant non-text UI boundaries and states, subject to WCAG exceptions. Orange has insufficient contrast against the light background for some non-text controls; provide a contrasting boundary or other appropriate treatment.
- Use semantic Figma colour variables and keep primitives separate from semantic roles.
- Light mode is the default for testing. Do not infer a full dark mode palette from this document.
3. Typography
Source-derived typefaces
Role	Family	Evidence
Main font	BDO Grotesk	Webflow Main Font variable and body style
Serif font	Hedvig Letters Serif	Webflow Serif Font variable and Heading Four / Serif combo class


Website reference typography (desktop classes)
Style	Size	Line height	Weight	Letter spacing
Display Heading	102px	105%	CSS 400; variable wght 375	-2%
Heading One	64px	115%	400	-2%
Heading Two	51px	120%	400	-2%
Heading Three	40px	120%	400	-2%
Heading Four	25px	140%	400	Not specified in class
Body	16px	150% (24px)	400	Not specified in body style
Button	Not specified in class	Not specified in class	500	Not specified in class


These are observed Webflow class declarations, not a claim that every live page uses these styles or that they constitute a full responsive type scale.
Product UI typography rules (proposed for testing)
- Use BDO Grotesk for all standard M3 UI typography: display, headline, title, body and label roles.
- Retain M3 type sizes, line heights and hierarchy for application design unless the task explicitly requires Levelworks website-style typography.
- Default to regular (400) for body and headings; use medium (500) for buttons and emphasis where supported. Use additional weights only when necessary and available in the actual font.
- Reserve Hedvig Letters Serif for editorial headings, quotations and selected expressive statements. Do not use it for buttons, form fields, navigation or dense data tables.
- Verify both font families and required weights are available in the target Figma environment. Never silently substitute Roboto, Inter or a generic serif. Report missing fonts and request approval for any substitution.
- Apply reusable Figma text styles. Do not flatten text into images or vectors.
4. Visual direction
The following design direction is proposed for internal tests, informed by Levelworks' human-centred, outcome-focused website messaging and visual foundations:
- Aim for a calm, professional, approachable and restrained appearance.
- Establish hierarchy through typography, whitespace and contrast, rather than excessive decoration.
- Use meaningful headings, concise labels and clear action-oriented language.
- Use existing brand assets when available; do not reconstruct or recolour the logo without approval.
- Keep component geometry, iconography, layout, spacing and interaction patterns governed by the selected M3 library unless another approved document specifies an override.
- Do not transfer the website's marketing-specific display sizes, button radius or decorative styles into every application component.
5. Figma implementation
- Read this file and 01_Design_Systems/system_overview.md before designing.
- Inspect the target Figma file for existing brand variables, text styles and M3 library instances. Reuse compatible resources.
- If none exist, create a local collection named Levelworks / Brand containing primitive colours and a semantic collection or mode for M3 mappings. Reuse it on subsequent tasks rather than duplicating tokens.
- Use names such as color/brand/black, color/brand/light-tone, color/brand/mid-tone, color/brand/orange, color/semantic/primary, color/semantic/on-primary, color/semantic/surface and color/semantic/on-surface.
- Bind component fills, strokes and text colours to semantic variables. Apply local brand text styles while preserving native component instances wherever possible.
- Do not change published library master components, shared tokens or unrelated frames. If the library cannot be themed locally, report the limitation before detaching or recreating components.
- Do not add a new font or brand colour merely to fill a missing specification.
6. Validation and completion report
Before completing a test design, report Passed, Failed, Not Applicable or Unable to Verify for each:
- [ ] Orange (#F58635) is the primary colour; Black is used for its foreground.
- [ ] No excluded Dark Tone or its opacity variants are used in new or edited design content.
- [ ] Correct brand colours and semantic role mappings.
- [ ] BDO Grotesk applied to standard interface text.
- [ ] Hedvig Letters Serif used only for appropriate editorial content, if any.
- [ ] Existing M3 component anatomy, states and functionality preserved.
- [ ] Actual Figma variable bindings and text styles verified.
- [ ] Text and interactive element contrast verified.
- [ ] No unrelated brand colours or silent font substitutions.
- [ ] No unintended modifications to existing components or frames.
Report repository path and revision accessed, font availability, custom tokens or components created, any system fallback values, and deviations. If a check cannot be performed with the available Figma tools, mark it Unable to Verify rather than Passed.
7. References and limitations
- Website: https://www.levelworks.co/
- Accessibility statement: https://www.levelworks.co/web-accessibility
- Material Design 3: https://m3.material.io/
- Internal system selection: 01_Design_Systems/system_overview.md
Source-derived values are from the connected Webflow project, which may include unpublished or legacy styles. A full brand manual, actual Figma font availability, live computed styles at every breakpoint and a complete dark theme have not been verified. The user-directed primary colour and exclusion take precedence over website defaults for this test. Proposed neutral replacement tokens, semantic mappings and implementation conventions require design team approval before production use.
