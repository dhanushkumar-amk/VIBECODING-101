
# DEPLOYMENT.md — E-Commerce Deployment Guide

## 1. Objective

Deploy the complete e-commerce application using cloud
services with secure configuration, reliable database
connectivity and minimal infrastructure complexity.

Deployment must happen only after implementation,
testing and security verification are completed.

---

## 2. Deployment Technology Stack

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | Neon PostgreSQL |
| ORM | Prisma |
| Image Storage | Cloudinary |
| Authentication | JWT |
| Source Control | GitHub |
| CI/CD | GitHub integration with Vercel and Render |

Do not introduce Docker, Kubernetes, AWS, Redis or
additional infrastructure without approval.

---

## 3. Production Architecture

Customer / Administrator
          |
        HTTPS
          |
    Vercel Frontend
    Next.js + Tailwind CSS
          |
      REST API
          |
    Render Backend
    Node.js + Express.js
          |
          |----------------------|
          |                      |
      Prisma ORM             Cloudinary
          |                  Image Storage
    Neon PostgreSQL

---

## 4. Deployment Order

Follow this deployment sequence:

1. Complete all application features.
2. Complete Phase 10 testing.
3. Review SECURITY.md checklist.
4. Push verified source code to GitHub.
5. Configure Neon production database.
6. Configure Cloudinary.
7. Configure Render backend service.
8. Apply production database migrations.
9. Deploy backend.
10. Verify backend health endpoint.
11. Configure Vercel frontend project.
12. Deploy frontend.
13. Update backend CORS configuration.
14. Verify production integration.
15. Perform end-to-end smoke testing.
16. Update README.md with deployment URLs.

---

## 5. Pre-Deployment Checklist

- [ ] All implementation phases are completed.
- [ ] Backend tests pass.
- [ ] Frontend tests pass where configured.
- [ ] Frontend production build succeeds.
- [ ] Database schema is finalized.
- [ ] Database migrations are reviewed.
- [ ] Authentication works.
- [ ] Administrator authorization works.
- [ ] Cloudinary uploads work.
- [ ] Checkout works.
- [ ] Order management works.
- [ ] Security requirements are verified.
- [ ] Environment variable templates are complete.
- [ ] No secrets are committed to GitHub.
- [ ] No unresolved critical or high-risk vulnerabilities.
- [ ] Human approval for deployment is received.

---

## 6. GitHub Repository Configuration

Maintain a single GitHub repository containing both
frontend and backend applications.

### Repository Structure

ecommerce/
├── PRD.md
├── RULES.md
├── SECURITY.md
├── README.md
├── PLAN.md
├── DEPLOYMENT.md
├── .gitignore
├── frontend/
│   ├── .env.example
│   ├── package.json
│   ├── package-lock.json
│   └── app/
└── backend/
    ├── .env.example
    ├── package.json
    ├── package-lock.json
    ├── prisma/
    └── src/

### Git Commands

Initialize Git only if the repository is not initialized.

    git init
    git add .
    git commit -m "Initial ecommerce application"
    git branch -M main
    git remote add origin YOUR_GITHUB_REPOSITORY_URL
    git push -u origin main

Review staged files before committing.

Never commit actual environment files.

### Branch Strategy

- main: Verified, deployable application.
- feature branches: Optional for larger changes.

Keep the branching strategy simple for the MVP.

---

## 7. Neon Database Configuration

### Step 1: Create Production Database

1. Open https://console.neon.tech/
2. Create a Neon project or production database branch.
3. Select an appropriate region.
4. Create a production database.
5. Retrieve the connection strings.

Choose a region close to the backend hosting region
where available.

### Step 2: Database Environment Variables

DATABASE_URL=YOUR_POOLED_CONNECTION_STRING

DIRECT_URL=YOUR_DIRECT_CONNECTION_STRING

Use the pooled connection string for runtime database
operations.

Use the direct connection string for migrations when
required by the installed Prisma version and configuration.

Preserve the SSL settings provided by Neon.

### Step 3: Prisma Verification

Run from the backend directory:

    npm ci
    npx prisma validate
    npx prisma generate
    npx prisma migrate status

### Step 4: Production Migration

    npx prisma migrate deploy

Requirements:

- Commit reviewed Prisma migration files.
- Apply migrations against the intended production database.
- Verify database configuration before executing migrations.
- Never use development migration commands in production.
- Never reset the production database.
- Never use destructive schema changes without approval.

Prohibited production command:

    npx prisma migrate reset

Do not use prisma db push as a replacement for reviewed
production migrations.

### Step 5: Administrator Seeding

Execute the approved administrator seed script once.

    npm run seed:admin

The backend must define this script before deployment.

Required temporary environment variables:

ADMIN_EMAIL=
ADMIN_PASSWORD=

Requirements:

- Use a strong administrator password.
- Hash passwords using bcrypt.
- Make the seed operation idempotent.
- Never overwrite existing administrator passwords silently.
- Remove temporary seed credentials after successful execution.
- Never seed predictable administrator credentials.

### Neon Checklist

- [ ] Production database created.
- [ ] Connection strings collected.
- [ ] SSL configuration verified.
- [ ] Prisma client generated.
- [ ] Production migrations applied.
- [ ] Administrator account created securely.
- [ ] Database connectivity verified.

---

## 8. Cloudinary Configuration

### Step 1: Create Cloudinary Account

Open:

https://console.cloudinary.com/

### Step 2: Collect Credentials

CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

### Step 3: Configure Image Storage

Use a dedicated product image folder.

Recommended folder:

ecommerce/products

Use a separate folder or environment for development images.

Requirements:

- Upload images through the authenticated backend.
- Restrict image uploads to administrators.
- Validate file type and actual file content.
- Maximum image size: 5 MB.
- Maximum images per product: 5.
- Store secure image URLs.
- Store Cloudinary public IDs.
- Protect Cloudinary API credentials.
- Do not expose API secrets to the frontend.
- Do not enable unrestricted unsigned uploads.

### Step 4: Next.js Image Configuration

Configure Next.js remote image patterns to allow the
approved Cloudinary image host and account path.

Example next.config.mjs:

    const nextConfig = {
      images: {
        remotePatterns: [
          {
            protocol: "https",
            hostname: "res.cloudinary.com",
            pathname: "/YOUR_CLOUD_NAME/**",
          },
        ],
      },
    };

    export default nextConfig;

Replace YOUR_CLOUD_NAME with the actual cloud name.

Merge this configuration with existing Next.js settings.

### Cloudinary Checklist

- [ ] Cloudinary account configured.
- [ ] API credentials collected.
- [ ] Backend image upload works.
- [ ] Product images display correctly.
- [ ] Image deletion works.
- [ ] Unauthorized uploads are rejected.
- [ ] Cloudinary secrets are protected.

---

## 9. Render Backend Deployment

### Step 1: Create Web Service

1. Open https://dashboard.render.com/
2. Connect the GitHub account.
3. Select New Web Service.
4. Select the e-commerce repository.
5. Configure the backend service.

### Step 2: Service Configuration

| Setting | Value |
|---|---|
| Service Name | ecommerce-backend |
| Runtime | Node.js |
| Branch | main |
| Root Directory | backend |
| Build Command | npm ci && npx prisma generate |
| Start Command | npm start |
| Health Check Path | /api/v1/health |
| Auto Deploy | Enable after initial verification |
| Instance Type | Free if available and suitable |

Select an appropriate supported Node.js LTS version.

Keep the Node.js version consistent between local
development and production.

### Step 3: Backend Scripts

The backend package.json must contain equivalent scripts:

    {
      "scripts": {
        "start": "node src/server.js",
        "dev": "node --watch src/server.js",
        "test": "node --test",
        "db:generate": "prisma generate",
        "db:migrate:deploy": "prisma migrate deploy",
        "seed:admin": "node prisma/seed.js"
      }
    }

These scripts must match the actual implementation.

Do not replace the existing package.json with this
partial example.

### Step 4: Server Configuration

The backend must listen on the port provided by Render.

Example:

    const PORT = process.env.PORT || 5000;

    app.listen(PORT, "0.0.0.0", () => {
      console.log(`Server running on port ${PORT}`);
    });

Do not hardcode the production server port.

### Step 5: Render Environment Variables

NODE_ENV=production

DATABASE_URL=YOUR_NEON_POOLED_CONNECTION_STRING

DIRECT_URL=YOUR_NEON_DIRECT_CONNECTION_STRING

JWT_SECRET=YOUR_SECURE_JWT_SECRET

JWT_EXPIRES_IN=1h

JWT_ISSUER=ecommerce-api

JWT_AUDIENCE=ecommerce-frontend

CLOUDINARY_CLOUD_NAME=YOUR_CLOUD_NAME

CLOUDINARY_API_KEY=YOUR_API_KEY

CLOUDINARY_API_SECRET=YOUR_API_SECRET

FRONTEND_URL=https://YOUR_FRONTEND.vercel.app

PAYMENT_MODE=SIMULATED

Render provides the PORT environment variable.

ADMIN_EMAIL and ADMIN_PASSWORD are temporary variables
used only when running the administrator seed operation.

### Step 6: Generate Production JWT Secret

    node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"

Use a different JWT secret for development and production.

Store the generated secret securely in Render.

Never commit or expose the generated value.

### Step 7: Database Migration

Preferred migration command:

    npx prisma migrate deploy

Run this through a controlled release process before
starting the new application version.

Use Render's pre-deploy command if supported by the
selected service plan.

If unavailable, execute the migration from an authorized
local environment or controlled CI job against the
production database.

Do not automatically reset or seed the production
database during every application startup.

### Step 8: Deploy Backend

Deploy the service after configuration is complete.

Expected backend URL:

https://ecommerce-backend.onrender.com

The actual URL may differ.

### Step 9: Verify Backend

Health endpoint:

    GET /api/v1/health

Example command:

    curl https://YOUR_BACKEND.onrender.com/api/v1/health

Expected successful response:

    {
      "status": "healthy"
    }

Expected HTTP status: 200.

Return HTTP 503 when required services are unavailable.

Do not expose infrastructure details or credentials
through the health endpoint.

### Render Checklist

- [ ] GitHub repository connected.
- [ ] Backend root directory configured.
- [ ] Build command configured.
- [ ] Start command configured.
- [ ] Environment variables configured.
- [ ] Prisma client generated.
- [ ] Production migrations applied.
- [ ] Backend deployed successfully.
- [ ] Health endpoint returns HTTP 200.
- [ ] Database connectivity works.
- [ ] Cloudinary connectivity works.
- [ ] Production logs reviewed.

---

## 10. Vercel Frontend Deployment

### Step 1: Create Frontend Project

1. Open https://vercel.com/dashboard
2. Connect the GitHub account.
3. Select Add New Project.
4. Import the e-commerce repository.
5. Select the frontend root directory.

### Step 2: Project Configuration

| Setting | Value |
|---|---|
| Project Name | ecommerce-frontend |
| Framework Preset | Next.js |
| Root Directory | frontend |
| Production Branch | main |
| Install Command | npm ci |
| Build Command | npm run build |
| Output Directory | Next.js default |
| Deployment | GitHub integration |

Do not configure a static export unless explicitly
required by the application architecture.

### Step 3: Environment Variables

NEXT_PUBLIC_API_URL=https://YOUR_BACKEND.onrender.com/api/v1

Configure the variable for the appropriate deployment
environment.

Production and preview environments must be configured
intentionally.

Do not expose production customer data through
untrusted preview deployments.

### Step 4: Frontend Security

- Never expose JWT_SECRET.
- Never expose DATABASE_URL.
- Never expose DIRECT_URL.
- Never expose CLOUDINARY_API_SECRET.
- Never expose administrator credentials.
- Configure approved remote image patterns.
- Configure appropriate frontend security headers.
- Use HTTPS API endpoints in production.

NEXT_PUBLIC variables are publicly accessible.

### Step 5: Build Verification

Run locally before deployment:

    npm ci
    npm run build

Run lint and test scripts when configured:

    npm run lint
    npm test

Fix all blocking build errors before deployment.

### Step 6: Deploy Frontend

Deploy the frontend project.

Expected frontend URL:

https://ecommerce-frontend.vercel.app

The actual URL may differ.

### Vercel Checklist

- [ ] GitHub repository connected.
- [ ] Next.js framework detected.
- [ ] Frontend root directory configured.
- [ ] Production API URL configured.
- [ ] Production build succeeds.
- [ ] Frontend deployed successfully.
- [ ] Cloudinary images display correctly.
- [ ] Frontend routes work correctly.
- [ ] Mobile layout works correctly.
- [ ] No backend secrets are exposed.

---

## 11. Production CORS Configuration

After obtaining the actual Vercel frontend URL,
update the Render environment variable.

FRONTEND_URL=https://YOUR_ACTUAL_FRONTEND.vercel.app

Redeploy or restart the backend as required.

### Example Express Configuration

    import cors from "cors";

    const allowedOrigins = [
      process.env.FRONTEND_URL,
    ].filter(Boolean);

    app.use(
      cors({
        origin(origin, callback) {
          if (!origin || allowedOrigins.includes(origin)) {
            return callback(null, true);
          }

          return callback(new Error("Origin not allowed"));
        },
        methods: [
          "GET",
          "POST",
          "PATCH",
          "DELETE",
          "OPTIONS",
        ],
        allowedHeaders: [
          "Content-Type",
          "Authorization",
          "Idempotency-Key",
        ],
        credentials: false,
      })
    );

Adapt this example to the existing application structure
and centralized error handling.

Requirements:

- Allow only approved frontend origins.
- Do not use wildcard origins in production.
- Do not trust every Vercel preview domain.
- Support Authorization headers.
- Support checkout Idempotency-Key headers.
- Do not enable credentialed CORS for the current
  bearer-token authentication strategy.
- Validate FRONTEND_URL at application startup.

CORS does not replace authentication or authorization.

---

## 12. Environment Variable Reference

### Backend — Render

| Variable | Required | Purpose |
|---|---|---|
| NODE_ENV | Yes | Production environment |
| PORT | Platform supplied | Server port |
| DATABASE_URL | Yes | Neon runtime connection |
| DIRECT_URL | Conditional | Direct database connection |
| JWT_SECRET | Yes | JWT signing secret |
| JWT_EXPIRES_IN | Yes | Token expiration |
| JWT_ISSUER | Yes | Token issuer |
| JWT_AUDIENCE | Yes | Token audience |
| CLOUDINARY_CLOUD_NAME | Yes | Cloudinary account |
| CLOUDINARY_API_KEY | Yes | Cloudinary API access |
| CLOUDINARY_API_SECRET | Yes | Cloudinary authentication |
| FRONTEND_URL | Yes | Approved CORS origin |
| PAYMENT_MODE | Yes | Simulated payment configuration |
| ADMIN_EMAIL | Seed only | Administrator email |
| ADMIN_PASSWORD | Seed only | Administrator password |

### Frontend — Vercel

| Variable | Required | Purpose |
|---|---|---|
| NEXT_PUBLIC_API_URL | Yes | Production backend URL |

Never place real environment values in documentation.

---

## 13. CI/CD Configuration

Use native GitHub integrations provided by Render
and Vercel.

### Deployment Flow

Developer
    |
Git commit
    |
GitHub repository
    |
Verification checks
    |
Approved merge to main
    |
    |--------------------|
    |                    |
Render deployment    Vercel deployment
    |                    |
Backend              Frontend

### Rules

- Deploy verified code only.
- Enable automatic deployment after initial verification.
- Configure deployment to wait for CI checks where supported.
- Do not assume automatic deployment runs application tests.
- Run tests before merging changes into main.
- Never deploy known broken code.
- Coordinate database migrations with backend releases.
- Use backward-compatible API and database changes where possible.

GitHub Actions may be introduced later if automated
verification is required.

Do not introduce Jenkins or additional CI/CD platforms
for the MVP.

---

## 14. Production Smoke Testing

### Backend Verification

- [ ] Health endpoint works.
- [ ] Database connection works.
- [ ] Public product APIs work.
- [ ] Authentication APIs work.
- [ ] Protected APIs reject unauthenticated requests.
- [ ] Administrator APIs reject customer accounts.
- [ ] Cloudinary uploads work.
- [ ] Production error responses are safe.

### Customer Workflow

- [ ] Open deployed frontend.
- [ ] Register a synthetic customer account.
- [ ] Log in.
- [ ] Browse products.
- [ ] Search products.
- [ ] Filter products.
- [ ] View product details.
- [ ] Add products to cart.
- [ ] Update cart quantities.
- [ ] Complete simulated checkout.
- [ ] View order confirmation.
- [ ] View order history.
- [ ] Track order status.
- [ ] Update customer profile.
- [ ] Log out.

### Administrator Workflow

- [ ] Log in as administrator.
- [ ] Create category.
- [ ] Create product.
- [ ] Upload product image.
- [ ] Update product information.
- [ ] Update product inventory.
- [ ] View customer orders.
- [ ] Update order status.
- [ ] Verify dashboard statistics.
- [ ] View customer listing.
- [ ] Log out.

### Security Verification

- [ ] HTTPS works.
- [ ] CORS is restricted.
- [ ] JWT verification works.
- [ ] Rate limiting works.
- [ ] Security headers are configured.
- [ ] Password hashes are not exposed.
- [ ] Customer data is protected.
- [ ] Production stack traces are disabled.
- [ ] Environment secrets are not exposed.
- [ ] Real payment information is not collected.

Use synthetic data and clearly identified test orders.

Do not perform destructive tests against real customer data.

---

## 15. Monitoring and Logging

Use the monitoring capabilities provided by the
selected hosting platforms.

### Render

Monitor:

- Application logs.
- Deployment logs.
- Backend availability.
- Request failures.
- Server errors.
- Memory and CPU usage where available.

### Vercel

Monitor:

- Deployment logs.
- Build failures.
- Runtime errors.
- Frontend performance where available.

### Neon

Monitor:

- Database connections.
- Database storage.
- Compute usage.
- Query performance where available.

### Cloudinary

Monitor:

- Image storage usage.
- Image transformations.
- Bandwidth usage.
- Upload failures.

Do not introduce Prometheus, Grafana or additional
monitoring infrastructure for the initial MVP.

Never log sensitive credentials or customer information.

---

## 16. Deployment Troubleshooting

### Issue: Backend Deployment Fails

Check:

- Backend root directory.
- Node.js version.
- package.json scripts.
- Dependency installation.
- Required environment variables.
- Prisma client generation.
- Render deployment logs.

### Issue: Database Connection Fails

Check:

- DATABASE_URL.
- DIRECT_URL when required.
- Neon database availability.
- SSL configuration.
- Database credentials.
- Prisma configuration.
- Applied database migrations.

### Issue: CORS Error

Check:

- FRONTEND_URL on Render.
- Exact Vercel production origin.
- HTTPS configuration.
- Allowed request headers.
- OPTIONS preflight requests.

Do not disable CORS restrictions to resolve errors.

### Issue: Frontend Cannot Access Backend

Check:

- NEXT_PUBLIC_API_URL.
- Backend deployment status.
- Backend health endpoint.
- API version prefix.
- Browser network requests.
- Production CORS configuration.

Redeploy the frontend after changing build-time
NEXT_PUBLIC environment variables.

### Issue: Cloudinary Images Not Displaying

Check:

- Cloudinary image URL.
- Next.js remotePatterns configuration.
- Cloudinary cloud name.
- Image availability.
- Image upload response.

### Issue: Authentication Fails

Check:

- JWT_SECRET.
- JWT expiration.
- JWT issuer.
- JWT audience.
- Authorization header.
- User database record.
- Backend authentication logs.

Never disable authentication to resolve deployment issues.

### Issue: Prisma Migration Fails

Check:

- Production database connection.
- Migration history.
- Prisma version compatibility.
- Database permissions.
- Existing database schema.
- Migration error logs.

Never reset the production database as a quick fix.

### Issue: Slow First Request

Free hosting services may suspend inactive applications
or database compute resources.

Check:

- Render instance availability.
- Neon compute availability.
- Backend startup time.
- Database connection initialization.

Display appropriate frontend loading and retry states.

Do not use artificial keep-alive traffic to bypass
hosting provider restrictions.

---

## 17. Rollback Strategy

If a deployment introduces critical errors:

1. Stop further deployments.
2. Inspect deployment logs.
3. Identify the affected release.
4. Determine whether database changes were applied.
5. Restore the previous compatible application release.
6. Verify backend and frontend connectivity.
7. Execute smoke tests.
8. Document the incident.
9. Fix the issue before redeployment.

### Frontend Rollback

Use Vercel deployment history to restore or redeploy
a previous working deployment.

### Backend Rollback

Use Render deployment history or redeploy a verified
previous Git commit.

### Database Rollback

Database rollback requires separate review.

Application rollback does not automatically reverse
database migrations.

Never execute destructive database rollback operations
without explicit approval and a recovery plan.

---

## 18. Cost Management

Target a minimal-cost deployment for development,
demonstration and portfolio purposes.

| Service | Target Plan |
|---|---|
| Vercel | Hobby, if eligible |
| Render | Free Web Service, if available |
| Neon | Free, within usage limits |
| Cloudinary | Free, within usage limits |
| GitHub | Free |

Target infrastructure cost: zero within applicable
free-tier limits and eligibility requirements.

Actual costs depend on provider pricing, usage,
account eligibility and selected resources.

Monitor:

- Backend compute usage.
- Database compute usage.
- Database storage.
- Image storage.
- Image bandwidth.
- Frontend bandwidth.
- Build and deployment usage.

Do not upgrade to paid services without approval.

Free-tier deployment is intended for demonstration
and learning, not guaranteed production availability.

---

## 19. Custom Domain Configuration — Optional

Custom domains are not required for the MVP.

Default hosting URLs are sufficient.

Optional future configuration:

Frontend:

https://shop.example.com

Backend:

https://api.example.com

If custom domains are configured:

- Configure DNS records.
- Verify domain ownership.
- Enable HTTPS.
- Update NEXT_PUBLIC_API_URL.
- Update FRONTEND_URL.
- Verify CORS configuration.
- Verify frontend-backend communication.
- Repeat production smoke testing.

Do not purchase domains without approval.

---

## 20. AI Coding Agent Deployment Rules

Before deployment, the agent must:

1. Read PRD.md.
2. Read RULES.md.
3. Read SECURITY.md.
4. Read README.md.
5. Read PLAN.md.
6. Read DEPLOYMENT.md.
7. Inspect the current implementation.
8. Verify Phase 10 testing results.
9. Verify deployment configuration.
10. Request missing environment variables securely.
11. Request human approval before deployment.

The agent must never:

- Hardcode API keys.
- Commit production environment files.
- Print secret values in logs.
- Deploy unverified code.
- Reset the production database.
- Disable authentication.
- Disable authorization.
- Disable security controls.
- Create paid infrastructure without approval.
- Change the approved hosting platforms.
- Fabricate deployment URLs.
- Claim deployment success without verification.
- Expose administrator credentials.

If deployment fails, report:

- Affected platform.
- Deployment error.
- Relevant sanitized logs.
- Identified root cause.
- Attempted resolution.
- Remaining blockers.
- Recommended next action.

---

## 21. Deployment Status Tracker

| Task | Status |
|---|---|
| GitHub repository configuration | Pending |
| Neon production database | Pending |
| Cloudinary configuration | Pending |
| Production environment variables | Pending |
| Prisma production migrations | Pending |
| Administrator seeding | Pending |
| Render backend deployment | Pending |
| Backend health verification | Pending |
| Vercel frontend deployment | Pending |
| Production CORS configuration | Pending |
| Customer workflow verification | Pending |
| Administrator workflow verification | Pending |
| Security verification | Pending |
| Documentation update | Pending |

Allowed statuses:

- Pending
- In Progress
- Blocked
- Verified

---

## 22. Production URLs

GitHub Repository:

TODO

Frontend URL:

TODO

Backend URL:

TODO

Backend Health Endpoint:

TODO

Update these values only after actual deployment
and verification.

Never include database connection strings, passwords
or API secrets in this section.

---

## 23. Final Deployment Definition of Done

Deployment is complete only when:

- [ ] Frontend is accessible through Vercel.
- [ ] Backend is accessible through Render.
- [ ] Neon PostgreSQL connection works.
- [ ] Prisma migrations are applied.
- [ ] Cloudinary image storage works.
- [ ] Frontend and backend communicate successfully.
- [ ] Customer authentication works.
- [ ] Administrator authentication works.
- [ ] Product management works.
- [ ] Shopping cart works.
- [ ] Simulated checkout works.
- [ ] Order management works.
- [ ] Administrator dashboard works.
- [ ] Production security controls are verified.
- [ ] Production smoke tests pass.
- [ ] No unresolved critical security issues remain.
- [ ] README.md contains verified deployment URLs.
- [ ] Deployment status is accurately reported.

---

End of DEPLOYMENT.md
