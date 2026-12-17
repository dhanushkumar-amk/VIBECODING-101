
# PLAN.md — E-Commerce Implementation Plan

## 1. Objective

Build a complete, secure, responsive e-commerce application
using a phase-by-phase development approach.

The project is divided into exactly 10 phases:

- Phase 1: Project and folder initialization.
- Phase 2–9: Complete backend and corresponding frontend features.
- Phase 10: Testing, security review and release verification.

Each phase must be completed and verified before proceeding
to the next phase.

---

## 2. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js |
| Styling | Tailwind CSS |
| Language | JavaScript |
| Backend | Node.js and Express.js |
| Database | Neon PostgreSQL |
| ORM | Prisma |
| Authentication | JWT |
| Password Hashing | bcrypt |
| Image Storage | Cloudinary |
| Frontend Deployment | Vercel |
| Backend Deployment | Render |
| Version Control | Git and GitHub |
| API Architecture | REST API |

Do not introduce additional technologies without approval.

---

## 3. Development Workflow

For every implementation phase:

1. Read PRD.md.
2. Read RULES.md.
3. Read SECURITY.md.
4. Read README.md.
5. Read PLAN.md.
6. Inspect the existing implementation.
7. Prepare a phase-specific implementation plan.
8. Implement backend functionality.
9. Implement corresponding frontend functionality.
10. Integrate frontend and backend.
11. Test the complete feature.
12. Review code quality and security.
13. Fix identified issues.
14. Update the implementation checklist.
15. Report results and remaining blockers.
16. Wait for approval before starting the next phase.

Never mark an unverified task as completed.

---

# PHASE 1 — Project and Folder Initialization

## Objective

Initialize the complete project structure and establish
a working frontend and backend environment.

Do not implement business features in this phase.

## Backend Tasks

- [ ] Initialize Node.js project.
- [ ] Install Express.js.
- [ ] Configure package.json.
- [ ] Configure development and production scripts.
- [ ] Create backend folder structure.
- [ ] Create Express application.
- [ ] Create server entry point.
- [ ] Configure environment variables.
- [ ] Configure CORS.
- [ ] Configure security headers.
- [ ] Configure request body limits.
- [ ] Configure centralized error handling.
- [ ] Create health-check endpoint.
- [ ] Create .env.example.

## Frontend Tasks

- [ ] Initialize Next.js using App Router.
- [ ] Configure JavaScript.
- [ ] Configure Tailwind CSS.
- [ ] Create frontend folder structure.
- [ ] Configure global styles.
- [ ] Create root layout.
- [ ] Create basic navigation shell.
- [ ] Create reusable API client.
- [ ] Configure backend API URL.
- [ ] Create .env.example.

## Repository Tasks

- [ ] Initialize Git repository.
- [ ] Configure .gitignore.
- [ ] Verify all documentation files.
- [ ] Document installation commands.
- [ ] Document development commands.
- [ ] Verify dependency lockfiles.

## Folder Structure

ecommerce/
├── PRD.md
├── RULES.md
├── SECURITY.md
├── README.md
├── PLAN.md
├── .gitignore
│
├── frontend/
│   ├── app/
│   ├── components/
│   ├── context/
│   ├── hooks/
│   ├── lib/
│   ├── utils/
│   ├── public/
│   ├── .env.example
│   └── package.json
│
└── backend/
    ├── prisma/
    ├── src/
    │   ├── config/
    │   ├── controllers/
    │   ├── routes/
    │   ├── services/
    │   ├── middleware/
    │   ├── validators/
    │   ├── utils/
    │   ├── app.js
    │   └── server.js
    ├── tests/
    ├── .env.example
    └── package.json

## API Endpoint

| Method | Endpoint |
|---|---|
| GET | /api/v1/health |

## Verification

- [ ] Frontend starts successfully.
- [ ] Backend starts successfully.
- [ ] Health endpoint returns HTTP 200.
- [ ] Frontend can communicate with backend.
- [ ] Frontend production build succeeds.
- [ ] No sensitive credentials are committed.

## Completion Criteria

Both applications run independently and the project
structure is ready for feature development.

---

# PHASE 2 — Database, Authentication and Authorization

## Objective

Configure the database and implement a complete
authentication system for customers and administrators.

## Database Tasks

- [ ] Create Neon PostgreSQL database.
- [ ] Configure Prisma ORM.
- [ ] Configure database connection.
- [ ] Define database models.
- [ ] Define database relationships.
- [ ] Define database enums.
- [ ] Define database indexes.
- [ ] Define unique constraints.
- [ ] Add required PostgreSQL CHECK constraints.
- [ ] Generate Prisma client.
- [ ] Execute initial development migration.
- [ ] Create controlled administrator seed script.

## Database Models

- User
- Category
- Product
- ProductImage
- Cart
- CartItem
- Order
- OrderItem

## Backend Tasks

- [ ] Implement user registration.
- [ ] Implement email normalization.
- [ ] Implement duplicate email validation.
- [ ] Implement bcrypt password hashing.
- [ ] Implement user login.
- [ ] Implement JWT generation.
- [ ] Implement JWT verification.
- [ ] Implement authentication middleware.
- [ ] Implement role-based authorization.
- [ ] Implement administrator middleware.
- [ ] Implement current-user endpoint.
- [ ] Implement password change.
- [ ] Implement authentication rate limiting.
- [ ] Implement secure error responses.

## Frontend Tasks

- [ ] Create login page.
- [ ] Create registration page.
- [ ] Implement form validation.
- [ ] Implement authentication context.
- [ ] Implement in-memory JWT handling.
- [ ] Attach JWT to protected API requests.
- [ ] Implement logout.
- [ ] Implement protected customer routes.
- [ ] Implement protected administrator routes.
- [ ] Implement role-based navigation.
- [ ] Handle expired authentication tokens.
- [ ] Implement loading and error states.

## API Endpoints

| Method | Endpoint |
|---|---|
| POST | /api/v1/auth/register |
| POST | /api/v1/auth/login |
| GET | /api/v1/auth/me |
| PATCH | /api/v1/auth/password |

## Security Requirements

- Passwords must be hashed using bcrypt.
- Public registration must create CUSTOMER accounts only.
- JWTs must not be stored in localStorage.
- Administrator authorization must be enforced on the backend.
- Password hashes must never appear in API responses.
- JWT verification must follow SECURITY.md.

## Verification

- [ ] Database connection works.
- [ ] Database migrations execute successfully.
- [ ] Administrator seed works.
- [ ] Customer registration works.
- [ ] Customer login works.
- [ ] Administrator login works.
- [ ] Logout works.
- [ ] Invalid credentials are rejected.
- [ ] Duplicate emails are rejected.
- [ ] Expired JWTs are rejected.
- [ ] Customers cannot access administrator endpoints.

## Completion Criteria

Customers and administrators can authenticate securely
through the frontend and backend.

Reauthentication after page reload is acceptable under
the approved in-memory JWT strategy.

---

# PHASE 3 — Category Management

## Objective

Implement complete category management functionality
for administrators and public category discovery.

## Backend Tasks

- [ ] Implement category creation.
- [ ] Implement category listing.
- [ ] Implement category update.
- [ ] Implement category deletion.
- [ ] Implement public category listing.
- [ ] Implement category slug generation.
- [ ] Validate category name and slug.
- [ ] Prevent duplicate category names.
- [ ] Prevent duplicate category slugs.
- [ ] Prevent deletion of categories containing products.
- [ ] Seed sample categories.
- [ ] Enforce administrator authorization.

## Frontend Tasks

- [ ] Create administrator category page.
- [ ] Create category listing table.
- [ ] Create category creation form.
- [ ] Create category editing form.
- [ ] Implement category deletion.
- [ ] Implement confirmation dialogs.
- [ ] Integrate category APIs.
- [ ] Implement loading states.
- [ ] Implement empty states.
- [ ] Implement success messages.
- [ ] Implement error messages.

## Frontend Routes

- /admin/categories

## API Endpoints

| Method | Endpoint |
|---|---|
| GET | /api/v1/categories |
| GET | /api/v1/admin/categories |
| POST | /api/v1/admin/categories |
| PATCH | /api/v1/admin/categories/:id |
| DELETE | /api/v1/admin/categories/:id |

## Verification

- [ ] Administrator can create categories.
- [ ] Administrator can edit categories.
- [ ] Administrator can delete unused categories.
- [ ] Duplicate categories are rejected.
- [ ] Categories containing products cannot be deleted.
- [ ] Guests can view public categories.
- [ ] Customers cannot modify categories.

## Completion Criteria

Category management works completely through the
administrator interface and is ready for product management.

---

# PHASE 4 — Product, Inventory and Image Management

## Objective

Implement complete administrator product management,
inventory management and Cloudinary image storage.

## Backend Tasks

- [ ] Implement product creation.
- [ ] Implement product listing.
- [ ] Implement product detail retrieval.
- [ ] Implement product update.
- [ ] Implement product archiving.
- [ ] Implement product slug generation.
- [ ] Implement category assignment.
- [ ] Implement stock updates.
- [ ] Implement low-stock identification.
- [ ] Implement out-of-stock identification.
- [ ] Configure Cloudinary.
- [ ] Implement image upload.
- [ ] Implement multiple product images.
- [ ] Implement image deletion.
- [ ] Store Cloudinary image URL.
- [ ] Store Cloudinary public ID.
- [ ] Validate product prices.
- [ ] Validate stock quantities.
- [ ] Validate uploaded files.
- [ ] Prevent unauthorized image deletion.
- [ ] Clean up failed or orphaned uploads.
- [ ] Preserve historical order images.
- [ ] Seed sample products.

## Frontend Tasks

- [ ] Create administrator product listing page.
- [ ] Create product creation page.
- [ ] Create product editing page.
- [ ] Create reusable product form.
- [ ] Create category selection component.
- [ ] Implement product image preview.
- [ ] Implement image upload interface.
- [ ] Implement multiple image uploads.
- [ ] Implement image removal.
- [ ] Implement stock update interface.
- [ ] Display low-stock indicators.
- [ ] Display out-of-stock indicators.
- [ ] Implement product archiving.
- [ ] Implement pagination.
- [ ] Implement confirmation dialogs.
- [ ] Integrate all product APIs.

## Frontend Routes

- /admin/products
- /admin/products/create
- /admin/products/[id]/edit

## API Endpoints

| Method | Endpoint |
|---|---|
| GET | /api/v1/admin/products |
| GET | /api/v1/admin/products/:id |
| POST | /api/v1/admin/products |
| PATCH | /api/v1/admin/products/:id |
| DELETE | /api/v1/admin/products/:id |
| PATCH | /api/v1/admin/products/:id/stock |
| POST | /api/v1/admin/products/:id/images |
| DELETE | /api/v1/admin/products/:id/images/:imageId |

## Image Upload Requirements

- Supported formats: JPEG, PNG and WebP.
- Maximum image size: 5 MB.
- Maximum images per product: 5.
- Validate actual file signatures.
- Validate decoded image dimensions.
- Restrict uploads to administrators.
- Keep Cloudinary credentials on the backend.

## Verification

- [ ] Administrator can create products.
- [ ] Administrator can edit products.
- [ ] Administrator can archive products.
- [ ] Product images upload successfully.
- [ ] Product images display correctly.
- [ ] Inventory updates correctly.
- [ ] Negative stock is rejected.
- [ ] Invalid product prices are rejected.
- [ ] Invalid image formats are rejected.
- [ ] Unauthorized uploads are rejected.

## Completion Criteria

Administrators can manage the complete product lifecycle,
including product information, images and inventory.

---

# PHASE 5 — Customer Storefront and Product Discovery

## Objective

Implement the customer-facing storefront with product
browsing, searching, filtering and product details.

## Backend Tasks

- [ ] Implement public product listing.
- [ ] Implement product detail endpoint.
- [ ] Implement product search by name.
- [ ] Implement product search by description.
- [ ] Implement category filtering.
- [ ] Implement minimum price filtering.
- [ ] Implement maximum price filtering.
- [ ] Implement stock availability filtering.
- [ ] Implement price ascending sorting.
- [ ] Implement price descending sorting.
- [ ] Implement newest product sorting.
- [ ] Implement pagination.
- [ ] Validate search and filter parameters.
- [ ] Exclude archived products from public responses.
- [ ] Return only required public product information.

## Frontend Tasks

- [ ] Create responsive navigation bar.
- [ ] Create home page.
- [ ] Create hero section.
- [ ] Create featured categories section.
- [ ] Create featured products section.
- [ ] Create latest products section.
- [ ] Create reusable product card.
- [ ] Create product catalogue page.
- [ ] Create search component.
- [ ] Create category filter.
- [ ] Create price filter.
- [ ] Create sorting controls.
- [ ] Create pagination component.
- [ ] Create product details page.
- [ ] Create product image gallery.
- [ ] Create quantity selector.
- [ ] Prepare add-to-cart button.
- [ ] Create footer.
- [ ] Configure Cloudinary remote image patterns.
- [ ] Implement responsive mobile layout.
- [ ] Implement loading and empty states.
- [ ] Implement product not-found state.

## Frontend Routes

- /
- /products
- /products/[slug]

## API Endpoints

| Method | Endpoint |
|---|---|
| GET | /api/v1/products |
| GET | /api/v1/products/:slug |
| GET | /api/v1/categories |

## Supported Query Parameters

- search
- category
- minPrice
- maxPrice
- inStock
- sort
- page
- limit

Default page: 1.

Default limit: 12.

Maximum limit: 50.

## Verification

- [ ] Guests can browse products.
- [ ] Product search works.
- [ ] Category filtering works.
- [ ] Price filtering works.
- [ ] Sorting works.
- [ ] Pagination works.
- [ ] Product details display correctly.
- [ ] Product images load correctly.
- [ ] Archived products are hidden.
- [ ] Mobile layout works correctly.

## Completion Criteria

Customers can discover and inspect real products stored
in Neon PostgreSQL.

The add-to-cart action becomes functional in Phase 6.

---

# PHASE 6 — Shopping Cart

## Objective

Implement a persistent shopping cart with secure backend
validation and accurate server-side price calculations.

## Backend Tasks

- [ ] Implement cart creation.
- [ ] Implement cart retrieval.
- [ ] Implement add-to-cart functionality.
- [ ] Implement quantity increase.
- [ ] Implement quantity decrease.
- [ ] Implement item removal.
- [ ] Implement clear cart.
- [ ] Implement cart subtotal calculation.
- [ ] Implement cart total quantity.
- [ ] Validate product availability.
- [ ] Validate product stock.
- [ ] Prevent duplicate cart item records.
- [ ] Merge quantities for existing products.
- [ ] Handle concurrent cart updates safely.
- [ ] Enforce cart ownership.
- [ ] Persist cart data in PostgreSQL.

## Frontend Tasks

- [ ] Connect add-to-cart button to backend.
- [ ] Create shopping cart page.
- [ ] Create reusable cart item component.
- [ ] Implement quantity controls.
- [ ] Implement item removal.
- [ ] Implement clear cart action.
- [ ] Display cart subtotal.
- [ ] Display total quantity.
- [ ] Display navigation cart count.
- [ ] Implement empty cart state.
- [ ] Implement stock availability messages.
- [ ] Implement login redirect for guests.
- [ ] Implement checkout navigation.
- [ ] Integrate all cart APIs.

## Frontend Routes

- /cart

## API Endpoints

| Method | Endpoint |
|---|---|
| GET | /api/v1/cart |
| POST | /api/v1/cart/items |
| PATCH | /api/v1/cart/items/:itemId |
| DELETE | /api/v1/cart/items/:itemId |
| DELETE | /api/v1/cart |

## Business Rules

- One active cart per customer.
- A product appears only once per cart.
- Quantity must be a positive integer.
- Quantity must not exceed available stock.
- Archived products cannot be added.
- Cart prices must be calculated on the backend.
- Adding products to cart must not reserve inventory.
- Customers cannot access another customer's cart.

## Verification

- [ ] Customers can add products to cart.
- [ ] Existing product quantities merge correctly.
- [ ] Customers can update quantities.
- [ ] Customers can remove products.
- [ ] Customers can clear their cart.
- [ ] Cart persists after reload and reauthentication.
- [ ] Cart totals are accurate.
- [ ] Invalid quantities are rejected.
- [ ] Insufficient stock is handled.
- [ ] Unauthorized cart access is rejected.
- [ ] Cart operations do not reduce inventory.

## Completion Criteria

The shopping cart is fully integrated with the backend
and persists correctly in Neon PostgreSQL.

---

# PHASE 7 — Checkout and Order Creation

## Objective

Implement complete checkout functionality, simulated
payments and secure transactional order creation.

## Backend Tasks

- [ ] Implement shipping address validation.
- [ ] Implement checkout endpoint.
- [ ] Implement simulated payment success.
- [ ] Implement simulated payment failure.
- [ ] Implement checkout idempotency.
- [ ] Validate idempotency keys.
- [ ] Store request fingerprints for duplicate detection.
- [ ] Reject conflicting idempotency key reuse.
- [ ] Load authenticated customer's cart.
- [ ] Revalidate product availability.
- [ ] Revalidate product quantities.
- [ ] Retrieve current product prices.
- [ ] Calculate order totals on the backend.
- [ ] Implement Prisma checkout transaction.
- [ ] Implement conditional inventory reduction.
- [ ] Prevent concurrent checkout overselling.
- [ ] Generate unique order number.
- [ ] Create order records.
- [ ] Create order item records.
- [ ] Store historical product price snapshots.
- [ ] Store shipping address snapshots.
- [ ] Clear cart after successful checkout.
- [ ] Roll back failed checkout transactions.
- [ ] Implement customer-owned order detail retrieval.

## Frontend Tasks

- [ ] Create checkout page.
- [ ] Create shipping address form.
- [ ] Create order summary component.
- [ ] Display server-calculated order totals.
- [ ] Implement simulated payment interface.
- [ ] Clearly label payment as simulated.
- [ ] Implement checkout submission.
- [ ] Generate checkout idempotency key.
- [ ] Reuse idempotency key for request retries.
- [ ] Prevent duplicate submissions.
- [ ] Create order confirmation view.
- [ ] Display order number.
- [ ] Display purchased products.
- [ ] Display payment status.
- [ ] Refresh shopping cart count.
- [ ] Implement checkout loading states.
- [ ] Implement checkout error states.

## Frontend Routes

- /checkout
- /orders/[id]

## API Endpoints

| Method | Endpoint |
|---|---|
| POST | /api/v1/orders/checkout |
| GET | /api/v1/orders/:orderId |

## Shipping Information

- Full name.
- Phone number.
- Address line 1.
- Address line 2.
- City.
- State.
- Postal code.
- Country.

## Business Rules

- Empty carts cannot be checked out.
- Product prices must come from the database.
- Client-provided totals must never be trusted.
- Currency is INR.
- Shipping and taxes are zero for the demo.
- Payments are simulated only.
- Real payment credentials must not be collected.
- Inventory reduction and order creation must be atomic.
- Failed checkout must not modify inventory.
- Duplicate requests must not create duplicate orders.

## Checkout Transaction

1. Validate authenticated customer.
2. Check existing idempotency key.
3. Load shopping cart.
4. Validate products.
5. Calculate order totals.
6. Validate available inventory.
7. Conditionally reduce inventory.
8. Create order.
9. Create order items.
10. Clear shopping cart.
11. Commit transaction.
12. Return order confirmation.

If any operation fails, roll back the transaction.

## Verification

- [ ] Customers can complete checkout.
- [ ] Successful checkout creates an order.
- [ ] Order items are stored correctly.
- [ ] Inventory decreases correctly.
- [ ] Cart clears after successful checkout.
- [ ] Failed payment leaves inventory unchanged.
- [ ] Failed payment leaves cart unchanged.
- [ ] Empty checkout is rejected.
- [ ] Price manipulation is rejected or ignored.
- [ ] Duplicate checkout requests are handled safely.
- [ ] Concurrent checkout cannot oversell products.
- [ ] Historical prices remain unchanged.

## Completion Criteria

Customers can place a complete simulated order through
a secure and transactional checkout workflow.

---

# PHASE 8 — Customer and Admin Order Management

## Objective

Implement the complete order lifecycle for customers
and administrators.

## Backend Tasks

- [ ] Implement customer order history.
- [ ] Implement customer order details.
- [ ] Implement customer order cancellation.
- [ ] Implement administrator order listing.
- [ ] Implement administrator order details.
- [ ] Implement administrator order status updates.
- [ ] Implement order status filtering.
- [ ] Implement order pagination.
- [ ] Validate order state transitions.
- [ ] Enforce order ownership.
- [ ] Implement transactional order cancellation.
- [ ] Restore inventory during cancellation.
- [ ] Prevent duplicate inventory restoration.
- [ ] Update simulated refund status.
- [ ] Record safe order management logs.

## Frontend Tasks

### Customer Interface

- [ ] Create customer order history page.
- [ ] Complete customer order details page.
- [ ] Display order number.
- [ ] Display order creation date.
- [ ] Display purchased products.
- [ ] Display order total.
- [ ] Display payment status.
- [ ] Display order status.
- [ ] Create order tracking indicator.
- [ ] Implement order cancellation button.
- [ ] Implement cancellation confirmation dialog.

### Administrator Interface

- [ ] Create administrator order listing page.
- [ ] Create administrator order details page.
- [ ] Create order status update controls.
- [ ] Display customer shipping information.
- [ ] Display purchased product information.
- [ ] Implement order status filtering.
- [ ] Implement pagination.
- [ ] Implement success and error messages.

## Frontend Routes

- /orders
- /orders/[id]
- /admin/orders
- /admin/orders/[id]

## API Endpoints

| Method | Endpoint |
|---|---|
| GET | /api/v1/orders |
| GET | /api/v1/orders/:orderId |
| PATCH | /api/v1/orders/:orderId/cancel |
| GET | /api/v1/admin/orders |
| GET | /api/v1/admin/orders/:id |
| PATCH | /api/v1/admin/orders/:id/status |

## Order Statuses

- PENDING
- CONFIRMED
- PROCESSING
- SHIPPED
- DELIVERED
- CANCELLED

## Allowed Status Transitions

PENDING -> CONFIRMED

PENDING -> CANCELLED

CONFIRMED -> PROCESSING

CONFIRMED -> CANCELLED

PROCESSING -> SHIPPED

SHIPPED -> DELIVERED

DELIVERED and CANCELLED are terminal states.

## Cancellation Rules

- Customers can cancel their own eligible orders only.
- Only PENDING and CONFIRMED orders can be cancelled.
- Inventory must be restored exactly once.
- Previously PAID simulated payments become REFUNDED.
- Cancellation must execute inside a database transaction.

## Verification

- [ ] Customers can view order history.
- [ ] Customers can view order details.
- [ ] Customers can track order status.
- [ ] Administrators can view all orders.
- [ ] Administrators can update order status.
- [ ] Invalid status transitions are rejected.
- [ ] Eligible orders can be cancelled.
- [ ] Cancelled orders restore inventory.
- [ ] Repeated cancellation does not restore stock twice.
- [ ] Customers cannot access another customer's orders.

## Completion Criteria

The complete order lifecycle works for both customers
and administrators.

---

# PHASE 9 — Admin Dashboard, Customer Management and Profile

## Objective

Complete administrator dashboard functionality,
customer listing, profile management and application polish.

## Backend Tasks

- [ ] Implement administrator dashboard API.
- [ ] Calculate total active products.
- [ ] Calculate total customers.
- [ ] Calculate total orders.
- [ ] Calculate pending orders.
- [ ] Calculate delivered orders.
- [ ] Calculate cancelled orders.
- [ ] Calculate low-stock products.
- [ ] Calculate total simulated sales.
- [ ] Exclude cancelled, failed and refunded orders from sales.
- [ ] Implement administrator customer listing.
- [ ] Implement customer pagination.
- [ ] Implement profile retrieval.
- [ ] Implement profile update.
- [ ] Validate allowed profile fields.
- [ ] Integrate password change functionality.
- [ ] Prevent sensitive information exposure.

## Frontend Tasks

### Administrator Dashboard

- [ ] Create administrator dashboard layout.
- [ ] Create administrator sidebar.
- [ ] Create dashboard statistic cards.
- [ ] Display total products.
- [ ] Display total customers.
- [ ] Display total orders.
- [ ] Display pending orders.
- [ ] Display delivered orders.
- [ ] Display cancelled orders.
- [ ] Display low-stock products.
- [ ] Display simulated sales.
- [ ] Integrate dashboard API.

### Customer Management

- [ ] Create administrator customer listing page.
- [ ] Create customer table.
- [ ] Implement customer pagination.
- [ ] Display only necessary customer information.

### Profile Management

- [ ] Create customer profile page.
- [ ] Display customer information.
- [ ] Implement name update.
- [ ] Implement phone number update.
- [ ] Implement password change form.
- [ ] Integrate profile APIs.
- [ ] Implement form validation.
- [ ] Implement success and error messages.

### Application Polish

- [ ] Complete navigation links.
- [ ] Complete administrator sidebar.
- [ ] Improve responsive layouts.
- [ ] Standardize buttons and forms.
- [ ] Standardize loading states.
- [ ] Standardize error states.
- [ ] Standardize empty states.
- [ ] Improve accessibility.
- [ ] Verify consistent typography.
- [ ] Remove unused components.
- [ ] Remove temporary mock data.

## Frontend Routes

- /admin
- /admin/customers
- /profile

## API Endpoints

| Method | Endpoint |
|---|---|
| GET | /api/v1/admin/dashboard |
| GET | /api/v1/admin/customers |
| GET | /api/v1/profile |
| PATCH | /api/v1/profile |
| PATCH | /api/v1/auth/password |

## Verification

- [ ] Dashboard statistics match database records.
- [ ] Simulated sales calculations are accurate.
- [ ] Administrator can view customer listing.
- [ ] Password hashes are never exposed.
- [ ] Customers can update their profiles.
- [ ] Customers can change passwords.
- [ ] Incorrect current passwords are rejected.
- [ ] All navigation links work.
- [ ] Mobile and desktop layouts work.
- [ ] All frontend features use real backend APIs.

## Completion Criteria

All MVP functional requirements are implemented and
integrated across frontend and backend.

---

# PHASE 10 — Testing, Security Review and Release Verification

## Objective

Verify the complete application, identify and resolve bugs,
review security requirements and prepare the application
for deployment.

Do not introduce unrelated new features during this phase.

## Backend Testing

### Authentication

- [ ] Test valid registration.
- [ ] Test duplicate registration.
- [ ] Test invalid credentials.
- [ ] Test valid JWT.
- [ ] Test expired JWT.
- [ ] Test modified JWT.
- [ ] Test administrator authorization.
- [ ] Test customer privilege escalation attempts.

### Category and Product Management

- [ ] Test category CRUD.
- [ ] Test product CRUD.
- [ ] Test product archiving.
- [ ] Test invalid product prices.
- [ ] Test negative stock.
- [ ] Test image uploads.
- [ ] Test unsupported image formats.
- [ ] Test oversized image uploads.
- [ ] Test product search.
- [ ] Test filtering.
- [ ] Test sorting.
- [ ] Test pagination.

### Cart

- [ ] Test add-to-cart.
- [ ] Test duplicate product addition.
- [ ] Test quantity updates.
- [ ] Test item removal.
- [ ] Test cart clearing.
- [ ] Test cart persistence.
- [ ] Test invalid quantities.
- [ ] Test unauthorized cart access.

### Checkout and Orders

- [ ] Test successful checkout.
- [ ] Test failed simulated payment.
- [ ] Test empty cart checkout.
- [ ] Test insufficient stock.
- [ ] Test client price manipulation.
- [ ] Test transaction rollback.
- [ ] Test duplicate checkout prevention.
- [ ] Test concurrent checkout requests.
- [ ] Test inventory consistency.
- [ ] Test order history.
- [ ] Test order status transitions.
- [ ] Test order cancellation.
- [ ] Test repeated cancellation.
- [ ] Test unauthorized order access.

### Dashboard and Profile

- [ ] Test dashboard statistics.
- [ ] Test simulated sales calculation.
- [ ] Test customer listing authorization.
- [ ] Test profile updates.
- [ ] Test password change.

## Frontend Testing

- [ ] Verify home page.
- [ ] Verify registration page.
- [ ] Verify login page.
- [ ] Verify product catalogue.
- [ ] Verify product details.
- [ ] Verify product search.
- [ ] Verify shopping cart.
- [ ] Verify checkout.
- [ ] Verify order confirmation.
- [ ] Verify order history.
- [ ] Verify order tracking.
- [ ] Verify customer profile.
- [ ] Verify administrator dashboard.
- [ ] Verify category management.
- [ ] Verify product management.
- [ ] Verify order management.
- [ ] Verify customer listing.
- [ ] Verify mobile responsiveness.
- [ ] Verify tablet responsiveness.
- [ ] Verify desktop responsiveness.
- [ ] Verify keyboard navigation.
- [ ] Verify loading states.
- [ ] Verify empty states.
- [ ] Verify error states.
- [ ] Verify network failure handling.
- [ ] Verify expired authentication handling.

## End-to-End Testing

### Customer Workflow

- [ ] Register a customer account.
- [ ] Log in.
- [ ] Browse products.
- [ ] Search and filter products.
- [ ] View product details.
- [ ] Add products to cart.
- [ ] Update product quantities.
- [ ] Complete checkout.
- [ ] View order confirmation.
- [ ] View order history.
- [ ] Track order status.
- [ ] Log out.

### Administrator Workflow

- [ ] Log in as administrator.
- [ ] Create category.
- [ ] Create product.
- [ ] Upload product images.
- [ ] Update product information.
- [ ] Update product stock.
- [ ] View customer order.
- [ ] Update order status.
- [ ] Verify dashboard statistics.
- [ ] View registered customers.
- [ ] Log out.

### Cancellation Workflow

- [ ] Create a separate eligible order.
- [ ] Cancel the order.
- [ ] Verify order status.
- [ ] Verify simulated refund status.
- [ ] Verify inventory restoration.
- [ ] Verify repeated cancellation is handled safely.

## Security Review

- [ ] Execute SECURITY.md checklist.
- [ ] Verify password hashing.
- [ ] Verify JWT security.
- [ ] Verify backend authorization.
- [ ] Verify resource ownership.
- [ ] Verify input validation.
- [ ] Verify SQL injection protection.
- [ ] Verify XSS protection.
- [ ] Verify rate limiting.
- [ ] Verify CORS configuration.
- [ ] Verify security headers.
- [ ] Verify file upload restrictions.
- [ ] Verify environment variable protection.
- [ ] Verify Git does not contain secrets.
- [ ] Verify production error responses.
- [ ] Verify sensitive data is not logged.
- [ ] Review dependency vulnerabilities.
- [ ] Resolve critical and high-risk security issues.

## Code Quality Review

- [ ] Review frontend components.
- [ ] Review backend controllers.
- [ ] Review backend services.
- [ ] Review middleware.
- [ ] Review database queries.
- [ ] Review database transactions.
- [ ] Remove unused imports.
- [ ] Remove unused dependencies.
- [ ] Remove unnecessary console logs.
- [ ] Remove duplicate code.
- [ ] Verify consistent naming conventions.
- [ ] Verify compliance with RULES.md.

## Build Verification

- [ ] Run backend tests.
- [ ] Run frontend lint checks.
- [ ] Run frontend tests where configured.
- [ ] Run frontend production build.
- [ ] Run npm audit in frontend.
- [ ] Run npm audit in backend.
- [ ] Review dependency audit findings.
- [ ] Verify reproducible dependency installation.
- [ ] Fix identified build errors.
- [ ] Rerun affected tests after fixes.

## Deployment Preparation

### Render Backend

- [ ] Configure backend service.
- [ ] Configure backend root directory.
- [ ] Configure build command.
- [ ] Configure start command.
- [ ] Configure production environment variables.
- [ ] Prepare production database migrations.
- [ ] Configure health-check endpoint.
- [ ] Verify production CORS configuration.

### Vercel Frontend

- [ ] Configure frontend project.
- [ ] Configure frontend root directory.
- [ ] Configure production API URL.
- [ ] Configure build command.
- [ ] Verify Cloudinary image configuration.

### Deployment Verification

Execute deployment only after explicit approval.

- [ ] Deploy backend to Render.
- [ ] Deploy frontend to Vercel.
- [ ] Verify production HTTPS.
- [ ] Verify backend health endpoint.
- [ ] Verify frontend-backend communication.
- [ ] Verify production authentication.
- [ ] Verify product image uploads.
- [ ] Verify production checkout.
- [ ] Verify complete deployed customer workflow.
- [ ] Verify complete deployed administrator workflow.

## Documentation

- [ ] Update README.md.
- [ ] Update PRD.md checklist.
- [ ] Update PLAN.md checklist.
- [ ] Document installation commands.
- [ ] Document environment variables.
- [ ] Document database setup.
- [ ] Document testing commands.
- [ ] Document deployment instructions.
- [ ] Document known limitations.
- [ ] Add verified deployment links.

## Completion Criteria

- All critical workflows pass.
- Frontend production build succeeds.
- Backend tests pass.
- No unresolved critical or high-risk vulnerabilities remain.
- All completed features are verified.
- Documentation matches the actual implementation.
- Deployment status is accurately documented.

---

# 4. Project Progress Tracker

| Phase | Feature | Status |
|---|---|---|
| Phase 1 | Project Initialization | Pending |
| Phase 2 | Database and Authentication | Pending |
| Phase 3 | Category Management | Pending |
| Phase 4 | Product, Inventory and Images | Pending |
| Phase 5 | Customer Storefront | Pending |
| Phase 6 | Shopping Cart | Pending |
| Phase 7 | Checkout and Order Creation | Pending |
| Phase 8 | Order Management | Pending |
| Phase 9 | Dashboard and Profile | Pending |
| Phase 10 | Testing and Release Verification | Pending |

## Allowed Status Values

- Pending
- In Progress
- Blocked
- Verified

---

# 5. Phase Completion Report

After completing every phase, provide the following report:

## Phase Information

Phase:
Feature:
Status:

## Completed Tasks

- Task 1
- Task 2
- Task 3

## Backend Changes

Describe implemented backend functionality.

## Frontend Changes

Describe implemented frontend functionality.

## Database Changes

Describe database schema or migration changes.

## Files Created

List all newly created files.

## Files Modified

List all modified files.

## Verification Commands

List the actual commands executed.

## Verification Results

Record actual test results.

## Security Review

Describe completed security checks.

## Known Issues

Describe unresolved issues or limitations.

## Next Phase

Identify the next implementation phase.

Wait for human approval before continuing.

---

# 6. Mandatory Agent Instructions

- Follow the approved technology stack.
- Follow PRD.md requirements.
- Follow RULES.md development standards.
- Follow SECURITY.md security requirements.
- Follow PLAN.md implementation order.
- Implement only the currently approved phase.
- Complete backend and frontend together.
- Never leave completed features using mock API responses.
- Never introduce unnecessary dependencies.
- Never hardcode credentials.
- Never bypass security requirements.
- Never modify unrelated functionality.
- Never execute destructive commands without approval.
- Never fabricate test results.
- Never mark incomplete tasks as completed.
- Report blockers immediately.
- Update documentation after verified implementation.
- Create Git checkpoints only when authorized.
- Stop after completing the current phase.

---

# 7. Final Definition of Done

The application is complete when:

- [ ] All 10 phases are verified.
- [ ] All MVP requirements are implemented.
- [ ] Frontend and backend are fully integrated.
- [ ] Database operations work correctly.
- [ ] Authentication and authorization are secure.
- [ ] Product management works.
- [ ] Shopping cart works.
- [ ] Checkout works.
- [ ] Order management works.
- [ ] Administrator dashboard works.
- [ ] Customer profile works.
- [ ] Security requirements are satisfied.
- [ ] Critical tests pass.
- [ ] Production build succeeds.
- [ ] Documentation is complete.
- [ ] Deployment is verified when authorized.

Prioritize simplicity, correctness, security and
maintainability throughout development.

A working and verified application is more important
than unnecessary architectural complexity.

---

End of PLAN.md
