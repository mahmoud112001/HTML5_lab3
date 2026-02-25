# HTML5 Lab 3 - Interactive Components

A collection of HTML5 demonstrations showcasing various web technologies including Canvas API, CSS animations, and HTML5 form validation.

## Files Overview

### 1. **btn.html** + **btn.css**
Custom-styled interactive buttons with advanced hover effects and animations.
- 16 different button styles with unique hover interactions
- Features gradient backgrounds, color transitions, and geometric animations
- Demonstrates CSS animations and pseudo-elements (`:before`, `:after`)
- Includes keyframe animations and transform effects

### 2. **card.html**
Playing card design using HTML and CSS.
- Creates a styled Ace of Spades card
- Features:
  - Rounded corners with border styling
  - Centered suit symbol with rank labels
  - Box shadow for depth
  - Rotated rank display at bottom corner
  - Uses flexbox for centering

### 3. **filprect.html**
Animated rotating rectangle using Canvas API.
- Rectangle rotates continuously with pivot point at center
- Features:
  - Smooth rotation animation (22.5° increments)
  - Reverses direction at 360° and 0°
  - Canvas 2D context transformations (translate, rotate)
  - Updates every 150ms

### 4. **Form.html**
HTML5 form with real-time validation and visual feedback.
- Fields: First Name, Last Name, Phone, Email, Age
- Validation rules:
  - Names: Letters only, minimum 3 characters
  - Phone: Exactly 11 digits
  - Email: Valid email format
  - Age: Between 18 and 60
- Visual feedback:
  - Red border and background for invalid inputs
  - Green border and background for valid inputs
  - Hover effects on buttons

### 5. **halfcircle.html**
Canvas animation with alternating colored semicircles.
- Creates a coin-flip effect between two halves
- Features:
  - Conical gradients for each semicircle
  - Bottom half: Yellow-Red gradient
  - Top half: Green-Blue gradient
  - Flips 10 times, then displays both halves
  - Animation completes after 250ms intervals

### 6. **hoverimage.html**
Image display with fade-out hover effect.
- External image from URL (Fresh Strawberry)
- Features:
  - Responsive width (100% container width)
  - Smooth opacity transition on hover (0.5s)
  - Image fades to transparent when hoveled
  - Cursor changes to pointer

### 7. **iamge.html**
Canvas-based image display with text overlay.
- Loads an external image onto canvas
- Features:
  - Image scaling to fill canvas (600x400)
  - Text overlay: "Made by Mahmoud Awad"
  - White text with black shadow effect
  - Bottom-left text positioning

### 8. **packman.html**
Animated Pacman character using CSS.
- Simple but effective animation
- Features:
  - Two mouth sections (top and bottom)
  - Clip-path creates Pacman shape
  - Continuous eating animation (0.4s)
  - Rotation transforms simulate mouth opening/closing
  - Dark magenta color

## Technologies Used

- **HTML5**: Semantic markup, Canvas API, Form validation
- **CSS3**: Flexbox, Gradients, Animations, Transforms, Clip-path, Box shadows
- **JavaScript**: Canvas drawing, Image handling, Animation loops, Form validation

## Browser Compatibility

All files are compatible with modern browsers (Chrome, Firefox, Edge, Safari) that support:
- HTML5 Canvas
- CSS3 Animations and Transforms
- HTML5 Form Validation

## How to Use

1. Open any `.html` file in a web browser
2. Most files demonstrate animations or interactive effects
3. The form file includes validation - try entering invalid data to see validation feedback

---

**Lab 3 Collection** - Interactive Web Demonstrations
