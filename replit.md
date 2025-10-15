# Kamal Plastics Website

## Overview
This is a static HTML website for Kamal Plastics, a PVC product manufacturing company based in Tindivanam, Tamil Nadu, India. The company was established in 1989 and specializes in manufacturing high-quality PVC electrical fittings and accessories.

## Project Structure
- **Frontend-only**: Pure static HTML/CSS/JavaScript website
- **Framework**: Bootstrap 5
- **Libraries**: jQuery, Owl Carousel, WOW.js, Animate.css, Tempus Dominus
- **Server**: Python's built-in HTTP server for local development
- **Typography**: Poppins (modern sans-serif), Maturasc (brand logo)

## Key Features
- Modern two-page product architecture for Kamal products
- Product catalogs for Kamal and Rajal brand products
- Responsive design with Bootstrap
- Image carousels for product display
- Contact form with Google Forms integration
- Social media integration (Instagram)
- SEO optimization with JSON-LD schema markup

## Products Architecture

### Kamal Products (Modern Two-Page Design)
**Product Listing Page** (`kamal.html`):
- Hero section with product category description
- Category filter tabs (Junction Boxes, Fan Boxes & Ceiling Plates, Electrical Fittings, Spot Boxes & Insulators)
- Clean product cards showing only: image, product name, "View Details" button
- Responsive 3-column (desktop) / 2-column (tablet) / 1-column (mobile) grid layout

**Product Detail Page** (`product-detail.html`):
- Hero section with product image and basic info (name, colors, HSN code, MRP)
- Technical specifications grid
- WhatsApp inquiry integration (9789096669)
- Download brochure button
- Related products carousel
- Breadcrumb navigation
- JSON-LD Product Schema for SEO

**Product Data** (`js/products-data.js`):
- 29 Kamal products with complete specifications
- Helper functions: `getProductBySlug()`, `getProductsByCategory()`, `getRelatedProducts()`, `getCategories()`
- URL pattern: `/product-detail.html?product={slug}`

### Kamal Brand Product Categories
- **Junction Boxes**: Deep Gold (3mm), Deep (2mm), Open variants
- **Fan Boxes & Ceiling Plates**: PVC Fan Boxes (110mm, 120mm), Metal Fan Boxes, Ceiling Plates
- **Electrical Fittings**: PVC Elbows, Tees, Bends (ISI & FRLS variants)
- **Spot Boxes & Insulators**: Spot Boxes, Wooden Reel Insulators

### Rajal Products (Modern Two-Page Design)
**Product Listing Page** (`rajal.html`):
- Hero section with product category description
- Category filter tabs (Junction Boxes, Fan Boxes, Ceiling Plates, Bends, Spot Boxes)
- Clean product cards showing only: image, product name, "View Details" button
- Responsive 3-column (desktop) / 2-column (tablet) / 1-column (mobile) grid layout

**Product Detail Page** (`product-detail.html`):
- Unified detail page for both Kamal and Rajal brands
- Dynamic brand detection via URL parameter `?product={slug}&brand={brand}`
- Hero section with product image and basic info (name, colors, HSN code, MRP)
- Technical specifications grid
- WhatsApp inquiry integration (9789096669)
- Download brochure button
- Related products carousel (brand-specific)
- Breadcrumb navigation with brand-aware links
- JSON-LD Product Schema for SEO

**Product Data** (`js/rajal-products-data.js`):
- 9 Rajal products with complete specifications
- Helper functions: `getRajalProductBySlug()`, `getRajalProductsByCategory()`, `getRajalRelatedProducts()`, `getRajalCategories()`
- URL pattern: `/product-detail.html?product={slug}&brand=rajal`

### Rajal Brand Product Categories
- **Junction Boxes**: 19mm Open, 25mm Open, 19mm Deep (2mm), 25mm Deep (2mm)
- **Fan Boxes**: Rajal Fan Box
- **Ceiling Plates**: Rajal Ceiling Plate
- **Bends**: 19mm Bend, 25mm Bend
- **Spot Boxes**: Rajal Spot Box

## Design System
### Color Palette
- **Primary**: #7a2f0f (Brand brown)
- **Light**: #eff5ff (Background tint)
- **Dark**: #1b2c51 (Text/headings)
- **Secondary**: #6c757d (Muted elements)
- **Accent**: #0d6efd (Bootstrap primary for CTAs)

### Typography
- **Headings**: Poppins, 600-700 weight
- **Body**: Poppins, 400 weight
- **Logo**: Maturasc font family

### Spacing
- **Section padding**: 80-100px vertical
- **Card spacing**: 30px gap between cards
- **Consistent margins**: 20-30px for content blocks

## Technical Setup
- **Port**: 5000 (frontend)
- **Host**: 0.0.0.0 (allows proxy access in Replit)
- **Cache Control**: Disabled for development

## Recent Changes
### October 2025
- **Image Loading Effects**: Implemented progressive blur-to-clear loading with spinner icons
  - Added CSS blur effect (20px blur) on initial load with smooth transition (0.5s ease)
  - Images start blurred and scaled (1.1x), then transition to sharp and normal size when loaded
  - Added animated loading spinner (brown/white circular spinner) that appears while images load
  - Implemented on index.html, about.html, contact.html, our-packaging.html, and product-detail.html
  - NOT applied to kamal.html and rajal.html product listing pages (kept instant loading for product browsing)
  - Enhances perceived performance and user experience during image loading
- **Product Detail Navigation Enhancement**: Updated navbar in product-detail.html to match index.html
  - Added full dropdown menus for Kamal Products (29 items) and Rajal Products (9 items)
  - Implemented smart click behavior: first click navigates to page, second click shows dropdown
  - Consistent navigation experience across all pages
- **Footer Credit Update**: Changed designer credit from "DigiVerza" to "DigiVerz" across all 7 pages
- **Dropdown Navigation to Product Cards**: Enabled direct navigation from dropdown menus to product cards
  - Added product slug IDs to all dynamically rendered product cards
  - Implemented smooth scroll navigation with hash anchors (e.g., kamal.html#product-slug)
  - Added visual highlight animation (2s pulse effect) when navigating to a product
  - Updated both kamal.html and rajal.html with scroll-to-product functionality
- **Mobile Navigation Enhancement**: Added "Get Quote" link to mobile navigation menu
  - Implemented mobile-specific "Get Quote" link in navbar across all pages
  - Uses Bootstrap d-lg-none class to show only on mobile/tablet devices
  - Desktop button version (d-none d-lg-block) remains unchanged
  - Updated: index, about, contact, kamal, rajal, product-detail, our-packaging, 404 pages
- **Rajal Products Redesign**: Implemented modern two-page architecture
  - Redesigned rajal.html with minimal product listing page and category filtering
  - Created rajal-products-data.js with 9 products and helper functions
  - Updated product-detail.html to dynamically handle both Kamal and Rajal brands
  - Implemented brand-aware navigation, breadcrumbs, and related products
  - Fixed category filtering bug (case-insensitive 'all' handling)
- **Kamal Products Redesign**: Implemented modern two-page architecture
  - Created minimal product listing page with category filtering
  - Built comprehensive product detail pages with full specifications
  - Added 29 products with complete data structure in `js/products-data.js`
  - Implemented dynamic routing and product rendering
  - Added JSON-LD schema for SEO optimization
  - Integrated WhatsApp inquiry and brochure download features
- Initial import from GitHub (October 2025)
- Added Python HTTP server for local development
- Configured for Replit environment
- Added .gitignore for Python and development files

## Directory Structure
```
/
├── index.html              # Homepage
├── about.html              # About page
├── kamal.html              # Kamal products listing (modern design)
├── product-detail.html     # Individual product detail page
├── rajal.html              # Rajal products catalog
├── contact.html            # Contact page
├── our-packaging.html      # Packaging information
├── css/
│   ├── bootstrap.min.css   # Bootstrap framework
│   └── style.css           # Custom styles
├── js/
│   ├── products-data.js    # Kamal product database & helper functions
│   ├── rajal-products-data.js  # Rajal product database & helper functions
│   └── main.js             # Site-wide JavaScript
├── img/
│   ├── kamal/              # Kamal product images by category
│   └── RAJALPRODUCTS/      # Rajal product images by category
├── lib/                    # Third-party libraries
└── server.py               # Development server
```

## Development
The website runs on a simple Python HTTP server that serves static files with cache control disabled to ensure changes are immediately visible during development.

## SEO Optimization
- Proper H1/H2 heading hierarchy
- Descriptive meta tags (title, description, keywords)
- Alt text for all product images
- JSON-LD Product Schema on detail pages
- Clean URL structure with product slugs
- Responsive meta viewport tags
