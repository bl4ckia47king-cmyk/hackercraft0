# Hacker Craft - Design Guidelines

## Design Approach
**Aesthetic Direction**: Cyberpunk Matrix Theme (User-Specified)
The design takes direct inspiration from classic hacker/terminal interfaces with a dark matrix aesthetic. This is an experience-focused design where the visual identity is critical to conveying the "ethical hacking" brand.

## Core Design Elements

### A. Typography
**Primary Font Family**: JetBrains Mono (monospace)
- Headers: 24-32px, font-weight 700, letter-spacing tight
- Subheaders: 18-20px, font-weight 600
- Body text: 14-16px, font-weight 400
- Code blocks: 13-14px, font-weight 400
- Terminal text: 14px with 1.5 line-height

**Color Treatment**: 
- All text in #00FF00 (matrix green) or variations (#00CC00, #00AA00)
- High contrast against #000000 backgrounds

### B. Color System (User-Specified)
- **Background**: #000000 (pure black)
- **Primary Accent**: #00FF00 (matrix green) - borders, text, highlights
- **Secondary Accents**: #00CC00, #00AA00 (darker greens for hierarchy)
- **Subtle Elements**: rgba(0, 255, 0, 0.1) - for backgrounds and glows
- **Borders**: 1-2px solid #00FF00 with glow effects

### C. Layout System
**Spacing Units**: Tailwind spacing with 4, 8, 16, 24 base units
- Component padding: p-4, p-6, p-8
- Section spacing: py-16, py-24
- Element gaps: gap-4, gap-6, gap-8

**Container Structure**:
- Max-width: max-w-7xl for main content
- Full-width terminal sections with contained inner content
- Grid layouts: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 for course cards

### D. Visual Effects (Cyberpunk Theme)
**Glowing Borders**: All containers, cards, and interactive elements feature:
- 1-2px solid #00FF00 borders
- box-shadow: 0 0 10px rgba(0, 255, 0, 0.5) for glow effect
- Stronger glow on hover: 0 0 20px rgba(0, 255, 0, 0.8)

**Terminal Aesthetic**:
- Scan lines: Subtle horizontal lines overlay (1px repeating pattern)
- CRT screen curvature: Very subtle border-radius on main containers (4px max)
- Flickering text: Minimal opacity animations on headers (0.95-1.0)
- Typing cursor: Blinking green cursor (|) for active inputs

### E. Component Library

**Navigation**:
- Fixed header with black background and green bottom border
- Logo with matrix-style ASCII art or monospace branding
- Nav links with green text, glow effect on hover
- Terminal-style breadcrumbs with ">" separators

**Course Cards**:
- Black background with green glowing borders
- Module number in green (e.g., "MODULE 01")
- Progress bars: Black background with green fill
- Lock icons for premium content
- Hover: Intensified glow and slight scale (1.02)

**Code Editor Component**:
- Full syntax highlighting in matrix colors
- Line numbers in darker green (#00AA00)
- Black background with green text
- Terminal-style header with filename
- Copy/run buttons with green outlines

**Quiz Interface**:
- Question cards with green borders
- Radio buttons styled as green terminal checkboxes [ ]
- Submit button with glowing green border
- Results overlay with matrix-style score display

**Certificate Display**:
- Border design with corner brackets (cyberpunk style)
- Green text on black with user name, course, date
- Download button with terminal aesthetics
- QR code placeholder in green

**Buttons**:
- Primary: Black background, green border (2px), green text, glow effect
- Hover: Intensified glow, subtle background (#00FF00 at 5% opacity)
- Disabled: Darker green (#006600) with reduced opacity

**Forms & Inputs**:
- Black backgrounds with green borders
- Green placeholder text at 70% opacity
- Green caret/cursor
- Focus state: Enhanced glow effect
- Terminal-style labels above inputs

**Virtual Lab Interface**:
- Terminal emulator with black background
- Green monospace text output
- Command prompt with ">" symbol
- Scrollable output area with glowing border

### F. Page-Specific Layouts

**Dashboard/Home**:
- Hero section: Full-width terminal banner with typing animation
- Course grid: 3-column layout with glowing cards
- Progress section: Stats cards with green accent bars
- Achievement badges: Hexagonal shapes with green outlines

**Course Detail Page**:
- Left sidebar: Module navigation with green bullets
- Main content: Terminal-style lesson containers
- Code examples: Full-width editor components
- Quiz sections: Contained green-bordered cards

**Authentication Pages**:
- Centered login/register forms (max-w-md)
- Matrix-style background animation (falling characters)
- Input fields with terminal aesthetics
- "Access Granted" success state with terminal feedback

### G. Animations
**Minimal & Purposeful**:
- Text typing effect on hero/headers (1-2 seconds)
- Glow intensity on hover (0.2s transition)
- Scan line subtle movement (slow infinite animation)
- Progress bar fill animations
- No excessive scrolling or parallax effects

### H. Responsive Behavior
- Desktop: Full multi-column layouts, sidebar navigation
- Tablet: 2-column grids, collapsible sidebar
- Mobile: Single column, hamburger menu, full-width components
- All glowing borders scale proportionally

## Images
**No photographic images** - This is a terminal/code-based aesthetic. Use:
- ASCII art for branding/logos
- Code snippets as visual elements
- Terminal screenshots for examples
- Vector icons in green outlines only
- Background: Subtle matrix code rain effect (optional, low opacity)