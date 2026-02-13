# Project Proposal: CSS Variables

This is a project proposal drafted by Casey Watts (Maryland Department of Labor) and Matt Henry (Maryland Department of Labor) in February 2026. If this project proposal gets enough traction, we'll likely work on this in [the ogds-tokens repository](https://github.com/open-government-design-system/ogds-tokens).

## Summary

Goal: Making the [USWDS design tokens](https://designsystem.digital.gov/design-tokens/) available as [CSS variables (i.e. custom properties)](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/--*). This would allow us to drop SASS as a dependency, making it easier for folks to use these design tokens. This would also make it much easier for us to work with custom elements (web components), work with local overrides to components, set up flexible theming, and even dark mode support.

To implement this, we would probably create the USWDS design tokens in the standard [Design Tokens Community Group](https://styledictionary.com/info/dtcg/) (DTCG) format, and use a tool like [styledictionary](https://styledictionary.com/info/dtcg/) to export them as CSS Variables. The DTCG format will enable us to export these tokens into many different formats, not just CSS variables (including: legacy sass, Figma variables, iOS, Android, etc).

## Benefits

* Many organizations could benefit from the structure of these variables, even if they don’t plan to use the USWDS base styles or USWDS components (such as Massachusetts)
* Abstracting design primitives to implementation-independent tokens allows them to be re-used and shared across technologies (CSS, Sass, Figma, native mobile, etc.)
* Modularizing the token system makes it easier to only use the styles your components actually use
* Implementations based on design tokens are easier to theme or customize (customizing via SASS has always been rough in USWDS)

## Why this? Why now?

Why this project?

* This is a relatively straightforward and non-controversial project that we could work on together, to get practice collaborating. This is a net-new thing that groups could opt in to use, where appropriate.

Is this worth doing / will our work last?

* This work was already highly prioritized by the previous USWDS team, before staffing got dramatically reduced. If a centralized USWDS team happens to be revitalized eventually, our work on this would likely be very welcome by that new USWDS team.

## Who is interested?

Below are some people who have indicated their interest in helping make this happen.

* Maryland Family and Medical Leave Insurance (FAMLI)
   * Casey Watts
   * Matt Henry
   * Fiona Tang
* Maryland Department of IT (DoIT)
   * Lauren George
   * Jen Strickland
* Massachusetts Digital Service
   * Ange Romanska
   * Sarah Kimball (Skim)
* Nava
   * JB Hutch
* Code for America
   * Christina Franey
* USWDS
   * Anne Petersen
* Aether Creative Studio
   * John Hansen