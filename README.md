# TechEmpower: Rural Girls Tech Initiative 💻

TechEmpower is a modern, fully responsive landing page built to promote free computer coaching for girls in rural villages and to advertise an upcoming Women's Day Tech Event. 

This project was built from scratch without any heavy frameworks (like React or Tailwind) to demonstrate a deep understanding of core web technologies, accessibility, and modern UI/UX principles.

## 🌟 Key Features

*   **Bilingual Accessibility (English & Hindi)**: Designed with the target audience in mind, critical sections (like the registration form, testimonials, and benefits) feature dual-language text to ensure inclusivity for non-native English speakers.
*   **Custom Interactive Slider**: A fully custom-built JavaScript testimonial carousel that automatically calculates track widths mathematically, ensuring perfectly scalable and smooth transitions without relying on external plugins.
*   **Glassmorphism Aesthetic**: Strategic use of CSS `backdrop-filter`, semi-transparent backgrounds, and soft drop-shadows to create a premium, layered "glass" effect that bridges the gap between modern tech and the earthy village aesthetic.
*   **"Floating" Form Labels**: Advanced CSS form styling using `:placeholder-shown` and sibling combinators to smoothly animate input labels out of the way when a user types, creating a dynamic user experience without needing JavaScript.
*   **Custom Themed Cursor**: A custom SVG cursor that expands on hover. Carefully engineered with `@media (hover: none)` queries to gracefully disable itself on touch devices (mobile/tablets) to prevent lag.

## 🛠️ Tech Stack

*   **HTML5**: Semantic tags for structure and screen-reader accessibility.
*   **CSS3**: Custom variables (`:root`) for color theming, Flexbox/Grid for complex responsive layouts, and advanced pseudo-classes for micro-interactions.
*   **Vanilla JavaScript (ES6+)**: Custom DOM manipulation for the navigation menu, slider logic, and custom cursor tracking.
*   **AOS Library**: Lightweight external library used purely for elegant "Animate On Scroll" entrance effects.

## 🚀 How to Run Locally

Since this is a static website, no complex build tools or servers are required!

1. Clone the repository to your local machine:
   ```bash
   git clone https://github.com/areen1608/Women-s-Day-Project.git
   ```
2. Navigate into the folder:
   ```bash
   cd Women-s-Day-Project
   ```
3. Simply open the `index.html` file in any modern web browser to view the site.

## 🎨 Design Philosophy

The visual theme was specifically crafted to represent a "Village Girl Experience." Traditional "cyberpunk" tech aesthetics were replaced with warm earth tones (sun yellows, terracotta oranges, deep browns) to make the concept of technology feel organic, welcoming, and approachable to rural communities.
