# Harvestify API — CLAUDE.md

Guide for AI assistants working in this codebase.

---

## Project Overview

Harvestify is an agricultural marketplace backend API connecting **sellers** (farmers/associations), **traders** (buyers), and **admins**. The system supports listing agricultural produce, deal management, multi-step payment transactions, real-time chat, notifications, 2FA, and voucher discounts.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js 20 |
| Framework | Express.js 4 |
| Database | MongoDB via Mongoose 8 |
| Real-time | Socket.IO 4 |
| Auth | JWT (jsonwebtoken) + Passport.js (local strategy) |
| 2FA | Speakeasy + node-2fa + QRCode |
| Image Upload | Cloudinary + Sharp (resize to 1000x1000 before upload) |
| File Parsing | Formidable |
| Scheduling | node-cron |
| Password Hashing | bcrypt |
| Payments | Stripe (integrated) |
| Vouchers | voucher-code-generator |

---

## Directory Structure

```
Harvestify_api/
├── server.js                   # Entry point — Express app, Socket.IO, cron jobs, route mounting
├── package.json
├── utils/
│   ├── db.js                   # MongoDB connection (switches local/production by MODE env)
│   ├── tokenCreate.js          # JWT creation (1-day expiry)
│   ├── response.js             # responseReturn(res, code, data) helper
│   ├── passportConfig.js       # Passport local strategy for sellers
│   ├── queryListings.js        # QueryListings class — chainable filter/sort/paginate
│   ├── generateHarvestNotifications.js  # Cron utility: creates notifications for past harvest dates
│   └── getTraderCancellationRate.js     # Cron utility: calculates trader cancellation rates
├── middlewares/
│   ├── authMiddleware.js           # JWT Bearer token auth — sets req.id, req.role
│   └── twoFactorAuthMiddleWare.js  # Same as authMiddleware but for 2FA flow (uses authToken cookie)
├── models/
│   ├── adminModel.js           # Admin users
│   ├── sellerModel.js          # Sellers (farmers/associations) with MFA fields
│   ├── traderModel.js          # Traders (buyers) with cancellationRate
│   ├── listingModel.js         # Agricultural produce listings with harvest dates
│   ├── categoryModel.js        # Produce categories
│   ├── commodityModel.js       # Commodities
│   ├── authDeal.js             # Seller-side deal (authorDeals collection)
│   ├── traderDeal.js           # Trader-side deal (traderDeals collection)
│   ├── voucher.js              # Discount vouchers (percentage or fixed)
│   ├── cardModel.js            # Card/wishlist items
│   ├── wishlistModel.js        # Wishlist
│   ├── reviewModel.js          # Product reviews
│   ├── additionalFeatureModel.js
│   ├── Transaction/
│   │   ├── Transaction.js      # Core transaction model with multi-step payment workflow
│   │   ├── Proof.js            # Payment proof documents
│   │   └── DeliveryHandoffProof.js
│   ├── Notification/
│   │   └── notificationModel.js
│   └── chat/
│       ├── sellerCustomerModel.js
│       ├── sellerCustomerMessage.js
│       └── adminSellerMessage.js
├── controllers/
│   ├── authControllers.js          # Auth class: login, register, 2FA setup/verify/reset
│   ├── chat/ChatController.js
│   ├── dashboard/
│   │   ├── AdminController.js
│   │   ├── categoryController.js
│   │   ├── dashboardIndexController.js
│   │   ├── listingController.js
│   │   ├── sellerController.js     # Seller/trader approval + notifications
│   │   └── voucherController.js
│   ├── deal/dealController.js
│   ├── home/
│   │   ├── homeControllers.js
│   │   ├── cardController.js
│   │   └── traderAuthController.js
│   └── transaction/transactionController.js
├── routes/
│   ├── authRoutes.js               # /api — login, register, 2FA routes
│   ├── chatRoutes.js               # /api
│   ├── 2fa/2FactorAuthRoutes.js    # /api/2fa
│   ├── dashboard/
│   │   ├── adminRoutes.js
│   │   ├── categoryRoutes.js
│   │   ├── dashboardIndexRoutes.js
│   │   ├── listingRoute.js
│   │   ├── sellerRoutes.js
│   │   ├── voucherRoutes.js
│   │   └── additionalFeatures.js
│   ├── deal/dealRoutes.js          # /api
│   ├── home/
│   │   ├── homeRoutes.js           # /api/home
│   │   ├── cardRoutes.js
│   │   ├── traderAuthRoutes.js
│   │   └── transactionTrader.js
│   ├── notificationRoutes/notificationRoutes.js
│   └── transaction/transactionRoutes.js  # /api
└── uploads/                        # Temporary local storage for resized images before Cloudinary upload
```

> **Note:** Files suffixed with `copy`, `_`, or `WORKING` (e.g., `server copy.js`, `traderDeal_.js`) are legacy/draft files. Do not modify or rely on them.

---

## Environment Variables

Create a `.env` file in the project root (not committed — listed in `.gitignore`):

```env
PORT=                         # Server port
MODE=                         # "pro" for production, anything else for local dev
SECRET=                       # JWT signing secret

# MongoDB
DB_LOCAL=                     # Local MongoDB connection string
DB_URL=                       # Production MongoDB connection string

# Cloudinary
cloud_name=
api_key=
api_secret=

# CORS (production only)
client_trader_production_url=
client_admin_production_url=

SESSION_SECRET=               # express-session secret
```

---

## Running the Project

```bash
# Install dependencies
npm install

# Development (with auto-restart via nodemon)
npm run server

# Production
npm start
```

Server binds to `process.env.PORT`.

---

## Architecture Patterns

### MVC Structure
- **Models** — Mongoose schemas in `models/`
- **Controllers** — Business logic classes/objects in `controllers/`
- **Routes** — Express Router instances in `routes/`, mounted in `server.js`

### Controller Pattern
Controllers are exported as class instances:
```js
class authControllers {
  method = async (req, res) => { ... }
}
module.exports = new authControllers();
```

### Standard Response Helper
Always use `responseReturn` from `utils/response.js`:
```js
const { responseReturn } = require("../utils/response");
responseReturn(res, 200, { data });
responseReturn(res, 404, { error: "Not found" });
```

### Auth Flow
- JWT tokens are set in both `Authorization: Bearer <token>` header and `accessToken` cookie
- `authMiddleware` reads `Authorization` header → sets `req.id` and `req.role`
- Seller login via Passport.js local strategy (email/password) → `seller_login` controller issues JWT
- Admin login: direct bcrypt compare in `admin_login`, no Passport

### 2FA Flow (Sellers only)
1. `POST /api/seller/2fa/setup` — generates speakeasy secret, stores in `seller.twoFactorSecret`, returns QR code
2. On login with MFA active: returns `authToken` (pre-auth token) in `authAccessToken` cookie
3. `POST /api/seller/2fa/verify` — uses `twoFactorAuthMiddleWare`, verifies TOTP, issues final `accessToken`
4. `POST /api/seller/2fa/reset` — clears `twoFactorSecret`, `qrCode`, sets `isMfaActive: false`

### Image Handling
All images are resized to 1000×1000px via `sharp` (saved temporarily in `uploads/`) then uploaded to Cloudinary. Local temp file is deleted post-upload. Cloudinary folders: `sellersCredentials`, `tradersCredentials`, `profile`.

### Transaction Workflow
Transactions support configurable payment terms (2, 3, or 4 installments). The `Transaction.createTransaction()` static method auto-generates `sellerSteps` and `traderSteps` arrays based on `paymentTerm`. Payment stages: deposit → midwayPayment → partialPayment → finalPayment → handoffProof.

### Real-time (Socket.IO)
In-memory user/seller tracking via `allCustomer[]` and `allSeller[]` arrays in `server.js`. Events:
- `add_user` / `add_seller` / `add_admin` — register presence
- `send_customer_message` / `send_seller_message` — direct messaging
- `send_message_admin_to_seller` / `send_message_seller_to_admin` — admin messaging
- `disconnect` — removes from tracking arrays

### Scheduled Jobs (node-cron)
| Schedule | Job |
|---|---|
| Daily 11:59 AM | `generateHarvestNotifications()` — notify sellers when harvest date passes |
| Daily midnight | `getTraderCancellationRate()` — recalculate trader cancellation rates |

Both can also be triggered manually via `GET /trigger-notifications` and `GET /trader-cancellation`.

---

## User Roles

| Role | Model | Collection | Notes |
|---|---|---|---|
| `admin` | `adminModel` | `admins` | Manages sellers/traders, resolves disputes |
| `seller` | `sellerModel` | `sellers` | Farmers/associations; status: pending → active/inactive; has 2FA support |
| `trader` | `traderModel` | `traders` | Buyers; has cancellationRate field |

Seller `sellerType` enum: `"cluster"`, `"association"`, `"individual"`.

Seller status change (`pre("save")` hook) auto-updates all their listings' `isAvailable` field.

---

## Key API Endpoints

### Auth (`/api`)
| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/admin-login` | — | Admin login |
| POST | `/seller-login` | — | Seller login (Passport) |
| POST | `/seller-register` | — | Seller registration (multipart) |
| POST | `/trader-register` | — | Trader registration (multipart) |
| GET | `/get-user` | JWT | Get current user info |
| GET | `/logout` | JWT | Clear access token cookie |
| POST | `/seller/2fa/setup` | JWT | Setup TOTP 2FA |
| POST | `/seller/2fa/verify` | authToken | Verify TOTP token |
| POST | `/seller/2fa/reset` | JWT | Reset 2FA |

### Transactions (`/api`)
| Method | Path | Description |
|---|---|---|
| POST | `/transaction-add` | Create transaction |
| GET | `/transaction-get/:dealId` | Get by seller deal ID |
| POST | `/trader/payment-add` | Submit deposit proof |
| PUT | `/transaction-confirm-deposit` | Confirm deposit received |
| POST | `/submit-seller-dispute` | File a dispute |
| POST | `/cancel-by-trader/:transactionId/:traderId` | Trader cancels |
| POST | `/resolve-dispute/:transactionId` | Admin resolves dispute (JWT) |
| GET | `/escalated-transactions/detailed` | All escalated transactions |

### Dashboard (`/api`)
- Seller management: `GET /request-seller-get`, `GET /get-sellers`, `POST /seller-status-update`
- Trader management: `GET /request-trader-get`, `POST /trader-status-update`
- Categories, listings, vouchers under `/api` with `authMiddleware`

### Health Check
- `GET /api/wakey-wakey` — returns `{ isBackendUp: true }`

---

## Database Conventions

- All schemas use `{ timestamps: true }` where applicable
- `password` fields use `select: false` — must use `.select("+password")` to retrieve
- Text indexes are defined on searchable fields with weighted scoring
- ObjectId refs: `sellers`, `traders`, `listings`, `authorDeals`, `traderDeals`, `commodities`
- Mongoose model names map to collections: `model("sellers", ...)` → `sellers` collection

---

## CORS

In production (`MODE=pro`): allows `client_trader_production_url`, `client_admin_production_url`, `localhost:3000`, `localhost:3001`.

In development: only `localhost:3000` and `localhost:3001`.

---

## Development Notes

- No test suite currently exists
- No linting configuration
- The `uploads/` directory holds temporary resized images — do not commit its contents
- Backup/draft files (`* copy.js`, `*_.js`, `*WORKING.js`) exist throughout the codebase — ignore them, use the canonical filenames
- The `npm run push` script is a shortcut commit-and-push command — not a standard practice
