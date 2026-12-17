
# PRD.md — E-Commerce Platform

## 1. Project Overview

### Project Name
E-Commerce Platform

### Description
A modern, responsive, full-stack e-commerce application that allows
customers to browse products, search and filter products, manage
their shopping cart, place orders, and track order status.

Administrators can manage products, categories, inventory,
customers, and orders through a dedicated admin dashboard.

The application should follow a simple, modular, maintainable
monolithic architecture with separate frontend and backend services.

---

## 2. Problem Statement

Customers need a convenient online shopping platform where they
can discover products, compare prices, manage their shopping cart,
and place orders.

Store administrators need a centralized platform to manage
products, inventory, and customer orders efficiently.

The application should provide a secure, responsive, and
user-friendly shopping experience for both customers and administrators.

---

## 3. Project Objectives

- Build a fully functional e-commerce application.
- Provide a seamless customer shopping experience.
- Implement secure authentication and authorization.
- Enable administrators to manage products and inventory.
- Maintain accurate stock and order information.
- Provide responsive interfaces across devices.
- Deploy the frontend and backend independently.
- Maintain clean and reusable code.
- Avoid unnecessary complexity and overengineering.

---

## 4. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js |
| Styling | Tailwind CSS |
| Backend | Node.js |
| Backend Framework | Express.js |
| Database | Neon PostgreSQL |
| ORM | Prisma |
| Authentication | JWT |
| Password Hashing | bcrypt |
| Image Storage | Cloudinary |
| Frontend Deployment | Vercel |
| Backend Deployment | Render |
| Version Control | Git and GitHub |
| API Architecture | REST API |

### Technical Constraints

- Use the approved technology stack.
- Do not introduce additional frameworks without approval.
- Use a monolithic backend architecture.
- Maintain separate frontend and backend directories.
- Use environment variables for sensitive credentials.
- Prioritize working features over unnecessary abstractions.
- Do not introduce Redis, Docker, microservices, or message queues
  unless explicitly required.

---

## 5. User Roles

### 5.1 Guest

A guest is an unauthenticated visitor.

Permissions:

- View home page.
- Browse products.
- Search products.
- Filter and sort products.
- View product details.
- Register an account.
- Log in.

Restrictions:

- Cannot place orders.
- Cannot access customer order history.
- Cannot access admin functionality.

### 5.2 Customer

An authenticated customer.

Permissions:

- Access all guest features.
- Manage personal profile.
- Add products to cart.
- Update cart quantities.
- Remove products from cart.
- Enter shipping information.
- Place orders.
- View order history.
- View order details.
- Track order status.
- Cancel eligible orders.

### 5.3 Administrator

An authenticated administrator.

Permissions:

- Access admin dashboard.
- Create, update, and archive products.
- Manage product categories.
- Upload product images.
- Manage product inventory.
- View registered customers.
- View all orders.
- Update order status.
- View dashboard statistics.

Restrictions:

- Cannot view customer passwords.
- Cannot expose sensitive customer information.
- Cannot modify historical order prices.

---

## 6. MVP Scope

### Customer Features

- User registration.
- User login and logout.
- Product catalogue.
- Product details.
- Product search.
- Category filtering.
- Product sorting.
- Shopping cart.
- Checkout.
- Simulated payment.
- Order confirmation.
- Order history.
- Order tracking.
- Profile management.

### Administrator Features

- Admin authentication.
- Dashboard statistics.
- Product management.
- Category management.
- Image uploads.
- Inventory management.
- Order management.
- Customer listing.

### Out of Scope

The following features are not required for the MVP:

- Real payment gateway integration.
- AI product recommendations.
- Semantic search.
- Product reviews and ratings.
- Wishlist.
- Coupon and discount engine.
- Multi-vendor marketplace.
- Real-time delivery tracking.
- Email and SMS notifications.
- Advanced analytics.
- Social authentication.
- Microservices architecture.

These features may be considered in future versions.

---

## 7. Functional Requirements

### FR-01: User Registration

The system must allow users to create an account.

Required fields:

- Full name.
- Email address.
- Password.
- Confirm password.

Business rules:

- Email addresses must be unique.
- Email addresses must be normalized.
- Password must contain at least 8 characters.
- Password and confirm password must match.
- Password must be hashed using bcrypt.
- New accounts must receive the CUSTOMER role.
- Users must not assign themselves the ADMIN role.

Acceptance criteria:

- Valid registration creates a customer account.
- Duplicate email registration is rejected.
- Invalid inputs return appropriate error messages.
- Passwords are never stored in plain text.
- Password hashes are never returned in API responses.

### FR-02: Authentication

The system must allow registered users to log in.

Requirements:

- Authenticate using email and password.
- Verify passwords using bcrypt.
- Generate a signed JWT access token.
- Validate JWT on protected backend routes.
- Reject expired or invalid tokens.
- Support logout.
- Redirect users based on their role.

Acceptance criteria:

- Valid credentials allow login.
- Invalid credentials return a generic authentication error.
- Protected endpoints reject unauthenticated requests.
- Customer accounts cannot access admin endpoints.
- Logout clears the client's authentication state.

### FR-03: Product Catalogue

The system must display available products.

Each product card should contain:

- Product image.
- Product name.
- Category.
- Price.
- Stock availability.
- View details action.

Requirements:

- Display active products only.
- Support pagination.
- Provide loading and empty states.
- Provide responsive product grids.
- Display out-of-stock products appropriately.

### FR-04: Product Search and Filtering

Customers must be able to discover products.

Requirements:

- Search by product name.
- Search by product description.
- Filter by category.
- Filter by minimum and maximum price.
- Filter by stock availability.
- Sort by price ascending.
- Sort by price descending.
- Sort by newest products.
- Reset applied filters.

Acceptance criteria:

- Search results match the search query.
- Multiple filters work together.
- Invalid filter values are rejected.
- Empty search results display a meaningful message.
- Search and filtering are handled by the backend.

### FR-05: Product Details

Each product must have a dedicated details page.

Display:

- Product name.
- Product images.
- Description.
- Category.
- Price.
- Available stock.
- Quantity selector.
- Add to cart button.

Business rules:

- Quantity must be greater than zero.
- Quantity must not exceed available stock.
- Out-of-stock products cannot be added to cart.
- Archived products cannot be purchased.

### FR-06: Shopping Cart

Authenticated customers must be able to manage their cart.

Requirements:

- Add products to cart.
- Increase product quantity.
- Decrease product quantity.
- Remove products.
- Clear cart.
- Display subtotal.
- Display total quantity.
- Persist cart information in the database.

Business rules:

- A customer has one active cart.
- A product must appear only once per cart.
- Adding an existing product increases its quantity.
- Quantity must be a positive integer.
- Quantity must not exceed available stock.
- Adding to cart does not reserve inventory.
- Cart prices must be calculated using current database prices.

Acceptance criteria:

- Adding a product updates the cart.
- Updating quantity recalculates the total.
- Removing a product updates the cart.
- Cart data persists after refreshing the page.
- Customers cannot access another customer's cart.

### FR-07: Checkout

Customers must be able to convert their cart into an order.

Required shipping information:

- Full name.
- Phone number.
- Address line 1.
- Address line 2 (optional).
- City.
- State.
- Postal code.
- Country.

Checkout requirements:

- Display order summary.
- Display current product prices.
- Display total amount.
- Validate shipping information.
- Revalidate product availability.
- Revalidate product quantities.
- Support simulated payment.
- Create an order after successful validation.
- Clear cart after successful order creation.

Business rules:

- Empty carts cannot be checked out.
- Prices must be calculated on the server.
- Client-provided totals must not be trusted.
- Inventory updates and order creation must be atomic.
- Failed checkout must not reduce inventory.
- Repeated checkout requests must not create duplicate orders.

### FR-08: Simulated Payment

The MVP must support a simulated payment workflow.

Requirements:

- Display a clearly labeled demo payment option.
- Support simulated success and failure.
- Store payment status in the order.
- Do not collect real card information.
- Do not claim that a real financial transaction occurred.

Payment statuses:

- PENDING
- PAID
- FAILED
- REFUNDED

A PAID status represents simulated payment only.

### FR-09: Order Management

Customers must be able to view their orders.

Requirements:

- Generate a unique order identifier.
- Store purchased product information.
- Store product price at purchase time.
- Store shipping address at purchase time.
- Display order creation date.
- Display order total.
- Display payment status.
- Display order status.

Order statuses:

- PENDING
- CONFIRMED
- PROCESSING
- SHIPPED
- DELIVERED
- CANCELLED

Allowed transitions:

PENDING -> CONFIRMED
PENDING -> CANCELLED
CONFIRMED -> PROCESSING
CONFIRMED -> CANCELLED
PROCESSING -> SHIPPED
SHIPPED -> DELIVERED

DELIVERED and CANCELLED are terminal states.

Customers can cancel only PENDING or CONFIRMED orders.

Cancellation must restore inventory exactly once.

### FR-10: Customer Profile

Customers must be able to:

- View personal information.
- Update full name.
- Update phone number.
- Change password using the current password.

Restrictions:

- Customers cannot modify their role.
- Customers cannot modify another user's profile.
- Password hashes must never be exposed.

### FR-11: Admin Dashboard

The administrator dashboard must display:

- Total active products.
- Total customers.
- Total orders.
- Pending orders.
- Delivered orders.
- Cancelled orders.
- Low-stock products.
- Total simulated sales.

Sales calculations must exclude cancelled and failed orders.

Dashboard statistics must be calculated from database records.

### FR-12: Admin Product Management

Administrators must be able to:

- Create products.
- Edit products.
- Archive products.
- View all products.
- Update product prices.
- Update product descriptions.
- Update product inventory.
- Upload product images.
- Remove product images.
- Assign product categories.

Required product fields:

- Name.
- Slug.
- Description.
- Price.
- Stock quantity.
- Category.
- Product images.
- Active status.

Business rules:

- Product price must be greater than zero.
- Stock must be a non-negative integer.
- Product slug must be unique.
- Products referenced by historical orders must not be hard deleted.
- Archived products must not appear in the public catalogue.

### FR-13: Category Management

Administrators must be able to:

- Create categories.
- Update categories.
- View categories.
- Delete unused categories.

Business rules:

- Category names and slugs must be unique.
- Categories containing products cannot be deleted
  until those products are reassigned.

### FR-14: Inventory Management

Administrators must be able to:

- View current stock.
- Update stock quantities.
- Identify low-stock products.
- Identify out-of-stock products.

Business rules:

- Inventory cannot become negative.
- Successful checkout reduces inventory.
- Eligible order cancellation restores inventory.
- Concurrent checkout requests must not oversell products.
- Low-stock threshold defaults to 5 units.

### FR-15: Cloudinary Image Management

Administrators must be able to upload product images.

Requirements:

- Upload images through an authenticated admin endpoint.
- Validate file type and file size.
- Store image URL and Cloudinary public ID.
- Support multiple images per product.
- Allow administrators to remove unused images.

Supported formats:

- JPEG
- PNG
- WebP

Maximum file size:

- 5 MB per image.

Maximum images:

- 5 images per product.

Cloudinary credentials must remain on the backend.

---

## 8. Non-Functional Requirements

### 8.1 Performance

- Paginate product and order listings.
- Avoid unnecessary database queries.
- Optimize product images.
- Avoid fetching unnecessary fields.
- Prevent unnecessary frontend re-renders.
- Provide loading indicators for network operations.

### 8.2 Security

- Use JWT-based authentication.
- Hash passwords using bcrypt.
- Validate all backend inputs.
- Enforce role-based authorization.
- Protect environment variables.
- Restrict CORS to approved frontend origins.
- Apply rate limiting to authentication endpoints.
- Never trust client-provided prices or roles.
- Use Prisma parameterized queries.
- Follow all requirements in SECURITY.md.

### 8.3 Responsiveness

The application must support:

- Mobile devices.
- Tablets.
- Laptops.
- Desktop computers.

### 8.4 Maintainability

- Use reusable components.
- Separate controllers and business logic.
- Maintain consistent naming conventions.
- Avoid duplicate code.
- Follow RULES.md.
- Document important technical decisions.

### 8.5 Reliability

- Handle API failures gracefully.
- Display meaningful error messages.
- Use database transactions for critical operations.
- Prevent duplicate order creation.
- Prevent invalid order state transitions.
- Provide a backend health-check endpoint.

### 8.6 Accessibility

- Use semantic HTML.
- Provide accessible form labels.
- Support keyboard navigation.
- Provide image alternative text.
- Maintain readable color contrast.
- Display clear validation errors.

---

## 9. System Architecture

### Architecture Type

Modular monolithic backend with a separately deployed frontend.

### Architecture Diagram

```mermaid
flowchart TD
    C[Customer] --> F
    A[Administrator] --> F

    F[Next.js Frontend - Vercel]
    F -->|HTTPS REST API| B

    B[Node.js Express Backend - Render]

    B --> M[Authentication and Authorization]
    M --> R[Routes and Controllers]
    R --> S[Business Logic Services]

    S --> P[Prisma ORM]
    P --> D[(Neon PostgreSQL)]

    S --> I[Cloudinary Image Storage]
```

### Frontend Responsibilities

- Render user interfaces.
- Manage form inputs.
- Manage client authentication state.
- Communicate with backend REST APIs.
- Display product information.
- Display cart and order information.
- Handle loading, success, and error states.
- Provide customer and admin navigation.

### Backend Responsibilities

- Authentication.
- Authorization.
- Input validation.
- Business logic.
- Product management.
- Cart management.
- Inventory management.
- Order processing.
- Database operations.
- Image uploads.
- Error handling.

### Database Responsibilities

- Store user information.
- Store products and categories.
- Store shopping carts.
- Store orders and order items.
- Maintain relationships and constraints.
- Ensure transactional consistency.

---

## 10. Project Folder Structure

```text
ecommerce/
├── PRD.md
├── RULES.md
├── SECURITY.md
├── README.md
├── .gitignore
│
├── frontend/
│   ├── app/
│   │   ├── page.js
│   │   ├── layout.js
│   │   ├── globals.css
│   │   ├── products/
│   │   │   ├── page.js
│   │   │   └── [slug]/
│   │   │       └── page.js
│   │   ├── login/
│   │   ├── register/
│   │   ├── cart/
│   │   ├── checkout/
│   │   ├── orders/
│   │   ├── profile/
│   │   └── admin/
│   │       ├── page.js
│   │       ├── products/
│   │       ├── categories/
│   │       ├── orders/
│   │       └── customers/
│   ├── components/
│   │   ├── common/
│   │   ├── layout/
│   │   ├── products/
│   │   ├── cart/
│   │   └── admin/
│   ├── context/
│   ├── hooks/
│   ├── lib/
│   │   └── api.js
│   ├── utils/
│   ├── public/
│   ├── .env.example
│   └── package.json
│
└── backend/
    ├── prisma/
    │   ├── schema.prisma
    │   ├── migrations/
    │   └── seed.js
    ├── src/
    │   ├── config/
    │   │   ├── database.js
    │   │   └── cloudinary.js
    │   ├── controllers/
    │   ├── routes/
    │   ├── services/
    │   ├── middleware/
    │   │   ├── auth.middleware.js
    │   │   ├── admin.middleware.js
    │   │   └── error.middleware.js
    │   ├── validators/
    │   ├── utils/
    │   ├── app.js
    │   └── server.js
    ├── tests/
    ├── .env.example
    └── package.json
```

---

## 11. Database Design

Database: Neon PostgreSQL

ORM: Prisma

Use UUID or CUID identifiers consistently.

Store monetary values using PostgreSQL Decimal with appropriate
precision. Do not use floating-point values for money.

Default currency: INR.

### 11.1 User

| Field | Type | Constraints |
|---|---|---|
| id | String | Primary key |
| name | String | Required |
| email | String | Unique |
| passwordHash | String | Required |
| phone | String | Optional |
| role | Enum | CUSTOMER / ADMIN |
| createdAt | DateTime | Default now |
| updatedAt | DateTime | Auto update |

### 11.2 Category

| Field | Type | Constraints |
|---|---|---|
| id | String | Primary key |
| name | String | Unique |
| slug | String | Unique |
| description | String | Optional |
| createdAt | DateTime | Default now |
| updatedAt | DateTime | Auto update |

### 11.3 Product

| Field | Type | Constraints |
|---|---|---|
| id | String | Primary key |
| name | String | Required |
| slug | String | Unique |
| description | String | Required |
| price | Decimal | Greater than zero |
| stock | Int | Non-negative |
| categoryId | String | Foreign key |
| isActive | Boolean | Default true |
| createdAt | DateTime | Default now |
| updatedAt | DateTime | Auto update |

### 11.4 ProductImage

| Field | Type | Constraints |
|---|---|---|
| id | String | Primary key |
| productId | String | Foreign key |
| imageUrl | String | Required |
| publicId | String | Unique |
| position | Int | Default zero |
| createdAt | DateTime | Default now |

### 11.5 Cart

| Field | Type | Constraints |
|---|---|---|
| id | String | Primary key |
| userId | String | Unique foreign key |
| createdAt | DateTime | Default now |
| updatedAt | DateTime | Auto update |

### 11.6 CartItem

| Field | Type | Constraints |
|---|---|---|
| id | String | Primary key |
| cartId | String | Foreign key |
| productId | String | Foreign key |
| quantity | Int | Greater than zero |
| createdAt | DateTime | Default now |
| updatedAt | DateTime | Auto update |

Unique constraint:

- cartId + productId

### 11.7 Order

| Field | Type | Constraints |
|---|---|---|
| id | String | Primary key |
| orderNumber | String | Unique |
| userId | String | Foreign key |
| subtotal | Decimal | Non-negative |
| totalAmount | Decimal | Non-negative |
| currency | String | Default INR |
| status | Enum | OrderStatus |
| paymentStatus | Enum | PaymentStatus |
| paymentMethod | String | SIMULATED |
| shippingAddress | Json | Required |
| idempotencyKey | String | Required |
| createdAt | DateTime | Default now |
| updatedAt | DateTime | Auto update |

Unique constraint:

- userId + idempotencyKey

### 11.8 OrderItem

| Field | Type | Constraints |
|---|---|---|
| id | String | Primary key |
| orderId | String | Foreign key |
| productId | String | Foreign key |
| productName | String | Purchase snapshot |
| productImage | String | Optional snapshot |
| quantity | Int | Greater than zero |
| unitPrice | Decimal | Purchase snapshot |
| totalPrice | Decimal | Required |

### Database Enums

Role:

- CUSTOMER
- ADMIN

OrderStatus:

- PENDING
- CONFIRMED
- PROCESSING
- SHIPPED
- DELIVERED
- CANCELLED

PaymentStatus:

- PENDING
- PAID
- FAILED
- REFUNDED

### Database Relationships

```mermaid
erDiagram
    USER ||--o| CART : owns
    USER ||--o{ ORDER : places
    CATEGORY ||--o{ PRODUCT : contains
    PRODUCT ||--o{ PRODUCT_IMAGE : has
    CART ||--o{ CART_ITEM : contains
    PRODUCT ||--o{ CART_ITEM : references
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : references
```

### Database Constraints

- Unique user email.
- Unique product slug.
- Unique category slug.
- One cart per customer.
- Unique product per cart.
- Unique order number.
- Unique checkout idempotency key per customer.
- Non-negative stock.
- Positive product prices and item quantities.
- Preserve historical order information.

Enforce critical numeric constraints through PostgreSQL migrations
and backend validation.

### Database Indexes

Create indexes for:

- Product categoryId.
- Product isActive.
- Product price.
- Product createdAt.
- Order userId.
- Order status.
- Order createdAt.
- OrderItem orderId.
- CartItem productId.

Avoid redundant indexes already created by unique constraints.

---

## 12. REST API Design

Base URL:

```text
/api/v1
```

All protected endpoints must validate the JWT.

All administrator endpoints must additionally validate the ADMIN role.

### 12.1 Authentication APIs

| Method | Endpoint | Access |
|---|---|---|
| POST | /auth/register | Public |
| POST | /auth/login | Public |
| GET | /auth/me | Authenticated |
| PATCH | /auth/password | Authenticated |

Logout clears the in-memory client token.

### 12.2 Product APIs

| Method | Endpoint | Access |
|---|---|---|
| GET | /products | Public |
| GET | /products/:slug | Public |

Supported query parameters:

```text
GET /api/v1/products?
search=shirt
&category=clothing
&minPrice=100
&maxPrice=2000
&inStock=true
&sort=price_asc
&page=1
&limit=12
```

Pagination:

- Default page: 1.
- Default limit: 12.
- Maximum limit: 50.

### 12.3 Category APIs

| Method | Endpoint | Access |
|---|---|---|
| GET | /categories | Public |

### 12.4 Cart APIs

| Method | Endpoint | Access |
|---|---|---|
| GET | /cart | Customer |
| POST | /cart/items | Customer |
| PATCH | /cart/items/:itemId | Customer |
| DELETE | /cart/items/:itemId | Customer |
| DELETE | /cart | Customer |

Add product request:

```json
{
  "productId": "product-id",
  "quantity": 2
}
```

Update quantity request:

```json
{
  "quantity": 3
}
```

### 12.5 Order APIs

| Method | Endpoint | Access |
|---|---|---|
| POST | /orders/checkout | Customer |
| GET | /orders | Customer |
| GET | /orders/:orderId | Customer |
| PATCH | /orders/:orderId/cancel | Customer |

Checkout request:

```json
{
  "shippingAddress": {
    "fullName": "Customer Name",
    "phone": "9876543210",
    "addressLine1": "123 Main Street",
    "addressLine2": "",
    "city": "Coimbatore",
    "state": "Tamil Nadu",
    "postalCode": "641001",
    "country": "India"
  },
  "paymentMethod": "SIMULATED",
  "paymentOutcome": "SUCCESS"
}
```

Required checkout header:

```text
Idempotency-Key: unique-client-generated-key
```

The frontend must not send trusted product prices or order totals.

### 12.6 Profile APIs

| Method | Endpoint | Access |
|---|---|---|
| GET | /profile | Authenticated |
| PATCH | /profile | Authenticated |

### 12.7 Admin Product APIs

| Method | Endpoint | Access |
|---|---|---|
| GET | /admin/products | Admin |
| GET | /admin/products/:id | Admin |
| POST | /admin/products | Admin |
| PATCH | /admin/products/:id | Admin |
| DELETE | /admin/products/:id | Admin |
| PATCH | /admin/products/:id/stock | Admin |

DELETE archives the product instead of hard deleting it.

### 12.8 Admin Category APIs

| Method | Endpoint | Access |
|---|---|---|
| GET | /admin/categories | Admin |
| POST | /admin/categories | Admin |
| PATCH | /admin/categories/:id | Admin |
| DELETE | /admin/categories/:id | Admin |

### 12.9 Admin Image APIs

| Method | Endpoint | Access |
|---|---|---|
| POST | /admin/products/:id/images | Admin |
| DELETE | /admin/products/:id/images/:imageId | Admin |

Use multipart/form-data for image uploads.

### 12.10 Admin Order APIs

| Method | Endpoint | Access |
|---|---|---|
| GET | /admin/orders | Admin |
| GET | /admin/orders/:id | Admin |
| PATCH | /admin/orders/:id/status | Admin |

Update order status request:

```json
{
  "status": "SHIPPED"
}
```

### 12.11 Admin Dashboard APIs

| Method | Endpoint | Access |
|---|---|---|
| GET | /admin/dashboard | Admin |
| GET | /admin/customers | Admin |

### 12.12 Health Check

| Method | Endpoint | Access |
|---|---|---|
| GET | /health | Public |

---

## 13. API Response Standards

### Success Response

```json
{
  "success": true,
  "message": "Operation completed successfully",
  "data": {}
}
```

### Error Response

```json
{
  "success": false,
  "message": "Unable to complete the operation",
  "code": "VALIDATION_ERROR",
  "errors": []
}
```

### Paginated Response

```json
{
  "success": true,
  "data": [],
  "pagination": {
    "page": 1,
    "limit": 12,
    "total": 100,
    "totalPages": 9
  }
}
```

### HTTP Status Codes

| Code | Meaning |
|---|---|
| 200 | Success |
| 201 | Resource created |
| 400 | Invalid request |
| 401 | Authentication required |
| 403 | Permission denied |
| 404 | Resource not found |
| 409 | Resource or state conflict |
| 413 | File too large |
| 415 | Unsupported media type |
| 429 | Too many requests |
| 500 | Internal server error |
| 503 | Service unavailable |

Never expose internal stack traces in production responses.

---

## 14. Frontend Pages

### Public Pages

| Route | Purpose |
|---|---|
| / | Home page |
| /products | Product catalogue |
| /products/[slug] | Product details |
| /login | Login |
| /register | Registration |

### Customer Pages

| Route | Purpose |
|---|---|
| /cart | Shopping cart |
| /checkout | Checkout |
| /orders | Order history |
| /orders/[id] | Order details |
| /profile | Customer profile |

### Administrator Pages

| Route | Purpose |
|---|---|
| /admin | Dashboard |
| /admin/products | Product management |
| /admin/products/create | Create product |
| /admin/products/[id]/edit | Edit product |
| /admin/categories | Category management |
| /admin/orders | Order management |
| /admin/orders/[id] | Order details |
| /admin/customers | Customer listing |

---

## 15. UI/UX Requirements

### Design Direction

- Modern and minimal e-commerce design.
- Clean typography.
- Consistent spacing.
- Neutral background colors.
- Consistent primary accent color.
- Responsive layouts.
- Clear call-to-action buttons.
- Avoid excessive animations.
- Use Tailwind CSS for styling.

### Home Page

Sections:

- Navigation bar.
- Hero section.
- Featured categories.
- Featured products.
- Latest products.
- Footer.

### Navigation Bar

Components:

- Brand logo.
- Home link.
- Products link.
- Search input.
- Cart icon with item count.
- Login or profile action.
- Mobile navigation menu.

### Product Catalogue

Components:

- Search bar.
- Category filters.
- Price range filters.
- Sorting controls.
- Product grid.
- Pagination.
- Empty state.
- Loading state.

### Product Details

Components:

- Product image gallery.
- Product name.
- Description.
- Price.
- Stock indicator.
- Quantity selector.
- Add to cart button.

### Shopping Cart

Components:

- Product image.
- Product name.
- Unit price.
- Quantity controls.
- Remove action.
- Order summary.
- Checkout button.

### Checkout

Components:

- Shipping address form.
- Order summary.
- Simulated payment option.
- Place order button.
- Validation messages.

### Admin Dashboard

Components:

- Sidebar navigation.
- Dashboard statistic cards.
- Product management table.
- Order management table.
- Inventory indicators.
- Confirmation dialogs.
- Forms and validation messages.

### Required UI States

Every data-driven page must support:

- Loading state.
- Success state.
- Empty state.
- Error state.

Forms must disable submission while a request is in progress.

---

## 16. User Workflows

### 16.1 Customer Shopping Flow

```mermaid
flowchart TD
    A[Visit Home Page] --> B[Browse Products]
    B --> C[Search or Filter]
    C --> D[View Product Details]
    D --> E{Authenticated?}
    E -->|No| F[Login or Register]
    F --> D
    E -->|Yes| G[Add to Cart]
    G --> H[Review Cart]
    H --> I[Checkout]
    I --> J[Enter Shipping Address]
    J --> K[Simulated Payment]
    K --> L{Successful?}
    L -->|No| I
    L -->|Yes| M[Create Order]
    M --> N[Order Confirmation]
    N --> O[Track Order]
```

### 16.2 Administrator Flow

```mermaid
flowchart TD
    A[Admin Login] --> B[Dashboard]
    B --> C[Manage Products]
    B --> D[Manage Categories]
    B --> E[Manage Inventory]
    B --> F[Manage Orders]
    B --> G[View Customers]

    C --> H[Create or Update Product]
    H --> I[Upload Product Images]
    I --> J[Save Product]

    F --> K[View Order Details]
    K --> L[Update Order Status]
```

### 16.3 Authentication Flow

```mermaid
sequenceDiagram
    participant U as Customer
    participant F as Frontend
    participant B as Backend
    participant D as Database

    U->>F: Enter email and password
    F->>B: POST /auth/login
    B->>D: Find user by email
    D-->>B: User record
    B->>B: Verify bcrypt password
    B->>B: Generate JWT
    B-->>F: Access token and user
    F->>F: Store token in memory
    F-->>U: Redirect to application
```

### 16.4 Checkout Flow

```mermaid
flowchart TD
    A[Checkout Request] --> B[Authenticate Customer]
    B --> C[Validate Shipping Address]
    C --> D[Check Idempotency Key]
    D --> E[Load Cart]
    E --> F[Validate Products and Prices]
    F --> G{Simulated Payment Successful?}
    G -->|No| H[Return Payment Failure]
    G -->|Yes| I[Start Database Transaction]
    I --> J[Revalidate and Decrement Stock]
    J --> K[Create Order and Order Items]
    K --> L[Clear Cart]
    L --> M[Commit Transaction]
    M --> N[Return Order Confirmation]
```

---

## 17. Business Logic Requirements

### 17.1 Pricing

- Product prices are stored in the database.
- The backend is the source of truth for prices.
- Cart totals are calculated dynamically.
- Order prices are stored as historical snapshots.
- Updating product prices must not affect existing orders.
- Use decimal arithmetic for all monetary calculations.
- Shipping charges and taxes are zero for this demo MVP.

### 17.2 Inventory

- Stock cannot become negative.
- Adding to cart does not reserve stock.
- Stock must be checked again during checkout.
- Use conditional stock updates inside a database transaction.
- Roll back the entire checkout if any product lacks stock.
- Restore stock exactly once during eligible cancellation.

### 17.3 Order Creation

Order creation must execute inside a Prisma transaction.

Transaction responsibilities:

1. Check for an existing order with the idempotency key.
2. Load the authenticated customer's cart.
3. Validate cart contents.
4. Validate product availability.
5. Calculate current prices.
6. Conditionally decrement inventory.
7. Create order.
8. Create order items.
9. Clear cart.
10. Commit transaction.

If any operation fails, roll back all database changes.

Handle concurrent requests and unique constraint conflicts safely.

### 17.4 Order Cancellation

- Customers may cancel PENDING or CONFIRMED orders.
- Administrators must follow allowed status transitions.
- Restore inventory inside the cancellation transaction.
- Update simulated payment status to REFUNDED if previously PAID.
- Repeated cancellation must not restore stock again.

### 17.5 Product Archiving

- Archived products must not appear in public listings.
- Existing order history must remain available.
- Archived products cannot be purchased.
- Archived cart items must be reported during checkout.

---

## 18. Authentication and Authorization

### Authentication Strategy

- Use signed JWT access tokens.
- Default token lifetime: 60 minutes.
- Store only necessary claims in the token.
- Validate signature, expiration, issuer, and audience.
- Restrict the accepted signing algorithm.
- Use a strong secret stored in backend environment variables.

JWT payload:

```json
{
  "sub": "user-id",
  "role": "CUSTOMER",
  "iat": 0,
  "exp": 0
}
```

### Token Handling

- Return the access token after successful login.
- Keep the token in frontend memory.
- Send it using the Authorization header.

```text
Authorization: Bearer <access-token>
```

- Do not store JWTs in localStorage.
- Clear the token on logout.
- Redirect to login when authentication expires.
- Reauthentication after page reload is acceptable for the MVP.
- Refresh tokens and server-side revocation are outside MVP scope.

### Authorization

Backend middleware must:

1. Extract the access token.
2. Validate the token.
3. Load the authenticated user.
4. Confirm the user's current role.
5. Enforce resource ownership.
6. Reject unauthorized requests.

Frontend route protection is for user experience only.

All actual authorization must be enforced on the backend.

---

## 19. Environment Variables

### Backend .env.example

```env
NODE_ENV=development
PORT=5000

DATABASE_URL=
DIRECT_URL=

JWT_SECRET=
JWT_EXPIRES_IN=1h
JWT_ISSUER=ecommerce-api
JWT_AUDIENCE=ecommerce-frontend

CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

FRONTEND_URL=http://localhost:3000

ADMIN_EMAIL=
ADMIN_PASSWORD=
```

Use the appropriate pooled Neon connection for runtime queries.

Use a direct connection for migrations when required by the
selected Prisma version and configuration.

Admin credentials are for the controlled seed process only.

### Frontend .env.example

```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api/v1
```

### Environment Rules

- Never commit actual .env files.
- Commit .env.example files only.
- Never expose database credentials to the frontend.
- Never expose JWT secrets to the frontend.
- Never expose Cloudinary secrets to the frontend.
- Configure production credentials through Vercel and Render.

---

## 20. Error Handling

Implement centralized backend error handling.

Handle:

- Invalid request data.
- Invalid authentication credentials.
- Expired JWT.
- Missing resources.
- Duplicate email.
- Duplicate product slug.
- Insufficient inventory.
- Invalid order transitions.
- Unauthorized access.
- Database connection failures.
- Cloudinary upload failures.
- Unexpected server errors.

Frontend requirements:

- Display meaningful error messages.
- Preserve form data when submission fails.
- Allow users to retry failed requests.
- Do not display raw backend stack traces.
- Prevent repeated form submissions.

---

## 21. Security Requirements

Detailed security requirements are maintained in SECURITY.md.

Minimum mandatory requirements:

- bcrypt password hashing.
- Secure JWT verification.
- Backend role-based access control.
- Resource ownership verification.
- Server-side input validation.
- Prisma parameterized database operations.
- Authentication rate limiting.
- Restricted CORS configuration.
- Security response headers.
- Secure image upload validation.
- Environment variable protection.
- Server-side price calculation.
- Atomic inventory updates.
- Checkout idempotency.
- Safe order cancellation.
- HTTPS in production.
- No sensitive data in logs.

---

## 22. Testing Strategy

### 22.1 Authentication Tests

- Register with valid information.
- Register with duplicate email.
- Register with invalid email.
- Register with weak password.
- Login with valid credentials.
- Login with invalid credentials.
- Access protected route without JWT.
- Access protected route with expired JWT.
- Attempt customer access to admin routes.

### 22.2 Product Tests

- Create valid product.
- Reject negative product price.
- Reject negative stock.
- Update product.
- Archive product.
- Search products.
- Filter products.
- Sort products.
- Upload valid image.
- Reject unsupported image formats.

### 22.3 Cart Tests

- Add available product.
- Add duplicate product.
- Update quantity.
- Reject zero quantity.
- Reject quantity exceeding stock.
- Remove product.
- Clear cart.
- Reject access to another customer's cart.

### 22.4 Order Tests

- Checkout with valid cart.
- Reject empty cart checkout.
- Reject out-of-stock checkout.
- Reject archived products.
- Ignore manipulated client prices.
- Verify stock reduction.
- Verify cart clearing.
- Verify historical price snapshots.
- Verify failed payment does not change stock.
- Verify transaction rollback on failure.
- Verify duplicate checkout protection.
- Verify concurrent checkout cannot oversell stock.
- Verify cancellation restores stock exactly once.
- Reject invalid order status transitions.
- Reject access to another customer's order.

### 22.5 Frontend Tests

- Verify responsive layouts.
- Verify navigation.
- Verify registration and login forms.
- Verify product listing.
- Verify search and filtering.
- Verify cart operations.
- Verify checkout.
- Verify order history.
- Verify admin product management.
- Verify loading and error states.

### 22.6 Verification Requirements

Before marking a feature complete:

- Run relevant backend tests.
- Verify API responses.
- Verify the corresponding frontend flow.
- Review changed files.
- Check for security regressions.
- Confirm acceptance criteria are satisfied.
- Run frontend production build before deployment.

Use Node.js built-in testing tools where practical.
Additional testing dependencies require approval.

---

## 23. Implementation Plan

### Phase 1: Project Initialization

- [ ] Initialize Git repository.
- [ ] Create frontend and backend directories.
- [ ] Initialize Next.js application.
- [ ] Configure Tailwind CSS.
- [ ] Initialize Node.js backend.
- [ ] Configure Express.js.
- [ ] Configure environment variables.
- [ ] Configure .gitignore.
- [ ] Create health-check endpoint.
- [ ] Configure CORS.
- [ ] Configure centralized error handling.
- [ ] Verify frontend and backend startup.

Completion criteria:

- Frontend starts successfully.
- Backend starts successfully.
- Health endpoint returns HTTP 200.

### Phase 2: Database Setup

- [ ] Create Neon PostgreSQL database.
- [ ] Configure Prisma.
- [ ] Define database models.
- [ ] Define enums and relationships.
- [ ] Add indexes and constraints.
- [ ] Create initial migration.
- [ ] Generate Prisma client.
- [ ] Create seed script.
- [ ] Seed administrator account.
- [ ] Seed sample categories.
- [ ] Seed sample products.

Completion criteria:

- Database connection works.
- Migrations execute successfully.
- Sample records can be queried.

### Phase 3: Authentication

- [ ] Implement registration.
- [ ] Implement bcrypt password hashing.
- [ ] Implement login.
- [ ] Implement JWT generation.
- [ ] Implement authentication middleware.
- [ ] Implement admin authorization middleware.
- [ ] Implement current-user endpoint.
- [ ] Implement password change.
- [ ] Create login page.
- [ ] Create registration page.
- [ ] Configure frontend authentication context.
- [ ] Implement logout.
- [ ] Protect customer and admin pages.
- [ ] Verify authentication and authorization.

Completion criteria:

- Users can register and log in.
- Protected endpoints reject unauthorized requests.
- Customers cannot access admin endpoints.

### Phase 4: Product and Category Management

- [ ] Implement category APIs.
- [ ] Implement admin product APIs.
- [ ] Configure Cloudinary.
- [ ] Implement image uploads.
- [ ] Implement image removal.
- [ ] Implement product archiving.
- [ ] Implement inventory updates.
- [ ] Create admin category pages.
- [ ] Create admin product pages.
- [ ] Create product forms.
- [ ] Verify product management.

Completion criteria:

- Admin can manage products and categories.
- Product images upload successfully.
- Invalid product data is rejected.

### Phase 5: Storefront

- [ ] Create responsive navigation.
- [ ] Create home page.
- [ ] Implement public product APIs.
- [ ] Implement search.
- [ ] Implement category filtering.
- [ ] Implement price filtering.
- [ ] Implement sorting.
- [ ] Implement pagination.
- [ ] Create product catalogue.
- [ ] Create product details page.
- [ ] Implement loading and empty states.

Completion criteria:

- Customers can discover and view products.
- Search and filters work correctly.
- Archived products are not publicly visible.

### Phase 6: Shopping Cart

- [ ] Implement cart retrieval.
- [ ] Implement add-to-cart endpoint.
- [ ] Implement quantity update.
- [ ] Implement item removal.
- [ ] Implement clear cart.
- [ ] Implement server-side cart totals.
- [ ] Create cart page.
- [ ] Implement cart count.
- [ ] Verify stock validation.
- [ ] Verify resource ownership.

Completion criteria:

- Customers can manage their shopping cart.
- Cart totals and quantities remain accurate.

### Phase 7: Checkout and Orders

- [ ] Create checkout page.
- [ ] Implement shipping address validation.
- [ ] Implement simulated payment.
- [ ] Implement checkout idempotency.
- [ ] Implement transactional order creation.
- [ ] Implement atomic stock updates.
- [ ] Implement cart clearing.
- [ ] Create order confirmation page.
- [ ] Implement order history.
- [ ] Implement order details.
- [ ] Implement order cancellation.
- [ ] Verify transaction rollback.
- [ ] Verify concurrent checkout behavior.

Completion criteria:

- Customers can successfully place orders.
- Inventory updates correctly.
- Failed checkout does not modify inventory.
- Duplicate orders and overselling are prevented.

### Phase 8: Admin Dashboard and Orders

- [ ] Implement dashboard statistics.
- [ ] Create admin dashboard.
- [ ] Implement admin order listing.
- [ ] Implement admin order details.
- [ ] Implement order status updates.
- [ ] Implement low-stock indicators.
- [ ] Implement customer listing.
- [ ] Verify order state transitions.

Completion criteria:

- Admin can monitor inventory and orders.
- Dashboard statistics match database records.
- Invalid status transitions are rejected.

### Phase 9: Profile and UI Improvements

- [ ] Implement profile APIs.
- [ ] Create profile page.
- [ ] Improve responsive layouts.
- [ ] Add consistent loading indicators.
- [ ] Add confirmation dialogs.
- [ ] Add success and error notifications.
- [ ] Review accessibility.
- [ ] Verify mobile experience.

### Phase 10: Testing and Security Review

- [ ] Test authentication.
- [ ] Test authorization.
- [ ] Test product management.
- [ ] Test cart management.
- [ ] Test checkout.
- [ ] Test order cancellation.
- [ ] Test image uploads.
- [ ] Review SECURITY.md requirements.
- [ ] Review environment variables.
- [ ] Review database constraints.
- [ ] Review API error handling.
- [ ] Run frontend production build.
- [ ] Fix identified critical issues.

### Phase 11: Deployment

- [ ] Push project to GitHub.
- [ ] Configure Render backend service.
- [ ] Configure backend environment variables.
- [ ] Apply production database migrations.
- [ ] Deploy backend.
- [ ] Verify backend health endpoint.
- [ ] Configure Vercel frontend project.
- [ ] Configure frontend API URL.
- [ ] Deploy frontend.
- [ ] Update production CORS origin.
- [ ] Verify deployed authentication.
- [ ] Verify deployed image uploads.
- [ ] Verify deployed checkout.
- [ ] Update README.md with deployment links.

---

## 24. Deployment Strategy

### Backend Deployment — Render

Configuration:

- Service type: Web Service.
- Root directory: backend.
- Runtime: Node.js.
- Build command: npm ci && npx prisma generate
- Start command: npm start

Requirements:

- Configure all backend environment variables.
- Listen on the port provided by Render.
- Bind the server to 0.0.0.0.
- Use the production Neon database.
- Configure /api/v1/health as the health-check path.
- Apply database migrations using prisma migrate deploy
  through a controlled deployment step.
- Do not run destructive development migrations in production.

### Frontend Deployment — Vercel

Configuration:

- Framework: Next.js.
- Root directory: frontend.
- Build command: npm run build.

Environment variable:

```env
NEXT_PUBLIC_API_URL=https://your-backend.onrender.com/api/v1
```

Requirements:

- Configure production API URL.
- Verify Cloudinary images load correctly.
- Verify all frontend routes.
- Verify frontend-backend CORS configuration.
- Verify HTTPS connectivity.

### Production Verification

- Frontend loads successfully.
- Backend health endpoint works.
- Database connection works.
- Registration and login work.
- Admin authorization works.
- Product image uploads work.
- Cart operations work.
- Checkout works.
- Orders are stored correctly.

---

## 25. Risks and Mitigation

| Risk | Mitigation |
|---|---|
| Database connection failure | Connection handling and health checks |
| Invalid JWT | Centralized token verification |
| Unauthorized admin access | Backend role validation |
| Inventory overselling | Conditional transactional updates |
| Duplicate orders | Idempotency keys and unique constraints |
| Price manipulation | Server-side price calculation |
| Image upload failure | File validation and error handling |
| Exposed credentials | Environment variables and gitignore |
| CORS errors | Explicit frontend origin configuration |
| Agent context loss | Maintain PRD checklist and documentation |
| Unnecessary complexity | Restrict scope and technology stack |
| Deployment cold starts | Loading states and clear retry behavior |

---

## 26. Agent Development Workflow

The AI coding agent must follow this workflow:

1. Read PRD.md.
2. Read RULES.md.
3. Read SECURITY.md.
4. Inspect the current repository.
5. Identify the next incomplete implementation phase.
6. Propose a small implementation plan.
7. Identify files that will be created or modified.
8. Implement the approved task.
9. Run relevant verification commands.
10. Review the changes.
11. Fix identified issues.
12. Update the PRD task checklist.
13. Report completed work and remaining blockers.
14. Commit verified changes when authorized.

The agent must not:

- Implement unrelated features.
- Change the approved technology stack.
- Add unnecessary dependencies.
- Modify existing migrations.
- Hardcode credentials.
- Skip security requirements.
- Mark unverified tasks as completed.
- Claim tests passed without executing them.
- Continue repeated unsuccessful debugging attempts indefinitely.

---

## 27. Definition of Done

A feature is complete only when:

- Functional requirements are satisfied.
- Acceptance criteria are satisfied.
- Backend validation is implemented.
- Authentication and authorization are enforced where required.
- Frontend functionality is connected to the backend.
- Loading and error states are implemented.
- Relevant tests or manual verification have passed.
- No known critical security issues remain.
- Changes follow RULES.md.
- Changes follow SECURITY.md.
- The implementation checklist is updated.

---

## 28. Final Project Acceptance Criteria

The project is ready for submission when:

- [ ] Users can register and log in.
- [ ] Customers can browse products.
- [ ] Search and filtering work.
- [ ] Customers can view product details.
- [ ] Customers can manage their shopping cart.
- [ ] Customers can complete simulated checkout.
- [ ] Orders are stored in Neon PostgreSQL.
- [ ] Inventory updates correctly.
- [ ] Customers can view order history.
- [ ] Customers can track order status.
- [ ] Administrators can manage products.
- [ ] Administrators can manage categories.
- [ ] Administrators can manage inventory.
- [ ] Administrators can manage orders.
- [ ] Product images are stored in Cloudinary.
- [ ] Protected APIs enforce authentication.
- [ ] Admin APIs enforce authorization.
- [ ] Resource ownership is enforced.
- [ ] Application works on mobile and desktop.
- [ ] Backend is deployed on Render.
- [ ] Frontend is deployed on Vercel.
- [ ] README.md contains setup instructions.
- [ ] No secrets are committed to GitHub.
- [ ] All critical workflows are verified.

---

## 29. Future Enhancements

Potential future improvements:

- Razorpay or Stripe payment integration.
- Refresh token authentication.
- Email verification.
- Password reset.
- Product reviews and ratings.
- Wishlist.
- Coupon management.
- Email notifications.
- Redis caching.
- AI product recommendations.
- Semantic product search.
- Advanced sales analytics.
- Real-time order notifications.

These enhancements must not delay MVP completion.

---

## 30. Project Documentation

The following files are the project's source of truth:

| File | Responsibility |
|---|---|
| PRD.md | Product requirements and implementation progress |
| RULES.md | Agent instructions and coding conventions |
| SECURITY.md | Security policies and requirements |
| README.md | Project setup, usage and deployment |

All documentation must remain consistent with the implementation.

---

## 31. Final Instructions to the AI Agent

Build a complete, functional, secure, and responsive e-commerce
application using the approved technology stack.

Prioritize simplicity, correctness, and maintainability.

Do not overengineer the application.

Implement one phase at a time.

Verify every completed feature before proceeding.

Do not modify the approved requirements without human approval.

If a requirement is ambiguous, ask for clarification.

If a blocker occurs, report the exact issue, attempted solutions,
and recommended next steps.

A working and verified application is more important than
unnecessary architectural complexity.

---

End of PRD.md
