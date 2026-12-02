# NOORA — Everyday Fashion Website

A responsive, single-page fashion store website built with **HTML5 and CSS3 only** (no JavaScript, no frameworks).

## Overview
NOORA is a fashion brand landing page that shows a new-season collection, product highlights, and a newsletter sign-up. The design is clean and minimal, with a soft neutral palette and an elegant serif and sans-serif font pairing.

## Sections
- **Announcement bar:** Free-shipping offer with a shop link
- **Header:** Logo, navigation links, and Search / Wishlist / Bag links (sticky on scroll)
- **Hero:** Headline, tagline, call-to-action button, and a large editorial photo
- **Categories:** Six round image links (Women, Men, Bags, Footwear, Hats, Sunglasses)
- **Knitwear promo:** Banner image with text and an "Explore knitwear" button
- **Featured collection:** Four product cards with price, discount tag, and wishlist button
- **Style spotlight:** Large product photo with description, price, and size selector
- **Our story:** Short brand statement
- **Newsletter:** Email sign-up form with label and validation
- **Footer:** Quick links, help links, social icons, and copyright

## Technologies & Techniques
- Semantic HTML5 (`header`, `nav`, `main`, `section`, `article`, `footer`)
- CSS3 with **Flexbox** and **Grid** layouts
- CSS variables (`:root`) for colours and fonts
- Google Fonts (DM Serif Display and Manrope)
- Hover effects, transitions, and a hero fade-in animation
- Accessibility: skip link, alt text on all images, `aria-labels`, visible focus styles, and reduced-motion support

## Responsive Breakpoints

| Screen size | Layout change |
| :--- | :--- |
| ≤ 1024px | Shop section becomes one column |
| ≤ 768px | Header stacks, hero and spotlight become one column, products show 2 per row |
| ≤ 560px | Newsletter form stacks vertically |
| ≤ 360px | Categories and footer switch to compact layouts |

## Folder Structure
```text
fashion-site/
├── index.html
├── style.css
└── images/
    ├── hero.jpg
    ├── cat-women.jpg, cat-men.jpg, cat-bags.jpg
    ├── cat-shoes.jpg, cat-hats.jpg, cat-sunglasses.jpg
    ├── promo-knitwear.jpg
    ├── product-1-sweater.jpg, product-2-top.jpg
    ├── product-3-trench.jpg, product-4-dress.jpg
    └── spotlight-trench.jpg
```

## How to Run
1. Download or clone the project folder.
2. Add the images to the `images/` folder using the exact filenames above (free photos from Unsplash, Pexels, or Pixabay).
3. Open `index.html` in any web browser.

## Author
Kaushik Shankar Hansdah — 1st-year Web Development Student
