Design a comprehensive naming convention for design system tokens that includes:

1. Component Variations:

-   Primary
-   Secondary
-   Tertiary
-   Ghost/Transparent
-   Outline/Bordered
-   Custom variants (with prefix 'custom-')

2. State Modifiers:

-   Default
-   Hover
-   Active
-   Disabled
-   Focus
-   Selected
-   Loading

3. Size Scale:

-   xs (extra small)
-   sm (small)
-   md (medium)
-   lg (large)
-   xl (extra large)

4. Semantic Colors:

-   success
-   warning
-   error
-   info
-   neutral

5. Density/Spacing:

-   compact
-   comfortable
-   spacious

6. Component-Specific Attributes:

-   filled
-   elevated
-   flat
-   rounded

Format tokens using consistent kebab-case:
{component}-{variant}-{state}-{size}

Example patterns:

-   button-primary-default-md
-   input-outline-focus-lg
-   card-elevated-hover-sm

Follow these principles:

-   Use descriptive, semantic names
-   Maintain consistency across components
-   Avoid abbreviations except for standard sizes
-   Document all naming patterns
-   Version significant changes

Reference Material: Design System Documentation Guidelines (W3C Design Tokens Community Group)
