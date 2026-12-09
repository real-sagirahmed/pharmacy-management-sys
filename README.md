# s7 Drug House — Enterprise Pharmacy Management System

A full-stack, multi-tenant **Enterprise Pharmacy Management System** built with **ASP.NET Core 8 Web API**, **Entity Framework Core 8**, **Microsoft SQL Server**, and **Angular 19**. Designed to handle end-to-end pharmacy operations including POS billing, FIFO batch & expiry tracking, procurement (GRN), financial reporting, and role-based access control.

---

## Live Demo & Walkthrough

| Resource | Link / Details |
| :--- | :--- |
| **Live Application** | [https://pharmacymsys.runasp.net/](https://pharmacymsys.runasp.net/) |
| **Demo Credentials** | Username: `liveDemo` &nbsp;\|&nbsp; Password: `liveDemo@123` |
| **Video Walkthrough** | [Watch on YouTube](https://www.youtube.com/watch?v=hpwOlwJm6-E) |
| **Developer Portfolio** | [https://sagirahmed.com/](https://sagirahmed.com/) |

---

## System Architecture

```mermaid
flowchart LR
    UI["Angular 19 SPA (PrimeNG, TailwindCSS, Chart.js, jsPDF)"] -->|"HTTPS + HttpOnly JWT Cookie"| API["ASP.NET Core 8 Web API (20 Controllers)"]
    API --> Tenant["Scoped Tenant & Branch Context"]
    API --> Auth["ASP.NET Identity + JWT RBAC"]
    API --> Services["Repositories & Domain Services"]
    Services -->|"EF Core 8 + Retry Policy (5x / 30s)"| DB[("Microsoft SQL Server")]
    Services --> SMTP["SMTP Email Service"]
```

---

## Key Features

- **Multi-Tenant & Multi-Branch Isolation:** Request-scoped `ITenantContextService` resolves `TenantId` and `BranchId` per HTTP request to ensure strict data isolation across branches and tenants.
- **POS & Sales Workflow:** Fast Point-of-Sale billing with **Sale Hold** workflow, payment tracking, and **FIFO (First-In, First-Out)** batch-wise stock deduction.
- **Inventory & Procurement (GRN):** Real-time medicine stock management with automated Goods Received Note (GRN) processing, supplier/party ledgers, and batch-wise expiry monitoring.
- **Financial & Operational Reporting:** 10+ dynamic reports (Profit/Loss, Sales Summary, Stock & Expiry reports) with interactive **Chart.js** visualizations and client-side **PDF export (`jsPDF` + `jsPDF-AutoTable`)**.
- **Security & RBAC:**
  - **ASP.NET Core Identity** with **JWT Bearer Authentication** transmitted securely via **`HttpOnly` cookie (`auth_token`)** to reduce XSS token exposure.
  - Granular **Role-Based Access Control (RBAC)** across `SystemAdmin`, `Admin`, `Manager`, and `Cashier` roles.
- **Data Integrity & Resilience:**
  - Automated **Audit Trails** tracking critical inventory and financial operations.
  - **SQL Server Execution Strategy (`EnableRetryOnFailure`)** configured for transient fault resilience (up to 5 retries, 30s max delay).
  - Automatic EF Core database migration and role/admin seeding on startup.
- **Master Data & Global Search:** Dedicated master-data management (Generics, Categories, Manufacturers, Dosage Forms, Strengths, UOMs, Taxes, Usage Indications) and unified `GlobalSearchService`.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | C#, .NET 8, ASP.NET Core 8 Web API, Entity Framework Core 8, ASP.NET Core Identity, Swashbuckle (Swagger) |
| **Database** | Microsoft SQL Server (EF Core Code-First Migrations, SQL Retry Policies) |
| **Frontend** | Angular 19, TypeScript 5.7, PrimeNG 19, TailwindCSS 4, Angular Material 19, Lucide Icons |
| **Analytics & PDF** | Chart.js 4.5, jsPDF 4, jsPDF-AutoTable 5 |
| **Security & Auth** | JWT Bearer (Cookie-based `auth_token`), Role-Based Access Control (RBAC), CORS Policy |
| **DevOps & Hosting** | GitHub Actions CI/CD (`.github/workflows`), IIS (`web.config`), RunASP.NET |

---

## Project Structure

```text
pharmacy-management-sys/
├── Controllers/          # 20 REST API Controllers (Auth, Sales, Purchases, Reports, Tenants, Branches, etc.)
├── Data/                 # ApplicationDbContext & Design-Time DbContext Factory
├── DTOs/                 # Request & Response Data Transfer Objects
├── Filters/              # Action & Exception Filters
├── Migrations/           # EF Core SQL Server Migrations
├── Models/               # Domain Entities & Identity Models
├── Repositories/         # Data Access Repositories (Sales, Purchases, Payments, Reports, Medicines, Master Data)
├── Services/             # TenantContextService, UserManagementService, GlobalSearchService, EmailService
├── frontend/             # Angular 19 Single Page Application
├── Program.cs            # DI, SQL Server Retry Policy, Cookie-JWT Auth, Auto-Migration & Role Seeding
└── appsettings.json      # Template configuration (secrets excluded via placeholders)
```

---

## Core API Modules

- **Auth & Administration:** `/api/auth`, `/api/users`, `/api/tenants`, `/api/branches`
- **Inventory & Master Data:** `/api/medicines`, `/api/generics`, `/api/categories`, `/api/manufacturers`, `/api/dosageforms`, `/api/commonstrengths`, `/api/uoms`, `/api/taxes`, `/api/usefor`
- **Operations & Finance:** `/api/purchases`, `/api/sales`, `/api/payments`, `/api/suppliers`, `/api/parties`
- **Analytics & Search:** `/api/reports`, `/api/search`, `/health`

---

## Local Development Setup

### Prerequisites
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js 20+](https://nodejs.org/) & Angular CLI (`@angular/cli` 19)
- Microsoft SQL Server (LocalDB, Express, or Developer Edition)

### 1. Clone the Repository
```bash
git clone https://github.com/real-sagirahmed/pharmacy-management-sys.git
cd pharmacy-management-sys
```

### 2. Configure Local Secrets (`appsettings.Development.json`)
Create an `appsettings.Development.json` file in the root directory (this file is gitignored):

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=PharmacyDb;Trusted_Connection=True;TrustServerCertificate=True;"
  },
  "Jwt": {
    "Key": "YOUR_STRONG_32_CHAR_MINIMUM_JWT_SECRET_KEY",
    "Issuer": "PharmacyApi",
    "Audience": "PharmacyFrontend"
  },
  "SystemAdminSeed": {
    "FullName": "System Administrator",
    "UserName": "SystemAdmin",
    "Email": "sysadmin@s7pharmacy.com",
    "Password": "YourStrongPassword@123"
  }
}
```

### 3. Run the Backend API (.NET 8)
Database migrations and default roles (`SystemAdmin`, `Admin`, `Manager`, `Cashier`) are applied automatically on startup:
```bash
dotnet restore
dotnet run
```
Swagger UI will be available in Development mode at `https://localhost:<port>/swagger`.

### 4. Run the Frontend (Angular 19)
```bash
cd frontend
npm install
npm start
```
Open `http://localhost:4200` in your browser.

---

## Author

**Sagir Ahmed**  
- Portfolio: [https://sagirahmed.com/](https://sagirahmed.com/)  
- LinkedIn: [https://www.linkedin.com/in/real-sagirahmed](https://www.linkedin.com/in/real-sagirahmed)  
- GitHub: [https://github.com/real-sagirahmed](https://github.com/real-sagirahmed)
