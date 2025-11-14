================================================================================
                    Section A: Webpage name: AgriSmart Hub
================================================================================

OVERVIEW:
---------
Create a 5-page responsive website for a fictional agribusiness platform called 
AgriSmart Hub. The site connects farmers, buyers, and agri-experts, offering 
insights, services, and innovations for modern agriculture. The website is built 
using HTML, Bootstrap 5, and custom CSS. The site must be fully responsive and 
visually consistent with a soft green color scheme.


PAGES & REQUIREMENTS:
---------------------

1. HOME (index.html)
   - Bootstrap navbar linking to all five pages with logo
   - Breadcrumb navigation below header
   - Hero section with background image and 'Join Now' button
   - Three feature cards:
     * Smart Farming Tech
     * Market Access Platform
     * Climate Advisory Services
   - Footer with logo, navigation links, newsletter subscription form, 
     copyright, and social media icons (Facebook, Instagram, Telegram, TikTok)
   - Theme toggle button (Dark/Light mode) in navbar

2. ABOUT (about.html)
   - Breadcrumb navigation (Home > About)
   - Two-column layout with image and text describing mission and vision
   - Mission and Vision section with icons and cards
   - Progress Bar section showing goals achieved:
     * 80% Farmer Digitalization Target
     * 65% Climate Resilience Programs
     * 90% Market Linkage Expansion
   - Footer with all navigation and social media links

3. SERVICES (services.html)
   - Breadcrumb navigation (Home > Services)
   - Grid of six Bootstrap cards showing services:
     * Smart Irrigation
     * Drone Mapping
     * Digital Marketplace
     * Soil Health Analytics
     * Supply Chain Traceability
     * Financial Advisory
   - Each card has an image, short description, and 'Learn More' button

4. INNOVATIONS (innovations.html)
   - Breadcrumb navigation (Home > Innovations)
   - Carousel displaying 3 innovation images with captions:
     * Autonomous Field Operations
     * Vertical Farming Systems
     * AI-Driven Crop Analytics
   - Embedded YouTube video about smart farming technologies
   - Footer with all navigation and social media links

5. CONTACT (contact.html)
   - Breadcrumb navigation (Home > Contact)
   - Bootstrap contact form with fields:
     * Name
     * Email
     * Subject
     * Message
   - Sidebar card with contact details:
     * Phone: +251923839548
     * Email: natenaelkaleb08@gmail.com
     * Address: Addis Ababa, Arat Kilo, Addis Ababa University
   - Embedded Google Map iframe showing office location
   - Footer with all navigation and social media links


IMAGE PLACEHOLDERS USED:
------------------------

All images should be placed in the 'images' folder within the AgriSmart_Hub 
directory. The following image files are referenced in the HTML and CSS code:

1. logo.png
   - Used in: All pages (header navbar and footer)
   - Location: Header and footer logo

2. image_1.png
   - Used in: index.html (hero section background)
   - Location: CSS background-image for .hero-section

3. image_2.png
   - Used in: All pages (breadcrumb background)
   - Location: CSS background-image for .breadcrumb-container

4. image_3.png
   - Used in: index.html
   - Location: Smart Farming Tech feature card image

5. image_4.png
   - Used in: index.html
   - Location: Market Access Platform feature card image

6. image_5.png
   - Used in: index.html
   - Location: Climate Advisory Services feature card image

7. image_6.png
   - Used in: about.html
   - Location: Farmers collaborating image

8. image_7.jpg
   - Used in: services.html
   - Location: Drone Mapping service card image

9. image_8.png
   - Used in: services.html
   - Location: Smart Irrigation service card image

10. image_9.png
    - Used in: services.html
    - Location: Digital Marketplace service card image

11. image_10.png
    - Used in: services.html
    - Location: Soil Health Analytics service card image

12. image_11.png
    - Used in: services.html
    - Location: Supply Chain Traceability service card image

13. image_12.png
    - Used in: services.html
    - Location: Financial Advisory service card image

14. image_13.jpg
    - Used in: innovations.html
    - Location: Autonomous Field Operations carousel image

15. image_14.jpg
    - Used in: innovations.html
    - Location: AI-Driven Crop Analytics carousel image

16. image_15.png
    - Used in: innovations.html
    - Location: Vertical Farming Systems carousel image


STYLING & ASSETS:
-----------------

- External CSS file: 'style.css'
  * Colors: Soft green color scheme (#2e7d32, #81c784, #f1f8e9)
  * Custom fonts and hover effects
  * Responsive design breakpoints
  * Dark/Light mode theme support

- Bootstrap 5: Loaded via CDN
  * Navbar, cards, carousel, forms, grid system

- Font Awesome 6.5.1: Loaded via CDN (used for icons)

- Social Media Icons: Inline SVG icons (Facebook, Instagram, Telegram, TikTok)

- Color Scheme:
  * Primary Green: #2e7d32
  * Accent Green: #81c784
  * Light Green: #f1f8e9
  * Dark Text: #333
  * White: #fff


FEATURES IMPLEMENTED:
---------------------

1. Fully Responsive Design
   - Works on desktop, tablet, and mobile devices
   - Mobile-friendly navigation menu with toggle button
   - Responsive grid layouts for all cards and sections

2. Navigation Features
   - Sticky navbar that stays fixed at top when scrolling
   - Breadcrumb navigation on all pages
   - Functional links between all pages

3. Interactive Elements
   - Dark/Light theme toggle button in navbar
   - Carousel for innovation images
   - Newsletter subscription form (frontend only)
   - Contact form (frontend only)
   - Hover effects on buttons and cards

4. Accessibility
   - Proper ARIA labels
   - Semantic HTML structure
   - Alt text for all images


FILE STRUCTURE:
---------------

AgriSmart_Hub/
├── index.html
├── about.html
├── services.html
├── innovations.html
├── contact.html
├── style.css
├── README.txt
└── images/
    ├── logo.png
    ├── image_1.png
    ├── image_2.png
    ├── image_3.png
    ├── image_4.png
    ├── image_5.png
    ├── image_6.png
    ├── image_7.jpg
    ├── image_8.png
    ├── image_9.png
    ├── image_10.png
    ├── image_11.png
    ├── image_12.png
    ├── image_13.jpg
    ├── image_14.jpg
    └── image_15.png


HOW TO USE:
-----------

1. Extract the AgriSmart_Hub folder to your desired location

2. Ensure all HTML files, style.css, and the images folder are in the same 
   directory structure as shown above

3. Open any HTML file (e.g., index.html) in a modern web browser (Chrome, 
   Firefox, Safari, Edge)

4. No server is required - the website works locally

5. All internal links between pages are functional

6. Make sure all images are placed in the 'images' folder with the exact 
   filenames listed above


TECHNICAL DETAILS:
------------------

- HTML5
- Bootstrap 5.3.3 (via CDN)
- Font Awesome 6.5.1 (via CDN)
- Custom CSS (style.css)
- JavaScript for:
  * Mobile menu toggle functionality
  * Theme switching (Dark/Light mode)
  * Copyright year display
  * Carousel functionality

- Browser Support: Modern browsers (Chrome, Firefox, Safari, Edge)


SUBMISSION REQUIREMENTS:
------------------------

- Folder name: 'AgriSmart_Hub'
- Files included:
  * index.html
  * about.html
  * services.html
  * innovations.html
  * contact.html
  * style.css
  * README.txt
  * images/ folder with all image files

- All links and pages must be functional locally (no server required)

- Zip the folder before submission

- All image placeholders must be replaced with actual images before final 
  deployment


NOTES:
------

- The contact form and newsletter subscription form are frontend only - 
  they do not submit data to a server

- Theme preferences are saved in browser's local storage

- Google Map embed shows Addis Ababa University location

- YouTube video embed is optional but included in innovations page

- All pages share the same header (navbar) and footer for consistency


================================================================================
                              END OF README
================================================================================
