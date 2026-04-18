---
name: 10-ui-design
description: Comprehensive guide for UI/UX design and implementation across Desktop, Web, and API platforms
---
# UI DESIGN GUIDE

## Prompt Purpose
This document enables design of complete, intuitive, scientific, reasonable, and beautiful interfaces for applications. The design process encompasses interface design suitable for functional requirements, ensuring completeness and ease of use, scientific and reasonable component arrangement, mockup and wireframe creation with detailed descriptions, standard UI code implementation for PyQt5, Gradio, Streamlit, and web platforms, responsiveness and accessibility assurance, and creation of professional aesthetic interfaces.

## UI/UX Design Principles

### Core Principles
Design interfaces based on five fundamental principles ensuring quality and usability.

Clarity principle requires clear purpose where users immediately understand what the UI does, clear hierarchy with reasonable information organization, clear feedback confirming user actions have been executed, and clear error messages helping users understand problems and solutions.

Simplicity principle demands minimal design displaying only necessary elements, progressive disclosure hiding advanced features until needed, consistent patterns using familiar interaction models, and absence of clutter avoiding overcrowding with excessive elements.

Efficiency principle ensures fast access with important features easily reachable within one to two clicks, keyboard shortcuts supporting power users, smart defaults providing reasonable initial values, and batch operations allowing efficient bulk processing when appropriate.

Consistency principle maintains visual consistency with uniform colors, fonts, and spacing, behavioral consistency with predictable interactions, terminology consistency using uniform language, and layout consistency with similar structure across screens.

Aesthetics principle creates beautiful design pleasing to the eye, professional appearance building trust and credibility, attention to detail through polish and refinement, and modern styling following contemporary design trends.

### Layout Structure
Select appropriate layout patterns based on application requirements and organize content effectively.

Dashboard layout suits applications with many features or modules, admin panels, and data analytics dashboards. Structure includes header with logo, title, and user menu, side navigation for feature access, main content area for primary information, and footer with status, information, and links.

Wizard or step layout suits multi-step processes, onboarding flows, and configuration wizards. Structure includes header, step progress indicator showing current position, current step content area, and navigation buttons for moving between steps.

Master-detail layout suits email clients, file browsers, and content management systems. Structure includes header, master list showing items, detail view displaying selected item information, action buttons for operations, and footer.

Single page layout suits simple tools, single-purpose applications, and forms or data entry. Structure includes header, main content or form area occupying majority of space, and action buttons at bottom.

Bento Grid layout suits dashboard showcases, portolios, and landing pages. Structure uses cards of varying sizes (grid-spans) to create a visual hierarchy and rhythmic pattern, ideal for displaying multiple data points or features in a dense but organized manner.

Apply responsive grid system adapting to different screen sizes. Desktop at 1920x1080 and above uses twelve-column grid with maximum content width of 1440 pixels, sidebar of 240 to 280 pixels, and remaining width for main content. Tablet at 768 to 1024 pixels uses eight-column grid with collapsible sidebar and full-width content. Mobile at 320 to 767 pixels uses four-column grid with hamburger menu and stack layout.

### Color Scheme
Apply color psychology and systematic palette for effective visual communication.

Understand color meanings and applications. Blue conveys trust, professionalism, and calm, suitable for primary color, headers, and links. Green indicates success, safety, and go, suitable for success messages and confirm buttons. Red signals error, danger, and stop, suitable for error messages and delete buttons. Yellow represents warning and attention, suitable for warning messages and alerts. Gray provides neutrality, suitable for text, borders, and backgrounds. Purple suggests creativity and premium quality, suitable for premium features and special items.

Define comprehensive color palette with primary colors including main brand color, lighter and darker variants, and contrasting text color. Include secondary colors for secondary actions with similar variants. Define semantic colors for success, error, warning, and info states each with main, light, and dark variants. Establish neutral color scale from lightest to darkest with at least nine shades for backgrounds, text, and borders. Specify text colors for primary, secondary, disabled, and inverse contexts.

For dark mode, invert neutral scale using dark values for backgrounds and light values for text while maintaining primary, secondary, and semantic colors with adjusted opacity for dark backgrounds.

Enhance aesthetics with modern trends. Apply Glassmorphism using frosted glass effects with background blur and subtle borders for cards and overlays. Use Soft Shadows with multi-layered box shadows (instead of single dark lines) to create natural depth. Implement Gradient Mesh or subtle gradients for backgrounds to create a premium, vibrant feel (avoid plain flat colors). Use Vibrant Accents for primary actions to make them pop against neutral backgrounds.

### Typography
Select appropriate fonts and establish clear typographic hierarchy.

Choose primary sans-serif font from options like Inter, Roboto, Open Sans, or System UI for headings, body text, and UI elements. Select monospace font like Fira Code, JetBrains Mono, or Consolas for code, technical data, and logs.

Define font scale with sizes, weights, and line heights. Establish hierarchy from h1 at largest size with bold weight through h5, body text at standard reading size, small text for secondary information, and caption text for minimal labels. Specify appropriate line heights ensuring readability, generally 1.2 for headings, 1.5 to 1.6 for body text.

### Spacing System
Implement consistent spacing using systematic scale for harmony and rhythm.

Base spacing unit typically 4 or 8 pixels serves as foundation. Define scale multiples creating consistent rhythm throughout interface: extra small spacing for tight elements, small for compact groupings, medium as default spacing, large for clear separation, extra large for major divisions, and 2x extra large for maximum separation between major sections.

Apply spacing consistently to component padding for internal space, margins for external space, gaps between elements, and section divisions.

### Component Design
Design reusable components with consistent styling and behavior across interface.

Button components require variants for different contexts including primary for main actions, secondary for alternative actions, tertiary or ghost for low emphasis actions, danger for destructive actions, and disabled state. Define states for hover, active, focus, and disabled with appropriate visual feedback. Specify sizes from small to large with consistent padding ratios.

Input field components require clear labeling, placeholder text, validation states showing valid, invalid, and neutral, help text for additional context, and error messages for validation failures. Support various types including text, number, email, password, and search with appropriate input methods.

Card components provide container for related content with consistent background, border, border radius, padding, and optional header, body, and footer sections.

Modal components for overlay dialogs require backdrop overlay, modal container with appropriate sizing, header with title and close button, body content area, and footer with action buttons. Implement proper focus trapping and escape key dismissal.

Table components for data display require header row with sortable columns, body rows with proper alignment, pagination controls, row selection capability, and responsive behavior collapsing to cards on small screens.

Implement Empty State components for screens with no data, using friendly illustrations, encouraging micro-copy, and clear call-to-action buttons to guide the user.

Use Skeleton Loaders instead of simple spinners for data fetching, mimicking the actual layout structure of the content to reduce perceived waiting time.

### Interactions and Animations
Design smooth interactions enhancing user experience without hindering performance.

Hover effects provide immediate feedback with subtle color changes, gentle elevation or shadows, and transition duration of 150 to 200 milliseconds. Apply to buttons, links, cards, and interactive elements.

Button interactions include hover state with color change, active state with slight scale down, disabled state with reduced opacity and no interaction, and loading state showing spinner or progress indicator.

Dropdown and select interactions require smooth expansion with animation duration around 200 milliseconds, highlight on hover for options, clear selection indication, and keyboard navigation support with arrow keys and enter to select.

Modal animations include opening with overlay fade in and modal scale and fade in over 200 to 300 milliseconds with ease-out timing, closing with reverse animation, and dismissal on outside click or escape key.

Loading states show progress with centered spinner rotating continuously, linear progress bar with indeterminate slide animation, or skeleton loaders matching layout of actual content with shimmer effect.

### Responsive Behaviors
Adapt interface layout and interactions for different screen sizes and input methods.

Desktop at 1920x1080 displays three-column grid for feature cards, side-by-side layout for input and output, and hover effects enabled for mouse interactions.

Tablet at 768 to 1024 pixels displays two-column grid for feature cards, vertically stacked input and output sections, and touch-friendly hit areas with minimum 44 by 44 pixel touch targets.

Mobile at 320 to 767 pixels displays single-column layout, collapsible sections conserving space, bottom navigation for main features, full-screen modals, and swipe gestures for navigation.

### Emotional Design
Humanize the interface to build trust and connection. Use Friendly Micro-copy that is conversational, helpful, and clear (avoid robotic or overly technical jargon). Incorporate custom Illustrations and icons (using AI tools or modern libraries like Lucide) to explain complex concepts or add personality. Use intelligent Border Radius (e.g., 8-16px) to create a soft, inviting feel instead of sharp corners.

### Accessibility
Ensure interface usable by all users including those with disabilities following WCAG guidelines.

Keyboard navigation requires tab order following visual hierarchy, clearly visible focus indicators, skip links to main content, and documented keyboard shortcuts.

Screen reader support requires all images with alt text, form labels properly associated with inputs, ARIA labels for complex widgets, and status messages announced for dynamic changes.

Color contrast requires minimum 4.5 to 1 ratio for normal text, minimum 3 to 1 for large text, and non-color indicators for states ensuring information not conveyed by color alone.

Touch targets require minimum 44 by 44 pixel size for touch interactions and adequate spacing between clickable elements preventing accidental activation.

## UI Design Process
Follow systematic six-step process from requirements to component library.

Step one analyzes requirements identifying functional requirements listing all features, non-functional requirements specifying performance and constraints, user personas describing target users, and use cases documenting user workflows and scenarios.

Step two defines information architecture creating site map or screen flow showing all screens and navigation, listing all required screens with purposes, and establishing clear navigation structure.

Step three selects appropriate layout pattern based on application type and creates responsive grid system adapting to different devices.

Step four defines visual design establishing color palette with primary, secondary, semantic, and neutral colors, defining typography scale with font families and hierarchical sizes, setting up spacing system with consistent units, and designing iconography with consistent style and sizing.

Step five designs interactions specifying user flows from start to completion, defining micro-interactions for buttons, inputs, and feedback, establishing loading states with spinners, progress bars, or skeleton loaders, defining error states with clear messages and recovery paths, and planning animations with appropriate timing and easing.

Step six creates component library documenting reusable components with specifications including variants, states, sizing, spacing, colors, typography, and usage examples ensuring consistency across interface.

## Implementation Guidelines
Implement designs using appropriate framework or technology maintaining design fidelity and code quality.

For PyQt5 desktop applications, create custom styled widgets extending base Qt classes, apply stylesheets using Qt Style Sheets syntax with proper selectors for states, organize code with separate files for each major component, and implement proper signal-slot connections for interactions.

For Gradio web applications, leverage built-in components with custom CSS for styling, organize interface using blocks, rows, and columns for layout, implement event handlers for button clicks and input changes, and ensure responsive design through proper container sizing.

For Streamlit applications, utilize native components with custom CSS through markdown or HTML, structure interface using columns and containers, implement callbacks for interactivity, and cache expensive computations for performance.

For React web applications, create functional components with hooks, apply CSS modules or styled-components for styling, implement proper state management for complex interfaces, ensure accessibility with semantic HTML and ARIA attributes, and optimize performance with code splitting and lazy loading.

Regardless of framework, follow best practices including component reusability avoiding duplication, consistent naming conventions for clarity, comprehensive comments documenting purpose and usage, proper error handling for robustness, and responsive design ensuring usability across devices.

### AI Asset Management
Leverage AI capabilities for rapid design iteration. Use `generate_image` tool to create unique, high-quality illustrations, backgrounds, or mockups that match the specific color palette and theme of the project. Refine prompts to specify "modern", "premium", "glassmorphism", or "vibrant" styles to maintain consistency with the overall design guide.

## UI Design Checklist
Ensure completeness and quality across all design phases.

For requirements phase, verify full analysis of requirements, identification of user personas, definition of use cases, and listing of constraints.

For information architecture phase, confirm creation of site map or screen flow, inventory of all screens, and definition of navigation structure.

For design phase, verify selection of appropriate layout pattern, definition of color palette, definition of typography scale, definition of spacing system, and design of all component variants.

For mockups phase, confirm creation of low-fidelity wireframes, creation of high-fidelity mockups, annotation with specifications, and responsive design for desktop, tablet, and mobile.

For interactions phase, verify definition of user flows, specification of micro-interactions, definition of loading states, definition of error states, and planning of animations and transitions.

For accessibility phase, confirm color contrast meets WCAG standards, complete keyboard navigation, screen reader compatibility, and adequate touch target sizes of minimum 44 by 44 pixels.

For implementation phase, verify creation of reusable components, implementation of responsive design, testing on multiple browsers and devices, and performance optimization.

## Resources
Leverage design tools, inspiration sources, and component libraries for efficient workflow.

Design tools include Figma for professional collaborative design, Adobe XD for UI/UX design, Sketch as Mac-only design tool, and Draw.io for wireframing.

Inspiration sources include Dribbble for design inspiration, Behance for creative portfolios, Awwwards showcasing best web designs, Material Design as Google's comprehensive design system, and Apple Human Interface Guidelines for iOS design standards.

Component libraries include Material-UI providing React components, Ant Design for enterprise UI, Chakra UI for modern React components, and PyQt5 for Python desktop applications with extensive widget library.
