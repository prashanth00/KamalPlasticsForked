# Kamal Plastics Website

## Overview
This is a static HTML website for Kamal Plastics, a PVC product manufacturing company based in Tindivanam, Tamil Nadu, India. The company was established in 1989 and specializes in manufacturing high-quality PVC electrical fittings and accessories.

## Project Structure
- **Frontend-only**: Pure static HTML/CSS/JavaScript website
- **Framework**: Bootstrap 5
- **Libraries**: jQuery, Owl Carousel, WOW.js, Animate.css, Tempus Dominus
- **Server**: Python's built-in HTTP server for local development

## Key Features
- Product catalogs for Kamal and Rajal brand products
- Responsive design with Bootstrap
- Image carousels for product display
- Contact form with Google Forms integration
- Social media integration (Instagram)

## Products
### Kamal Brand Products
- PVC Junction Boxes (Deep Gold, Deep, Open variants)
- Fan Boxes (PVC and Metal)
- Ceiling Plates
- Electrical Fittings (Elbows, Tees, Bends)
- Spot Boxes
- Insulators

### Rajal Brand Products
- Junction Boxes (Open and Deep variants)
- Fan Boxes
- Ceiling Plates
- PVC Bends
- Spot Boxes

## Technical Setup
- **Port**: 5000 (frontend)
- **Host**: 0.0.0.0 (allows proxy access in Replit)
- **Cache Control**: Disabled for development

## Recent Changes
- Initial import from GitHub (October 2025)
- Added Python HTTP server for local development
- Configured for Replit environment
- Added .gitignore for Python and development files

## Directory Structure
```
/
├── index.html          # Homepage
├── about.html          # About page
├── kamal.html          # Kamal products catalog
├── rajal.html          # Rajal products catalog
├── contact.html        # Contact page
├── our-packaging.html  # Packaging information
├── css/                # Stylesheets
├── js/                 # JavaScript files
├── img/                # Product images and assets
├── lib/                # Third-party libraries
└── server.py           # Development server
```

## Development
The website runs on a simple Python HTTP server that serves static files with cache control disabled to ensure changes are immediately visible during development.
