
# ASSETS.md — Product Data and Visual Assets

## 1. Objective

Use ready-made product datasets and visual assets to
accelerate e-commerce application development.

Avoid manually creating sample product data or
searching for individual product images.

---

## 2. Product Data Sources

### DummyJSON — Primary Source

Website:
https://dummyjson.com/

Product API:
https://dummyjson.com/products?limit=0

API Documentation:
https://dummyjson.com/docs/products

GitHub Repository:
https://github.com/Ovi/DummyJSON

Available data:

- Product names
- Product descriptions
- Product images
- Product thumbnails
- Categories
- Prices
- Stock quantities
- Brands

No API key is required for public product retrieval.

### Fake Store API — Alternative Source

Website:
https://fakestoreapi.com/

Product API:
https://fakestoreapi.com/products

Use this as an alternative sample product dataset.

---

## 3. Homepage and Banner Images

### Unsplash

https://unsplash.com/s/photos/ecommerce

Use for:

- Homepage hero images
- Promotional banners
- Category banners
- Lifestyle images

### Pexels

https://www.pexels.com/search/product/

Use for:

- Product photography
- Promotional images
- Homepage sections
- Category images

Verify image licensing before use or redistribution.

---

## 4. Image Storage

Use Cloudinary for permanent product image storage.

Website:
https://cloudinary.com/

Dashboard:
https://console.cloudinary.com/

### Environment Variables

CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

### Recommended Cloudinary Folder Structure

ecommerce/
├── products/
├── categories/
└── banners/

---

## 5. Product Data Seeding

Create a reusable Prisma database seed script.

### Seed Requirements

- [ ] Fetch 30 sample products from DummyJSON.
- [ ] Select products across multiple categories.
- [ ] Create categories in Neon PostgreSQL.
- [ ] Import product names.
- [ ] Import product descriptions.
- [ ] Import stock quantities.
- [ ] Assign realistic demo prices in INR.
- [ ] Verify product image usage permissions.
- [ ] Upload permitted product images to Cloudinary.
- [ ] Store Cloudinary image URLs.
- [ ] Store Cloudinary public IDs.
- [ ] Generate unique product slugs.
- [ ] Prevent duplicate product records.
- [ ] Prevent duplicate image uploads.
- [ ] Handle failed API requests.
- [ ] Handle failed image uploads.
- [ ] Report successful and failed imports.

### Recommended Seed File

backend/prisma/seed-products.js

### Recommended Execution Command

npm run seed:products

Configure this script in the backend package.json.

---

## 6. Data Import Flow

DummyJSON API
      |
Fetch sample products
      |
Validate product data
      |
Create product categories
      |
Upload permitted images to Cloudinary
      |
Store product records using Prisma
      |
Neon PostgreSQL
      |
Node.js REST API
      |
Next.js Storefront

---

## 7. Frontend Asset Requirements

- Use high-quality product images.
- Maintain consistent product image aspect ratios.
- Use responsive images.
- Use Next.js Image component where appropriate.
- Configure approved Cloudinary remote image patterns.
- Add meaningful alternative text.
- Use fallback images when necessary.
- Avoid unnecessary large image downloads.
- Optimize images for mobile devices.
- Avoid broken image URLs.

---

## 8. Security and Usage Rules

- Never expose Cloudinary API secrets.
- Never hardcode credentials.
- Validate external product data before importing.
- Validate image file types and sizes.
- Verify image licensing and redistribution rights.
- Import images only from approved sources.
- Do not allow unrestricted external image fetching.
- Do not collect real customer data from external APIs.
- Do not overwrite existing administrator-created products.
- Do not reset the database during product seeding.

Follow SECURITY.md for all image upload requirements.

---

## 9. AI Agent Instructions

Use DummyJSON as the primary sample product data source.

Use Unsplash and Pexels for homepage banners and
promotional images where their usage terms permit.

Implement product seeding during Phase 4 of PLAN.md.

Use external APIs only for initial sample data imports.

The actual e-commerce application must retrieve product
data from our own Node.js backend and Neon PostgreSQL.

Do not make the storefront dependent on DummyJSON
or Fake Store API availability.

Follow:

- PRD.md
- RULES.md
- SECURITY.md
- PLAN.md
- ASSETS.md

---

## 10. Completion Checklist

- [ ] Product dataset selected.
- [ ] Sample categories created.
- [ ] Product seed script implemented.
- [ ] Sample products imported.
- [ ] Product images stored in Cloudinary.
- [ ] Product images display correctly.
- [ ] Homepage banners configured.
- [ ] Category images configured.
- [ ] Duplicate imports prevented.
- [ ] Image loading verified.
- [ ] Image usage rights reviewed.

---

End of ASSETS.md
