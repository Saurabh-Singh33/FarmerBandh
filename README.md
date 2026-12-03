# FarmerBandh

FarmerBandh is a full-stack agriculture marketplace that connects farmers directly with buyers. It provides role-based workflows for buyers, farmers, and administrators, including marketplace discovery, cart and checkout, order lifecycle management, price negotiations, reviews, disputes, seller analytics, verification, payouts, notifications, mandi price comparison, and a support chatbot.

## Features

### Buyer

- Browse and search agricultural products
- View product and public farmer details
- Manage a cart and delivery addresses
- Place and track orders
- Negotiate prices with farmers
- Save preferred farmers
- Submit reviews
- Request returns or raise disputes
- Receive notifications

### Farmer

- Create and manage product listings
- Manage seller profile, settings, and bank details
- Process orders and update delivery status
- Respond to negotiations
- Request account verification
- Review payouts and sales analytics
- Handle returns and disputes

### Administrator

- Manage users and farmer accounts
- Review farmer verification requests
- Moderate listings and featured products
- Manage orders, disputes, refunds, coupons, and payouts
- Configure platform settings
- View reports and administrative activity logs

## Tech Stack

| Area | Technologies |
| --- | --- |
| Frontend | React 18, Vite 6, React Router, Axios, Context API, Lucide React |
| Backend | .NET 10, ASP.NET Core Web API, Entity Framework Core 9 |
| Database | MySQL 8 with Pomelo EF Core provider |
| Authentication | JWT access tokens, refresh tokens, and BCrypt password hashing |
| API documentation | Swagger/OpenAPI |
| Architecture | Clean Architecture across API, Application, Domain, and Infrastructure projects |

## Project Structure

```text
FarmerBandh/
├── Client/                         # React and Vite frontend
│   ├── public/
│   └── src/
│       ├── components/
│       ├── context/
│       ├── pages/
│       ├── routes/
│       ├── services/
│       └── utils/
├── Server/
│   └── src/
│       ├── FarmerBandh.API/        # HTTP controllers and application startup
│       ├── FarmerBandh.Application/# DTOs, services, validators, and interfaces
│       ├── FarmerBandh.Domain/     # Domain entities
│       └── FarmerBandh.Infrastructure/
│           ├── Data/               # EF Core context and configuration
│           ├── Migrations/         # Database migrations
│           ├── Repositories/       # Data-access implementations
│           └── Services/           # Infrastructure services
├── FarmerBandh.slnx
└── .env                            # Local environment values; intentionally ignored
```

## Prerequisites

- .NET SDK 10
- Node.js 18 or newer
- MySQL 8
- Git

## Local Setup

### 1. Clone the repository

```powershell
git clone https://github.com/Saurabh-Singh33/FarmerBandh.git
cd FarmerBandh
```

### 2. Create and start the MySQL database

Start MySQL on port `3307`, then create the database:

```sql
CREATE DATABASE FarmerBandhDb;
```

The default local connection used by the project is:

```text
Server=localhost;Port=3307;Database=FarmerBandhDb;User Id=root;Password=<your-password>
```

### 3. Configure environment variables

Create a `.env` file in the repository root. This file is ignored by Git.

```dotenv
DB_CONNECTION_STRING=Server=localhost;Port=3307;Database=FarmerBandhDb;User Id=root;Password=your_password

JWT_KEY=replace-with-a-long-random-secret
JWT_ISSUER=FarmerBandh
JWT_AUDIENCE=FarmerBandhClient
JWT_ACCESS_TOKEN_MINUTES=60
JWT_REFRESH_TOKEN_DAYS=7

VITE_API_BASE_URL=http://localhost:5000/api/v1

ADMIN_EMAIL=admin@farmerbandh.com
ADMIN_PASSWORD=replace-with-a-strong-password

OPENROUTER_API_KEY=
OPENROUTER_MODEL=minimax/minimax-m3.1-flash:free

ADMIN_NOTIFICATION_EMAIL=
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=
SMTP_PASS=
SMTP_ENABLE_SSL=true
SMTP_FROM_EMAIL=
SMTP_FROM_NAME=FarmerBandh Operations Desk
```

Never commit real passwords, API keys, SMTP credentials, or JWT signing secrets. If an exposed credential is ever committed, rotate it immediately.

The backend loads `.env` automatically. It also falls back to `appsettings.json` / `appsettings.Development.json` for values that are not present as environment variables.

### 4. Apply database migrations

Install the EF Core command-line tool if needed:

```powershell
dotnet tool install --global dotnet-ef
```

Run the migration from the API directory:

```powershell
cd Server\src\FarmerBandh.API
dotnet ef database update --project ..\FarmerBandh.Infrastructure --startup-project .
```

If migrations are already applied in an existing local database, this command will report that no further changes are required.

### 5. Start the backend

From `Server/src/FarmerBandh.API`:

```powershell
dotnet restore
dotnet run
```

The API is configured for `http://localhost:5000`. In Development mode:

- API: `http://localhost:5000`
- Swagger: `http://localhost:5000/swagger`

The database seeder runs during Development startup and creates initial data when available.

### 6. Start the frontend

Open a second terminal:

```powershell
cd Client
npm install
npm run dev
```

Vite starts the frontend on `http://localhost:5173` and proxies no routes; requests use `VITE_API_BASE_URL`.

## Build and Verification

Build the complete solution:

```powershell
dotnet build .\FarmerBandh.slnx
```

Build the frontend:

```powershell
cd Client
npm run build
npm run preview
```

## API Notes

- REST routes are grouped under `/api/v1`
- JWT-protected endpoints require:

  ```text
  Authorization: Bearer <access-token>
  ```

- Swagger is enabled in Development mode
- Static product uploads are served from the API's `wwwroot/uploads/products` directory

## Current Integration Status

| Area | Status |
| --- | --- |
| Authentication and role authorization | Implemented |
| Marketplace and cart | Implemented |
| Orders and status history | Implemented |
| Negotiations and reviews | Implemented |
| Returns, refunds, and disputes | Implemented |
| Farmer verification and payouts | Implemented |
| Notifications | Implemented |
| Mandi price comparison | Implemented |
| Chatbot | Implemented with configurable OpenRouter integration |
| SMTP contact delivery | Configurable; requires valid SMTP credentials |
| Payment gateway | Not implemented |
| External SMS/email notification workflows | Limited or not implemented |
| Real-time WebSocket updates | Not implemented |

## Security Notes

The application includes JWT authentication, refresh tokens, role-protected routes, password hashing, server-side validation, CORS configuration, and administrative activity logging. Before production deployment, also configure HTTPS, restrictive CORS origins, production-grade secrets, database least-privilege access, rate limiting, secure cookie/token handling as appropriate, and centralized logging.

## License

Copyright 2026 Saurabh Singh Rathore. All rights reserved.

No license granting reuse, redistribution, modification, sublicensing, or commercial use is provided by this repository. Obtain written permission from the copyright holder before using the source outside this project.
