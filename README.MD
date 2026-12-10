# Foodie – Responsive Food Delivery Web Interface

**Course:** Web Dev I Lab Assignment 5 (Capstone – Responsive Website Project)  
**Theme:** Food Delivery App  

---

## Project Overview
**Foodie** is a fully responsive, static web interface for a modern food delivery service built using pure **HTML5** and **CSS3**. It demonstrates semantic page structure, mobile-first responsiveness, custom CSS variables, and interactive UI hover states without relying on external frameworks or JavaScript.

---

## Sections Implemented
1. **Header & Navigation:** Sticky top bar featuring the brand logo, internal navigation links, Login/Sign Up buttons, and an accessible "Skip to main content" link.
2. **Hero Banner & Search Bar:** Introductory banner with a call-to-action button, featured food imagery, keyframe entrance animation, and a location/category search form.
3. **Browse by Category:** Six-column responsive grid showcasing popular food categories (Pizza, Burgers, Sushi, Indian, Chinese, and Desserts).
4. **Featured Restaurants:** Card grid displaying restaurant photos, cuisine tags, star ratings, and estimated delivery times.
5. **Promo Offers:** Highlight cards featuring current discounts and delivery deals.
6. **Customer Testimonials:** User review cards with customer portraits, 5-star ratings, and blockquotes.
7. **Contact & Partnership Form:** Accessible inquiry form with associated `<label>` elements, placeholders, dropdown selection, and required validation.
8. **Footer:** Brand summary, quick navigation links, inline SVG social media icons, and copyright details.

---

## Layout Techniques & Breakpoints
* **CSS Architecture:** Uses `:root` custom properties for consistent color palettes, typography (`Poppins`), spacing, border radii, and box shadows, paired with relative `rem` units.
* **Flexbox & CSS Grid:** Flexbox handles alignment in the header, hero banner, search bar, contact section, and footer; CSS Grid powers the category, restaurant, offer, and testimonial card layouts.
* **Responsive Breakpoints:**
  * **Desktop (`> 1024px`):** Multi-column grids (6-column categories, 4-column restaurants, 3-column offers/testimonials) and side-by-side hero layout.
  * **Tablet (`≤ 1024px`):** Adjusts categories to 3 columns and featured restaurants to 2 columns.
  * **Mobile (`≤ 768px`):** Stacks the header, hero banner, search bar, and footer vertically, and converts all card grids into a clean single-column layout.
  * **Small Mobile (`≤ 480px`):** Scales down hero heading typography and image heights for compact screens.

---

## Project Structure
```text
capstone-StudentName-lab5/
├── index.html
├── style.css
├── images/
└── README.md
```

---

## How to Run Locally
1. Clone or download this repository to your computer.
2. Open the project folder (`capstone-StudentName-lab5`).
3. Double-click `index.html` to open it in any modern web browser (Chrome, Edge, Firefox, or Safari), or run it via the **Live Server** extension in VS Code.

