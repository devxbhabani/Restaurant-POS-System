# Aetheria — System Architecture

**Aetheria** is a full-stack, real-time Restaurant Point of Sale (POS) and QR-code-based table ordering application. It connects dining customers, kitchen staff, cashiers, and administrators through a shared REST API and WebSocket event bus.

---

## 1. High-Level System Architecture

The repository is organized into two standalone JavaScript/ESM packages:
- **`backend/`**: Node.js + Express 5 REST API, Socket.io real-time server, MongoDB/Mongoose persistence, HMAC-SHA256 QR signing, JWT authentication, and Cloudinary media storage.
- **`restaurant-pos-frontend/`**: React 19 + Vite 8 single-page application (SPA) styled with Tailwind CSS v4, using React Router v7 for role-scoped routing and React Context (`POSState`) for API orchestration and Socket.io synchronization.

```mermaid
flowchart LR
    subgraph Clients["Client Interfaces (Browser / Mobile)"]
        C1["Customer Mobile\n(/table/:tableId?sig=...)"]
        C2["Kitchen Display (KDS)\n(/kitchen)"]
        C3["Cashier Terminal\n(/cashier)"]
        C4["Admin Portal\n(/admin/*)"]
    end

    subgraph Frontend["Frontend SPA (Vite + React 19)"]
        Router["React Router\n(ProtectedRoute / GuestRoute)"]
        Context["POSState Context\n(REST Fetch + Socket.io Client)"]
        Router --> Context
    end

    subgraph Backend["Backend Server (Node.js + Express 5)"]
        API["Express REST Routes\n(/api/auth, /tables, /menu, /orders, /bills)"]
        Auth["Auth & Crypto\n(JWT, bcryptjs, HMAC-SHA256)"]
        Socket["Socket.io Server\n(Rooms: kitchen, cashier, table:<id>)"]
        Upload["Multer + Cloudinary Storage"]
        API --> Auth
        API --> Socket
        API --> Upload
    end

    subgraph External["Persistence & External Services"]
        Mongo[("MongoDB\n(Mongoose 9)")]
        Cloud["Cloudinary CDN\n(Dish Images)"]
    end

    Clients --> Router
    Context <-->|"HTTP / JSON + Bearer JWT"| API
    Context <-->|"WebSockets"| Socket
    API <-->|"Mongoose ODM"| Mongo
    Upload -->|"Image Upload"| Cloud
```

---

## 2. Technology Stack

| Layer | Technology | Version (from `package.json`) | Purpose |
| :--- | :--- | :--- | :--- |
| **Frontend UI** | React, React DOM | `^19.2.6` | Component-based UI |
| **Routing** | `react-router-dom` | `^7.18.0` | Client-side routing & role guards |
| **Styling** | Tailwind CSS (`@tailwindcss/vite`) | `^4.3.1` | Utility-first styling |
| **Build Tool** | Vite (`@vitejs/plugin-react`) | `^8.0.12` | Dev server (LAN-exposed `0.0.0.0:5173`) & bundler |
| **Real-Time (Client)** | `socket.io-client` | `^4.8.3` | WebSocket client for live updates |
| **Backend Runtime** | Node.js (ES Modules) | — | Server runtime (`"type": "module"`) |
| **Web Framework** | Express | `^5.2.1` | REST API routing & middleware |
| **Real-Time (Server)** | `socket.io` | `^4.8.3` | Room-based WebSocket broadcasting |
| **Database ODM** | Mongoose | `^9.7.2` | MongoDB schemas & queries |
| **Auth & Security** | `jsonwebtoken`, `bcryptjs`, Node `crypto` | `^9.0.3`, `^3.0.3` | JWT tokens, password hashing, HMAC QR signatures |
| **QR Generation** | `qrcode` | `^1.5.4` | Generates base64 PNG Data URLs for tables |
| **Media Upload** | `multer`, `multer-storage-cloudinary`, `cloudinary` | `^2.2.0`, `^4.0.0`, `^1.41.3` | Multipart upload & CDN hosting for menu images |

---

## 3. Repository Structure

```text
Resturent-POS/
├── backend/
│   ├── middlewares/
│   │   ├── verifyAdmin.js          # JWT Bearer verification for ADMIN role
│   │   └── verifyQR.js             # HMAC signature verification middleware
│   ├── models/
│   │   ├── BillModel.js            # Invoice & payment schema
│   │   ├── MenuModel.js            # Dish catalog schema
│   │   ├── OrderModel.js           # Table order & line-items schema
│   │   ├── TableModel.js           # Restaurant table & QR Data URL schema
│   │   └── User.js                 # Staff user schema (ADMIN, KITCHEN, CASHIER)
│   ├── routes/
│   │   ├── auth.js                 # Staff login/register/list & customer QR session
│   │   ├── bill.js                 # Bill generation, lookup, and payment
│   │   ├── menu.js                 # Menu listing, creation (Cloudinary), availability
│   │   ├── order.js                # Order creation, status updates, active FIFO queue
│   │   └── table.js                # Table CRUD, QR generation, status updates
│   ├── utils/
│   │   └── qr.js                   # HMAC-SHA256 URL signing & verification
│   ├── db.js                       # MongoDB connection helper
│   ├── seed.js                     # Seeds default ADMIN user in MongoDB
│   ├── server.js                   # Express, HTTP server, Socket.io & route bootstrapper
│   ├── menuItems.json              # Sample menu seed data
│   └── package.json
│
├── restaurant-pos-frontend/
│   ├── public/                     # Static showcase images & icons
│   ├── src/
│   │   ├── components/
│   │   │   ├── AdminDashboard.jsx  # Admin module launcher
│   │   │   ├── AdminMenuManager.jsx# Add dishes (with image) & toggle availability
│   │   │   ├── AdminQRPanel.jsx    # Create tables, generate QR codes, print cards
│   │   │   ├── CahierDashboard.jsx # Floor map, billing, checkout, table reset
│   │   │   ├── Footer.jsx          # Site footer & staff/admin quick links
│   │   │   ├── Home.jsx            # Public restaurant landing page
│   │   │   ├── KDSDashboard.jsx    # Kitchen Display System (FIFO ticket board)
│   │   │   ├── MenuPage.jsx        # Public searchable/filterable menu page
│   │   │   ├── Navbar.jsx          # Role-aware top navigation bar
│   │   │   ├── ProtectedRoute.jsx  # ProtectedRoute & GuestRoute wrappers
│   │   │   ├── QRMenuPage.jsx      # Customer QR menu, cart, live tracker & billing
│   │   │   ├── StaffLogin.jsx      # Staff authentication form (standalone & modal)
│   │   │   └── StaffRegister.jsx   # Admin staff registration & staff directory
│   │   ├── Context/
│   │   │   ├── POSContext.js       # React Context object
│   │   │   └── POSState.jsx        # Global state, fetch wrappers & socket listeners
│   │   ├── App.jsx                 # Route definitions & layout shell
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx                # React root render
│   ├── vite.config.js              # Vite + React + Tailwind v4 + 0.0.0.0:5173 binding
│   └── package.json
│
├── README.md
├── architecture.md
├── restaurant_pos_guide_step_by_step.md
└── restaurant_pos_solution.md
```

---

## 4. Database Schema & Entity Relationships

All data is stored in MongoDB using five Mongoose models:

```mermaid
erDiagram
    TABLE ||--o{ ORDER : "places"
    TABLE ||--o{ BILL : "billed_for"
    ORDER ||--o| BILL : "generates"
    ORDER }o--|{ MENU_ITEM : "contains"

    TABLE {
        ObjectId _id
        String number "unique"
        Number capacity
        String status "VACANT | OCCUPIED | BILLING | DIRTY"
        String qrCodeUrl "Base64 Data URL"
    }

    MENU_ITEM {
        ObjectId _id
        String name
        String description
        Number price
        String imageUrl "Cloudinary HTTPS URL"
        Boolean isAvailable
        String category
    }

    ORDER {
        ObjectId _id
        ObjectId tableId "ref Table"
        String status "PENDING | CONFIRMED | PREPARING | READY | SERVED | COMPLETED | CANCELLED"
        Array items "menuItemId, name, price, quantity, notes"
        Number totalAmount
    }

    BILL {
        ObjectId _id
        ObjectId orderId "ref Order"
        ObjectId tableId "ref Table"
        Number subTotal
        Number tax "5% of subTotal"
        Number discount
        Number grandTotal
        String paymentMethod "CASH | CARD | UPI | ONLINE"
        Boolean isPaid
        Date paidAt
    }

    USER {
        ObjectId _id
        String username "unique"
        String password "bcryptjs hash"
        String role "ADMIN | KITCHEN | CASHIER"
    }
```

---

## 5. Backend API Architecture

`backend/server.js` creates an Express app wrapped in Node's `http.createServer`, attaches a `socket.io` server (`app.set("io", io)`), connects to MongoDB via `db.js`, and mounts five route modules:

### Authentication (`/api/auth` — `routes/auth.js`)
| Method | Endpoint | Purpose | Auth / Behavior |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register-staff` | Create a staff user (`ADMIN`, `KITCHEN`, `CASHIER`) | Hashes password with `bcryptjs` (10 salt rounds) |
| `POST` | `/api/auth/login` | Authenticate staff user | Verifies password, returns JWT (`12h` expiry) with `{ user: { userId, role } }` |
| `POST` | `/api/auth/customer-session` | Validate scanned QR URL parameters | Verifies `verifyTableSignature(tableId, signature)` and returns JWT (`3h` expiry) with `{ tableId, role: "CUSTOMER" }` |
| `GET` | `/api/auth/staff` | List all staff accounts | Returns `username` and `role` projections |

### Tables & QR Codes (`/api/tables` — `routes/table.js`)
| Method | Endpoint | Purpose | Side Effects |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/tables` | Fetch all tables sorted by `number` | — |
| `POST` | `/api/tables/add` | Create a new table (`VACANT`) | Rejects duplicate `number` |
| `POST` | `/api/tables/:id/generate-qr` | Generate signed QR Data URL for a table | Computes HMAC-SHA256 URL via `generateSecureTableUrl`, encodes PNG Data URL (`qrcode`), saves `qrCodeUrl` |
| `POST` | `/api/tables/:id/status` | Manually update table status | Emits `table-status-updated` to `"cashier"` room |

### Menu (`/api/menu` — `routes/menu.js`)
| Method | Endpoint | Purpose | Side Effects |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/menu` | Fetch all menu items sorted by `category`, `name` | — |
| `GET` | `/api/menu/available` | Fetch items where `isAvailable: true` | — |
| `POST` | `/api/menu/add` | Add menu item with optional image | Uses `multer` + `CloudinaryStorage` (`menu-items` folder; `jpg`, `png`, `jpeg`, `webp`) |
| `PATCH` | `/api/menu/:id/availability` | Toggle `isAvailable` flag | — |

### Orders (`/api/orders` — `routes/order.js`)
| Method | Endpoint | Purpose | Side Effects |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/orders` | Submit new customer order | Sets table status to `OCCUPIED`; emits `order-recieved` to `"kitchen"` & `"cashier"`, and `order-status-updated` to table room |
| `PATCH` | `/api/orders/:id/status` | Update order status | Emits `status-changed` to `"kitchen"`, `"cashier"`, and `table:${tableId}` |
| `GET` | `/api/orders/active` | Fetch active KDS queue (`PENDING`, `CONFIRMED`, `PREPARING`, `READY`, `SERVED`) | Populates `tableId`, sorted FIFO (`createdAt: 1`) |

### Billing (`/api/bills` — `routes/bill.js`)
| Method | Endpoint | Purpose | Side Effects |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/bills/generate` | Generate bill for a table's `SERVED` order | Calculates 5% tax & `grandTotal`, creates `Bill`, sets table status to `BILLING`, emits `bill-generated` (`cashier`) & `bill-received` (`table:${tableId}`) |
| `GET` | `/api/bills/table/:tableId` | Fetch active unpaid bill for a table | — |
| `POST` | `/api/bills/:id/pay` | Finalize payment | Marks `Bill` paid (`isPaid: true`, `paidAt`), sets `Order` to `COMPLETED`, sets `Table` to `DIRTY`, emits `bill-paid` (`cashier`) & `checkout-complete` (`table:${tableId}`) |

---

## 6. Security & QR Verification Flow

1. **QR Generation (`backend/utils/qr.js`)**:
   - Signs each `tableId` with HMAC-SHA256 using `process.env.SECRET_KEY`.
   - Embeds the signature in the URL: `${FRONTEND_URL}/table/${tableId}?sig=${signature}`.
2. **Customer Session Verification**:
   - Scanning the QR code opens `QRMenuPage` (`/table/:tableId?sig=...`).
   - The frontend posts `{ tableId, signature }` to `/api/auth/customer-session`.
   - The server recalculates the HMAC and issues a 3-hour `CUSTOMER` JWT stored in `localStorage` alongside `role` and `tableId`.
3. **Frontend Route Guards (`components/ProtectedRoute.jsx`)**:
   - `ProtectedRoute`: Checks `localStorage` `token` and `role` against `allowedRoles`. Customers (`role === "CUSTOMER"`) see an **Access Denied** screen; unauthenticated or unauthorized users see a blurred `AdminDashboard` with a **Session Expired** prompt and modal `StaffLogin`.
   - `GuestRoute`: Redirects authenticated staff (`ADMIN`, `KITCHEN`, `CASHIER`) to their role dashboard and blocks `CUSTOMER` sessions from `/staff-login`.
4. **Backend Middleware Files (`backend/middlewares/`)**:
   - `verifyAdmin.js` (checks `Bearer` JWT and `role === "ADMIN"`) and `verifyQR.js` (checks `tableId` and `signature` in request body) are defined as middleware modules, though they are not currently mounted on the Express route handlers (customer QR verification is performed inline inside `POST /api/auth/customer-session`).

---

## 7. Frontend Routing & Component Architecture

### Route Map (`src/App.jsx`)
| Path | Access Guard | Component | Primary Responsibilities |
| :--- | :--- | :--- | :--- |
| `/` | Public | `Home` | Restaurant showcase, signature dishes, testimonials |
| `/menu` | Public | `MenuPage` | Searchable, category-filtered view of available dishes |
| `/table/:tableId` | Public (QR sig verified) | `QRMenuPage` | Customer menu, cart, order placement, live status modal, bill request |
| `/staff-login` | `GuestRoute` | `StaffLogin` | Staff login page (also rendered as modal inside `ProtectedRoute`) |
| `/admin` | `ProtectedRoute(["ADMIN"])` | `AdminDashboard` | Navigation cards to Menu, Tables, Staff (Analytics placeholder) |
| `/admin/tables` | `ProtectedRoute(["ADMIN"])` | `AdminQRPanel` | Create tables, generate/regenerate QR codes, print table QR cards |
| `/admin/menu` | `ProtectedRoute(["ADMIN"])` | `AdminMenuManager` | Create dishes with image upload and toggle availability |
| `/admin/register-staff` | `ProtectedRoute(["ADMIN"])` | `StaffRegister` | Register `ADMIN`/`KITCHEN`/`CASHIER` accounts & view staff list |
| `/kitchen` | `ProtectedRoute(["KITCHEN", "ADMIN"])` | `KDSDashboard` | FIFO ticket board with elapsed-time color coding (>10m amber, >15m red) and status progression |
| `/cashier` | `ProtectedRoute(["CASHIER", "ADMIN"])` | `CahierDashboard` | Color-coded floor map, bill generation, payment finalization, mark `DIRTY` tables `VACANT` |

### State Management (`Context/POSState.jsx`)
`POSState` wraps the entire app in `App.jsx`, instantiating a single shared `socket` (`io(import.meta.env.VITE_BACKEND_URL)`) and exposing state + async API helpers via `POSContext`:
- **State**: `tables`, `menuItem`, `availableMenuItem`, `tickets`, `activeBill`, `staffList`, `verified`, `loadingId`, `loading`.
- **Actions**: `fetchTables`, `createTable`, `generateQrForTable`, `updateTableStatus`, `fetchMenuItems`, `fetchAvailableMenuItems`, `addMenuItem`, `toggleAvailability`, `verifyCustomerSession`, `placeOrder`, `fetchActiveOrders`, `updateOrderStatus`, `generateBill`, `fetchActiveBill`, `payBill`, `joinRoom`, `fetchStaff`.

---

## 8. Real-Time Workflows & Lifecycles

### Socket.io Rooms
Clients join logical rooms on mount by emitting `join-room`:
- `"kitchen"` — joined by `KDSDashboard`
- `"cashier"` — joined by `CahierDashboard`
- `"table:<tableId>"` — joined by `QRMenuPage`

### End-to-End Dining Sequence

```mermaid
sequenceDiagram
    actor Customer
    participant QR as QRMenuPage
    participant API as Express API & Socket.io
    participant KDS as KDSDashboard
    participant Cashier as CahierDashboard

    Customer->>QR: Scans Table QR (/table/:id?sig=...)
    QR->>API: POST /api/auth/customer-session
    API-->>QR: Customer JWT (3h) + emits join-room("table:<id>")

    Customer->>QR: Submits cart items
    QR->>API: POST /api/orders
    Note over API: Table status -> OCCUPIED<br/>Order status -> PENDING
    API-->>KDS: emit("order-recieved")
    API-->>Cashier: emit("order-recieved")

    KDS->>API: PATCH /api/orders/:id/status (CONFIRMED -> PREPARING -> READY -> SERVED)
    API-->>KDS: emit("status-changed")
    API-->>Cashier: emit("status-changed")
    API-->>QR: emit("status-changed")

    Customer->>QR: Selects payment method & clicks "Pay the Bill"
    QR->>API: POST /api/bills/generate
    Note over API: 5% tax calculated<br/>Table status -> BILLING
    API-->>Cashier: emit("bill-generated")
    API-->>QR: emit("bill-received")

    Cashier->>API: POST /api/bills/:id/pay
    Note over API: Bill isPaid -> true<br/>Order -> COMPLETED<br/>Table -> DIRTY
    API-->>Cashier: emit("bill-paid")
    API-->>QR: emit("checkout-complete")

    Cashier->>API: POST /api/tables/:id/status (VACANT)
    API-->>Cashier: emit("table-status-updated")
```

### State Transitions
- **Order Status**: `PENDING` → `CONFIRMED` → `PREPARING` → `READY` → `SERVED` → `COMPLETED` (or `CANCELLED` in schema).
- **Table Status**: `VACANT` → `OCCUPIED` (on order creation) → `BILLING` (on bill generation) → `DIRTY` (on payment) → `VACANT` (manually reset by Cashier).

---

## 9. Environment & Configuration

### Backend (`backend/.env`)
- `PORT` — HTTP server port (defaults to `3000` if unset in `httpServer.listen`)
- `MONGO_URI` — MongoDB connection string
- `JWT_SECRET` — Secret used to sign and verify staff/customer JWTs
- `SECRET_KEY` — Secret used by `utils/qr.js` for HMAC-SHA256 QR signatures
- `FRONTEND_URL` — Allowed CORS origin and base URL embedded in generated QR codes
- `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` — Cloudinary credentials for menu images

### Frontend (`restaurant-pos-frontend/.env`)
- `VITE_BACKEND_URL` — Base URL for REST requests and the Socket.io connection

---

## 10. Observed Implementation Notes

- **Socket Event / Room Name Mismatches**:
  - `backend/routes/order.js` emits `"order-recieved"` (spelling `recieved`) and `"table: ${tableId}"` (with a space), whereas `POSState.jsx` listens for `"order-received"` and `QRMenuPage.jsx` joins `"table:${tableId}"` (without a space).
  - `backend/routes/bill.js` emits `"bill-paid"` to `"cashier"`, whereas `POSState.jsx` listens for `"payment-completed"`.
  - `POSState.jsx` emits `"update-order-status"` over Socket.io after `PATCH /api/orders/:id/status`, though `backend/server.js` only registers `"join-room"` and `"disconnect"` listeners (broadcasting is triggered directly by the REST route).
- **Unmounted Middleware & Route Typos**:
  - `backend/middlewares/verifyAdmin.js` and `backend/middlewares/verifyQR.js` are not currently applied to route definitions in `routes/`. Additionally, `verifyAdmin.js` mixes parameter name `resizeBy` with `res.status(...)`, `verifyQR.js` imports `../utils/qr` without `.js` and lacks `return` before error responses, and `routes/table.js` line 27 uses `res.status(400).josn(...)`.
- **Frontend Navigation Links**:
  - `Navbar.jsx` reads `const { role } = context` (which is not provided by `POSState`), falling back to `localStorage.getItem("role")`.
  - `Navbar.jsx` and `Home.jsx` contain links to `/about` and `/reservations`, which do not have registered routes in `App.jsx`.
