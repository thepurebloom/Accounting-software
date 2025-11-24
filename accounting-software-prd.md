# Product Requirements Document (PRD)
## Business Accounting Software

---

## Document Information
- **Version**: 1.0
- **Last Updated**: November 13, 2025
- **Product Name**: [Your Business Name] Accounting Software
- **Document Owner**: Product Team

---

## Table of Contents
1. [Executive Summary](#1-executive-summary)
2. [Product Overview](#2-product-overview)
3. [Target Users](#3-target-users)
4. [Core Features & Requirements](#4-core-features--requirements)
5. [Technical Architecture](#5-technical-architecture)
6. [Database Schema](#6-database-schema)
7. [User Roles & Permissions](#7-user-roles--permissions)
8. [User Interface & Experience](#8-user-interface--experience)
9. [Security & Compliance](#9-security--compliance)
10. [Development Phases](#10-development-phases)
11. [Success Metrics](#11-success-metrics)
12. [Future Enhancements](#12-future-enhancements)

---

## 1. Executive Summary

### 1.1 Purpose
Develop a comprehensive, cloud-based accounting software solution to manage financial operations for small to medium-sized businesses. The software will streamline income tracking, expense management, client/project management, and financial reporting.

### 1.2 Goals
- Centralize all financial data in one secure platform
- Automate recurring financial processes
- Provide real-time financial insights through dashboards and reports
- Ensure tax compliance and simplified tax filing
- Enable multi-user collaboration with role-based access

### 1.3 Success Criteria
- Reduce manual accounting work by 70%
- Generate financial reports in under 2 seconds
- Achieve 99.9% uptime
- User adoption rate of 90% within first month

---

## 2. Product Overview

### 2.1 Problem Statement
Current financial management involves:
- Multiple disconnected spreadsheets
- Manual data entry prone to errors
- Difficulty tracking cash flow in real-time
- Time-consuming report generation
- Lack of visibility into business financial health

### 2.2 Solution
A unified web-based accounting platform that provides:
- Automated transaction recording
- Real-time financial dashboards
- Intelligent categorization of expenses
- Client/project-based financial tracking
- Comprehensive reporting and analytics
- Multi-user access with permissions

### 2.3 Key Differentiators
- Project-centric accounting (linking all transactions to specific clients/projects)
- Subscription tracking integrated with income management
- Modern, intuitive interface
- Real-time collaboration
- Built-in tax calculation and reporting

---

## 3. Target Users

### 3.1 Primary Users
1. **Business Owners**
   - Need: Overall financial visibility, profit/loss insights, tax planning
   - Usage: Daily dashboard review, monthly reports, strategic decisions

2. **Accountants/Bookkeepers**
   - Need: Transaction recording, reconciliation, report generation
   - Usage: Daily transaction entry, weekly reconciliation, monthly closing

3. **Staff Members**
   - Need: Expense submission, time tracking, invoice viewing
   - Usage: Weekly expense reports, project time logging

### 3.2 Secondary Users
1. **Clients**
   - Need: Invoice viewing, payment history
   - Usage: Occasional portal access for invoices

2. **Auditors/Tax Consultants**
   - Need: Read-only access to financial reports
   - Usage: Quarterly/annual report review

---

## 4. Core Features & Requirements

### 4.1 User Management & Authentication

#### 4.1.1 User Registration & Login
- **Must Have**:
  - Email/password authentication
  - Email verification
  - Password reset functionality
  - Session management with auto-logout
  
- **Should Have**:
  - Two-factor authentication (2FA)
  - Social login (Google, Microsoft)
  - Remember device option

#### 4.1.2 User Roles
| Role | Description | Access Level |
|------|-------------|--------------|
| Owner | Business owner, full access | All features, all data |
| Admin | Accountant/Manager | All features, all data except user deletion |
| Staff | Employee | Limited to assigned projects, expense submission |
| Client | External customer | Read-only access to own invoices/projects |
| Auditor | External reviewer | Read-only access to reports |

#### 4.1.3 Profile Management
- Personal information (name, email, phone, address)
- Profile picture upload
- Role and permission display
- Activity log (last login, recent actions)

---

### 4.2 Personal Ledgers

#### 4.2.1 Ledger Types
1. **Owner Ledger**
   - Capital contributions
   - Drawings/withdrawals
   - Profit distributions
   - Equity tracking

2. **Staff Ledger**
   - Salary payments
   - Bonuses and incentives
   - Expense reimbursements
   - Advance payments
   - Loan tracking

3. **Client Ledger**
   - Invoices sent
   - Payments received
   - Outstanding balances
   - Credit notes
   - Payment history

#### 4.2.2 Ledger Features
- **Must Have**:
  - Transaction history with filters (date, type, amount)
  - Current balance display
  - Search functionality
  - Transaction categorization
  - Notes/comments on entries
  - Export to CSV/PDF

- **Should Have**:
  - Aging analysis (for clients)
  - Payment reminders
  - Recurring entries
  - Batch operations

---

### 4.3 Income Tracking

#### 4.3.1 Income Sources
- Client payments
- Subscription revenue
- Interest income
- Other income sources

#### 4.3.2 Income Entry
- **Required Fields**:
  - Date
  - Amount
  - Source (client/project)
  - Category
  - Payment method (cash, bank transfer, card, etc.)
  - Description

- **Optional Fields**:
  - Invoice reference
  - Tax amount
  - Recurring flag
  - Tags
  - Attachments (receipts, confirmations)

#### 4.3.3 Features
- **Must Have**:
  - Manual income entry
  - Link income to invoices
  - Link income to specific projects
  - Mark as received/pending
  - Partial payment tracking
  - Multi-currency support (base currency + conversions)

- **Should Have**:
  - Recurring income automation
  - Bank integration for auto-import
  - Payment gateway integration
  - Income forecasting

---

### 4.4 Expense Tracking

#### 4.4.1 Expense Categories
**Default Categories** (customizable):
- Salaries & Wages
- Rent & Utilities
- Office Supplies
- Marketing & Advertising
- Travel & Transportation
- Software & Subscriptions
- Professional Services
- Taxes & Licenses
- Equipment & Maintenance
- Miscellaneous

#### 4.4.2 Expense Entry
- **Required Fields**:
  - Date
  - Amount
  - Category
  - Vendor/Payee
  - Payment method
  - Description

- **Optional Fields**:
  - Project/client allocation
  - Tax deductible flag
  - Billable to client flag
  - Receipt attachment
  - Tags
  - Reimbursement flag

#### 4.4.3 Features
- **Must Have**:
  - Manual expense entry
  - Receipt upload and storage
  - Expense categorization with custom categories
  - Expense approval workflow (for staff expenses)
  - Reimbursement tracking
  - Split expenses across projects

- **Should Have**:
  - OCR for receipt scanning
  - Recurring expense automation
  - Mileage tracking
  - Credit card integration
  - Expense policy enforcement

---

### 4.5 Project & Client Management

#### 4.5.1 Client Information
- **Basic Details**:
  - Client name
  - Contact person
  - Email, phone
  - Address
  - Tax ID/Registration number
  - Payment terms (net 15, 30, 60 days)
  - Currency preference

- **Financial Details**:
  - Credit limit
  - Current balance
  - Total billed
  - Total paid
  - Outstanding invoices

#### 4.5.2 Project Management
- **Project Details**:
  - Project name
  - Client association
  - Start and end dates
  - Project status (active, completed, on hold, cancelled)
  - Project budget
  - Project description

- **Project Financials**:
  - Income linked to project
  - Expenses linked to project
  - Profit margin
  - Budget vs actual
  - Time tracked (if applicable)

#### 4.5.3 Features
- **Must Have**:
  - Create/edit/delete clients and projects
  - Link transactions to projects
  - Project profitability reports
  - Client payment history
  - Search and filter functionality

- **Should Have**:
  - Project templates
  - Client portal access
  - Project milestones
  - Time tracking per project
  - Project notes and documents

---

### 4.6 Subscription Management

#### 4.6.1 Subscription Tracking
- **Subscription Details**:
  - Service name
  - Provider
  - Cost
  - Billing frequency (monthly, quarterly, annual)
  - Start date
  - Renewal date
  - Auto-renewal status
  - Payment method
  - Category (software, service, etc.)

#### 4.6.2 Features
- **Must Have**:
  - Add/edit/cancel subscriptions
  - Upcoming renewal notifications
  - Cost summary (monthly/annual total)
  - Link to expense transactions
  - Active/inactive status

- **Should Have**:
  - Renewal reminders (email/in-app)
  - Cost optimization suggestions
  - Usage tracking
  - Subscription comparison
  - Free trial tracking

---

### 4.7 Invoicing & Billing

#### 4.7.1 Invoice Creation
- **Invoice Elements**:
  - Invoice number (auto-generated)
  - Client details
  - Invoice date
  - Due date
  - Line items (description, quantity, rate, amount)
  - Subtotal
  - Tax calculation
  - Discount
  - Total amount
  - Payment terms
  - Notes/terms & conditions

#### 4.7.2 Invoice Templates
- Professional templates (3-5 designs)
- Company logo upload
- Custom branding (colors, fonts)
- Template preview

#### 4.7.3 Invoice Management
- **Must Have**:
  - Create, edit, delete invoices
  - Invoice status (draft, sent, paid, overdue, cancelled)
  - Send invoice via email
  - Download PDF
  - Record payments against invoices
  - Partial payment tracking
  - Credit notes/refunds

- **Should Have**:
  - Recurring invoices
  - Invoice reminders (automated)
  - Online payment links
  - Invoice approval workflow
  - Batch invoicing
  - Invoice aging report

---

### 4.8 Tax Management

#### 4.8.1 Tax Configuration
- Tax types (VAT, GST, Sales Tax, Income Tax, etc.)
- Multiple tax rates
- Tax applicability rules
- Tax exemptions

#### 4.8.2 Tax Calculation
- **Must Have**:
  - Automatic tax calculation on invoices
  - Tax on expenses (input tax)
  - Tax collected (output tax)
  - Net tax payable calculation
  - Tax category assignment

- **Should Have**:
  - Multi-jurisdiction tax handling
  - Tax rate changes over time
  - Tax holidays/exemptions

#### 4.8.3 Tax Reporting
- Tax summary reports (monthly, quarterly, annual)
- Tax by category
- Input vs output tax
- Tax filing reminders
- Export tax reports for filing

---

### 4.9 Financial Management Features

#### 4.9.1 Bank Reconciliation
- **Must Have**:
  - Manual transaction matching
  - Unmatched transaction list
  - Reconciliation status tracking
  - Reconciliation reports

- **Should Have**:
  - Bank feed integration
  - Auto-matching algorithms
  - Bulk reconciliation

#### 4.9.2 Payment Management
- Payment reminders (automated emails)
- Payment status tracking
- Multiple payment methods
- Payment receipt generation
- Partial payment allocation

#### 4.9.3 Cash Flow Management
- Cash inflow tracking
- Cash outflow tracking
- Current cash position
- Cash flow projections (30, 60, 90 days)
- Cash flow statements

#### 4.9.4 Multiple Currency Support
- Base currency selection
- Multi-currency transactions
- Exchange rate management
- Currency conversion reports
- Unrealized gain/loss calculation

---

### 4.10 Reporting & Analytics

#### 4.10.1 Dashboard
**Key Metrics Display**:
- Total income (today, week, month, year)
- Total expenses (today, week, month, year)
- Net profit/loss
- Outstanding receivables
- Outstanding payables
- Cash balance
- Top clients by revenue
- Top expense categories
- Recent transactions

**Visual Elements**:
- Income vs expense chart (line/bar)
- Expense breakdown (pie/donut chart)
- Revenue trend (area chart)
- Cash flow chart
- Quick action buttons

#### 4.10.2 Financial Reports

**Profit & Loss Statement**:
- Income section (by category)
- Expense section (by category)
- Net profit/loss
- Comparison with previous periods
- Budget vs actual
- Filters: date range, projects, categories

**Balance Sheet**:
- Assets (current, fixed)
- Liabilities (current, long-term)
- Equity
- Point-in-time snapshot
- Comparative balance sheet

**Cash Flow Statement**:
- Operating activities
- Investing activities
- Financing activities
- Net cash flow
- Opening and closing balance

**Accounts Receivable Report**:
- Outstanding invoices
- Aging analysis (0-30, 31-60, 61-90, 90+ days)
- Client-wise breakdown
- Overdue amounts

**Accounts Payable Report**:
- Outstanding bills
- Vendor-wise breakdown
- Payment due dates

**Expense Reports**:
- By category
- By project
- By staff member
- By vendor
- By date range

**Tax Reports**:
- Tax collected
- Tax paid
- Net tax payable
- Tax by category

**Project Reports**:
- Project profitability
- Budget vs actual
- Time and materials report
- Project comparison

#### 4.10.3 Custom Reports
- Report builder with filters
- Save custom report templates
- Schedule automated reports (email delivery)
- Export options (PDF, Excel, CSV)

#### 4.10.4 Report Features
- Date range selection
- Comparison mode (vs previous period, vs budget)
- Drill-down capability
- Print-friendly format
- Email/share reports
- Schedule recurring reports

---

### 4.11 User Access & Permissions

#### 4.11.1 Role-Based Access Control (RBAC)

**Owner Permissions**:
- All system access
- User management (add, edit, delete)
- Company settings
- All financial data access
- All reports
- Export data
- Delete transactions

**Admin Permissions**:
- All financial operations
- User management (add, edit only)
- Most reports
- Cannot delete other admins/owners
- Cannot access system settings

**Staff Permissions**:
- Submit expenses
- View assigned projects
- View own ledger
- Time tracking
- Limited dashboard access

**Client Permissions**:
- View own invoices
- View own projects
- View payment history
- Download invoices

**Auditor Permissions**:
- Read-only access to all reports
- Export reports
- No transaction creation/editing

#### 4.11.2 Access Control Features
- Permission matrix display
- Custom role creation
- Temporary access grants
- Access logs and audit trail
- IP-based restrictions (optional)

---

### 4.12 Audit Trail & History

#### 4.12.1 Activity Logging
Track all system activities:
- User login/logout
- Transaction creation, modification, deletion
- Invoice sent/paid
- Report generation
- Settings changes
- User permission changes

#### 4.12.2 Audit Trail Features
- Who, what, when, where details
- Before/after values for changes
- Filter by user, date, action type
- Export audit logs
- Retention period (minimum 7 years)

---

## 5. Technical Architecture

### 5.1 Technology Stack

#### Frontend
- **Framework**: Next.js 14+ (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Component Library**: shadcn/ui
- **Charts**: Recharts
- **Forms**: React Hook Form + Zod validation
- **State Management**: React Context API / Zustand
- **Date Handling**: date-fns

#### Backend & Database
- **Backend as a Service**: Supabase
- **Database**: PostgreSQL (via Supabase)
- **Authentication**: Supabase Auth
- **Storage**: Supabase Storage (for receipts, documents)
- **Real-time**: Supabase Realtime subscriptions
- **APIs**: Auto-generated REST & GraphQL APIs

#### Deployment & Infrastructure
- **Frontend Hosting**: Vercel
- **Backend**: Supabase Cloud
- **CDN**: Vercel Edge Network
- **Domain**: Custom domain with SSL

#### Development Tools
- **IDE**: Cursor (VS Code-based)
- **Version Control**: Git + GitHub
- **Package Manager**: npm/pnpm
- **Linting**: ESLint + Prettier
- **Testing**: Jest + React Testing Library (future)

### 5.2 Architecture Diagram

```
┌─────────────────────────────────────────────────────────┐
│                     Client Browser                       │
│                    (Next.js Frontend)                    │
└──────────────────────┬──────────────────────────────────┘
                       │
                       │ HTTPS
                       │
┌──────────────────────▼──────────────────────────────────┐
│                   Vercel Edge Network                    │
│                    (CDN + Routing)                       │
└──────────────────────┬──────────────────────────────────┘
                       │
                       │
        ┌──────────────┴──────────────┐
        │                             │
        ▼                             ▼
┌───────────────┐           ┌─────────────────┐
│  Next.js API  │           │    Supabase     │
│    Routes     │◄─────────►│   (Backend)     │
│  (Optional)   │           │                 │
└───────────────┘           │  • PostgreSQL   │
                            │  • Auth         │
                            │  • Storage      │
                            │  • Realtime     │
                            │  • Row Level    │
                            │    Security     │
                            └─────────────────┘
```

### 5.3 Security Architecture

#### 5.3.1 Authentication Flow
1. User enters credentials
2. Supabase Auth validates
3. JWT token issued (short-lived)
4. Token stored in httpOnly cookie
5. Token refreshed automatically
6. Session validated on each request

#### 5.3.2 Data Security
- **Encryption at Rest**: AES-256 (Supabase default)
- **Encryption in Transit**: TLS 1.3
- **Password Hashing**: bcrypt (Supabase default)
- **Row Level Security**: Database-level access control
- **API Security**: JWT validation, rate limiting

#### 5.3.3 Backup Strategy
- **Automated Backups**: Daily (Supabase)
- **Point-in-time Recovery**: Available
- **Backup Retention**: 30 days minimum
- **Manual Export**: Monthly full exports

---

## 6. Database Schema

### 6.1 Tables Overview

#### users (managed by Supabase Auth)
```sql
- id (uuid, primary key)
- email (text, unique)
- encrypted_password (text)
- email_confirmed_at (timestamp)
- created_at (timestamp)
- updated_at (timestamp)
```

#### profiles
```sql
- id (uuid, primary key, references auth.users)
- full_name (text)
- avatar_url (text)
- phone (text)
- address (text)
- role (enum: owner, admin, staff, client, auditor)
- company_id (uuid, references companies)
- created_at (timestamp)
- updated_at (timestamp)
```

#### companies
```sql
- id (uuid, primary key)
- name (text)
- email (text)
- phone (text)
- address (text)
- tax_id (text)
- logo_url (text)
- base_currency (text, default: 'USD')
- financial_year_start (date)
- created_at (timestamp)
- updated_at (timestamp)
```

#### clients
```sql
- id (uuid, primary key)
- company_id (uuid, references companies)
- name (text)
- email (text)
- phone (text)
- address (text)
- tax_id (text)
- payment_terms (integer, days)
- credit_limit (decimal)
- currency (text)
- status (enum: active, inactive)
- notes (text)
- created_by (uuid, references profiles)
- created_at (timestamp)
- updated_at (timestamp)
```

#### projects
```sql
- id (uuid, primary key)
- company_id (uuid, references companies)
- client_id (uuid, references clients)
- name (text)
- description (text)
- status (enum: active, completed, on_hold, cancelled)
- start_date (date)
- end_date (date)
- budget (decimal)
- created_by (uuid, references profiles)
- created_at (timestamp)
- updated_at (timestamp)
```

#### categories
```sql
- id (uuid, primary key)
- company_id (uuid, references companies)
- name (text)
- type (enum: income, expense)
- parent_id (uuid, references categories, nullable)
- is_system (boolean, default: false)
- created_at (timestamp)
- updated_at (timestamp)
```

#### income_transactions
```sql
- id (uuid, primary key)
- company_id (uuid, references companies)
- transaction_date (date)
- amount (decimal)
- currency (text)
- exchange_rate (decimal, default: 1)
- base_amount (decimal, calculated)
- source (text)
- category_id (uuid, references categories)
- client_id (uuid, references clients, nullable)
- project_id (uuid, references projects, nullable)
- invoice_id (uuid, references invoices, nullable)
- payment_method (enum: cash, bank_transfer, card, cheque, other)
- description (text)
- is_recurring (boolean, default: false)
- recurring_frequency (enum, nullable)
- tax_amount (decimal)
- notes (text)
- attachments (jsonb)
- status (enum: received, pending)
- created_by (uuid, references profiles)
- created_at (timestamp)
- updated_at (timestamp)
```

#### expense_transactions
```sql
- id (uuid, primary key)
- company_id (uuid, references companies)
- transaction_date (date)
- amount (decimal)
- currency (text)
- exchange_rate (decimal, default: 1)
- base_amount (decimal, calculated)
- vendor (text)
- category_id (uuid, references categories)
- project_id (uuid, references projects, nullable)
- payment_method (enum: cash, bank_transfer, card, cheque, other)
- description (text)
- is_recurring (boolean, default: false)
- recurring_frequency (enum, nullable)
- is_tax_deductible (boolean, default: true)
- tax_amount (decimal)
- is_billable (boolean, default: false)
- is_reimbursement (boolean, default: false)
- reimbursement_to (uuid, references profiles, nullable)
- reimbursement_status (enum, nullable)
- receipt_url (text)
- notes (text)
- tags (text[])
- status (enum: paid, pending, approved, rejected)
- approved_by (uuid, references profiles, nullable)
- approved_at (timestamp, nullable)
- created_by (uuid, references profiles)
- created_at (timestamp)
- updated_at (timestamp)
```

#### subscriptions
```sql
- id (uuid, primary key)
- company_id (uuid, references companies)
- service_name (text)
- provider (text)
- cost (decimal)
- currency (text)
- billing_frequency (enum: monthly, quarterly, semi_annual, annual)
- start_date (date)
- next_renewal_date (date)
- auto_renewal (boolean)
- payment_method (text)
- category_id (uuid, references categories)
- status (enum: active, cancelled, expired)
- notes (text)
- created_by (uuid, references profiles)
- created_at (timestamp)
- updated_at (timestamp)
```

#### invoices
```sql
- id (uuid, primary key)
- company_id (uuid, references companies)
- invoice_number (text, unique)
- client_id (uuid, references clients)
- project_id (uuid, references projects, nullable)
- invoice_date (date)
- due_date (date)
- subtotal (decimal)
- tax_amount (decimal)
- discount_amount (decimal)
- total_amount (decimal)
- paid_amount (decimal, default: 0)
- balance (decimal, calculated)
- currency (text)
- status (enum: draft, sent, paid, overdue, cancelled, partial)
- payment_terms (text)
- notes (text)
- terms_conditions (text)
- is_recurring (boolean, default: false)
- recurring_frequency (enum, nullable)
- sent_at (timestamp, nullable)
- paid_at (timestamp, nullable)
- created_by (uuid, references profiles)
- created_at (timestamp)
- updated_at (timestamp)
```

#### invoice_items
```sql
- id (uuid, primary key)
- invoice_id (uuid, references invoices)
- description (text)
- quantity (decimal)
- rate (decimal)
- amount (decimal, calculated)
- tax_rate (decimal)
- tax_amount (decimal, calculated)
- total (decimal, calculated)
- sort_order (integer)
- created_at (timestamp)
- updated_at (timestamp)
```

#### payments
```sql
- id (uuid, primary key)
- company_id (uuid, references companies)
- invoice_id (uuid, references invoices)
- payment_date (date)
- amount (decimal)
- payment_method (enum: cash, bank_transfer, card, cheque, other)
- reference_number (text)
- notes (text)
- created_by (uuid, references profiles)
- created_at (timestamp)
- updated_at (timestamp)
```

#### ledgers
```sql
- id (uuid, primary key)
- company_id (uuid, references companies)
- ledger_type (enum: owner, staff, client)
- related_id (uuid) -- references profiles.id or clients.id
- transaction_date (date)
- transaction_type (enum: debit, credit)
- amount (decimal)
- description (text)
- reference_type (text) -- income, expense, invoice, payment, etc.
- reference_id (uuid)
- balance (decimal, calculated)
- notes (text)
- created_by (uuid, references profiles)
- created_at (timestamp)
- updated_at (timestamp)
```

#### tax_rates
```sql
- id (uuid, primary key)
- company_id (uuid, references companies)
- name (text)
- rate (decimal)
- type (text) -- VAT, GST, Sales Tax, etc.
- is_default (boolean, default: false)
- effective_from (date)
- effective_to (date, nullable)
- created_at (timestamp)
- updated_at (timestamp)
```

#### audit_logs
```sql
- id (uuid, primary key)
- company_id (uuid, references companies)
- user_id (uuid, references profiles)
- action (text) -- create, update, delete, login, etc.
- table_name (text)
- record_id (uuid)
- old_values (jsonb, nullable)
- new_values (jsonb, nullable)
- ip_address (text)
- user_agent (text)
- created_at (timestamp)
```

### 6.2 Indexes
```sql
-- Performance indexes
CREATE INDEX idx_income_company_date ON income_transactions(company_id, transaction_date);
CREATE INDEX idx_expense_company_date ON expense_transactions(company_id, transaction_date);
CREATE INDEX idx_invoices_client ON invoices(client_id);
CREATE INDEX idx_invoices_status ON invoices(status);
CREATE INDEX idx_projects_client ON projects(client_id);
CREATE INDEX idx_ledgers_related ON ledgers(ledger_type, related_id);
CREATE INDEX idx_audit_logs_user ON audit_logs(user_id, created_at);
```

### 6.3 Row Level Security (RLS) Policies

RLS ensures users can only access data belonging to their company and appropriate to their role:

```sql
-- Example: Income transactions RLS
ALTER TABLE income_transactions ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view their company's income"
  ON income_transactions FOR SELECT
  USING (
    company_id IN (
      SELECT company_id FROM profiles WHERE id = auth.uid()
    )
  );

CREATE POLICY "Admins and owners can insert income"
  ON income_transactions FOR INSERT
  WITH CHECK (
    company_id IN (
      SELECT company_id FROM profiles 
      WHERE id = auth.uid() 
      AND role IN ('owner', 'admin')
    )
  );

-- Similar policies for all tables
```

---

## 7. User Roles & Permissions

### 7.1 Detailed Permission Matrix

| Feature | Owner | Admin | Staff | Client | Auditor |
|---------|-------|-------|-------|--------|---------|
| **Dashboard** |
| View dashboard | ✅ | ✅ | ✅ Limited | ✅ Limited | ✅ |
| Customize dashboard | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Income** |
| View all income | ✅ | ✅ | ❌ | ❌ | ✅ |
| Add income | ✅ | ✅ | ❌ | ❌ | ❌ |
| Edit income | ✅ | ✅ | ❌ | ❌ | ❌ |
| Delete income | ✅ | ⚠️ Own only | ❌ | ❌ | ❌ |
| **Expenses** |
| View all expenses | ✅ | ✅ | ⚠️ Own only | ❌ | ✅ |
| Add expenses | ✅ | ✅ | ✅ | ❌ | ❌ |
| Edit expenses | ✅ | ✅ | ⚠️ Own only | ❌ | ❌ |
| Delete expenses | ✅ | ⚠️ Own only | ❌ | ❌ | ❌ |
| Approve expenses | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Invoices** |
| View all invoices | ✅ | ✅ | ❌ | ⚠️ Own only | ✅ |
| Create invoices | ✅ | ✅ | ❌ | ❌ | ❌ |
| Edit invoices | ✅ | ✅ | ❌ | ❌ | ❌ |
| Delete invoices | ✅ | ✅ | ❌ | ❌ | ❌ |
| Send invoices | ✅ | ✅ | ❌ | ❌ | ❌ |
| Record payments | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Projects/Clients** |
| View all projects | ✅ | ✅ | ⚠️ Assigned | ⚠️ Own only | ✅ |
| Create projects | ✅ | ✅ | ❌ | ❌ | ❌ |
| Edit projects | ✅ | ✅ | ❌ | ❌ | ❌ |
| Delete projects | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Reports** |
| View P&L | ✅ | ✅ | ❌ | ❌ | ✅ |
| View balance sheet | ✅ | ✅ | ❌ | ❌ | ✅ |
| View cash flow | ✅ | ✅ | ❌ | ❌ | ✅ |
| View tax reports | ✅ | ✅ | ❌ | ❌ | ✅ |
| Export reports | ✅ | ✅ | ❌ | ⚠️ Own only | ✅ |
| **Users** |
| View users | ✅ | ✅ | ❌ | ❌ | ❌ |
| Add users | ✅ | ✅ | ❌ | ❌ | ❌ |
| Edit users | ✅ | ⚠️ Not owner | ❌ | ❌ | ❌ |
| Delete users | ✅ | ❌ | ❌ | ❌ | ❌ |
| Manage permissions | ✅ | ⚠️ Limited | ❌ | ❌ | ❌ |
| **Settings** |
| Company settings | ✅ | ✅ | ❌ | ❌ | ❌ |
| Tax settings | ✅ | ✅ | ❌ | ❌ | ❌ |
| Categories | ✅ | ✅ | ❌ | ❌ | ❌ |
| Invoice templates | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Audit** |
| View audit logs | ✅ | ✅ | ❌ | ❌ | ✅ |
| Export audit logs | ✅ | ✅ | ❌ | ❌ | ✅ |

Legend:
- ✅ Full access
- ⚠️ Limited access (conditions specified)
- ❌ No access

---

## 8. User Interface & Experience

### 8.1 Design Principles
1. **Simplicity**: Clean, uncluttered interface
2. **Clarity**: Clear labels, helpful tooltips
3. **Consistency**: Uniform patterns across all pages
4. **Responsiveness**: Mobile-first design
5. **Accessibility**: WCAG 2.1 AA compliance

### 8.2 Layout Structure

```
┌─────────────────────────────────────────────────────────┐
│  Header: Logo | Search | Notifications | Profile        │
├──────────┬──────────────────────────────────────────────┤
│          │                                               │
│ Sidebar  │         Main Content Area                    │
│          │                                               │
│ • Dash   │  - Page Title                                │
│ • Income │  - Breadcrumb                                │
│ • Expense│  - Content                                   │
│ • Invoice│  - Actions                                   │
│ • Project│                                               │
│ • Client │                                               │
│ • Reports│                                               │
│ • Subs   │                                               │
│ • Tax    │                                               │
│ • Users  │                                               │
│ • Setting│                                               │
│          │                                               │
└──────────┴──────────────────────────────────────────────┘
```

### 8.3 Color Scheme
- **Primary**: Blue (#3B82F6) - Trust, professionalism
- **Secondary**: Gray (#6B7280) - Neutral, balanced
- **Success**: Green (#10B981) - Income, positive
- **Warning**: Yellow (#F59E0B) - Alerts
- **Danger**: Red (#EF4444) - Expenses, errors
- **Background**: White (#FFFFFF) / Light Gray (#F9FAFB)

### 8.4 Key Pages & Wireframes

#### 8.4.1 Dashboard
**Layout**:
- Top: KPI cards (4 across: Income, Expense, Profit, Outstanding)
- Middle: Charts (Income vs Expense trend, Expense breakdown)
- Bottom: Recent transactions table + Quick actions

#### 8.4.2 Income/Expense List
**Layout**:
- Filter bar (date range, category, project, status)
- Action buttons (Add new, Export)
- Data table (date, description, category, amount, actions)
- Pagination

#### 8.4.3 Invoice Page
**Layout**:
- Invoice list with filters
- Status badges (Draft, Sent, Paid, Overdue)
- Quick actions (Send, Download, Record payment)
- Create invoice modal/page

#### 8.4.4 Reports Page
**Layout**:
- Report selector sidebar
- Report parameters (date range, filters)
- Report display area
- Export options

### 8.5 Responsive Design
- **Desktop**: Full layout with sidebar
- **Tablet**: Collapsible sidebar
- **Mobile**: Bottom navigation, simplified views

### 8.6 Loading & Error States
- Skeleton loaders for data fetching
- Empty states with helpful messages and CTAs
- Error boundaries with recovery options
- Toast notifications for success/error messages

---

## 9. Security & Compliance

### 9.1 Security Measures

#### 9.1.1 Application Security
- Input validation on all forms
- SQL injection prevention (Supabase prepared statements)
- XSS protection (React auto-escaping)
- CSRF tokens for state-changing operations
- Rate limiting on API endpoints
- Secure headers (CSP, HSTS, X-Frame-Options)

#### 9.1.2 Authentication Security
- Password strength requirements (min 8 chars, mixed case, numbers, symbols)
- Account lockout after 5 failed attempts
- Email verification required
- Session timeout after 30 minutes of inactivity
- Secure password reset flow
- Optional 2FA via authenticator app

#### 9.1.3 Data Security
- All data encrypted at rest (AES-256)
- All data encrypted in transit (TLS 1.3)
- No sensitive data in logs
- Secure file upload validation
- No PII in URLs or query strings

#### 9.1.4 Access Security
- Role-based access control (RBAC)
- Row-level security (RLS) in database
- API authentication via JWT
- Audit logging of all actions
- IP whitelisting (optional)

### 9.2 Compliance

#### 9.2.1 Data Privacy
- **GDPR Compliance** (if applicable):
  - Right to access data
  - Right to erasure
  - Data portability
  - Privacy policy
  - Cookie consent

- **Data Retention**:
  - Financial data: 7 years minimum (tax requirement)
  - Audit logs: 7 years
  - User data: Until account deletion + 30 days

#### 9.2.2 Financial Compliance
- Audit trail for all financial transactions
- Immutability of finalized records
- Proper invoice numbering
- Tax calculation accuracy
- Export capabilities for tax filing

### 9.3 Backup & Disaster Recovery
- Automated daily backups
- Point-in-time recovery (PITR) capability
- 99.9% uptime SLA (Supabase)
- Backup testing quarterly
- Disaster recovery plan documented

---

## 10. Development Phases

### Phase 1: Foundation (Weeks 1-3)
**Goal**: Setup and core authentication

**Tasks**:
- Project setup (Next.js, Supabase, Tailwind)
- Database schema creation
- Authentication implementation
- User registration/login
- Profile management
- Basic dashboard layout
- Company settings

**Deliverables**:
- Functional authentication system
- Basic user interface
- Database structure

### Phase 2: Core Financial Features (Weeks 4-7)
**Goal**: Income and expense tracking

**Tasks**:
- Income transaction module
- Expense transaction module
- Category management
- Receipt upload functionality
- Transaction list/detail views
- Basic filtering and search
- Transaction editing/deletion

**Deliverables**:
- Fully functional income/expense tracking
- Category system
- File upload capability

### Phase 3: Project & Client Management (Weeks 8-10)
**Goal**: Client and project tracking

**Tasks**:
- Client CRUD operations
- Project CRUD operations
- Link transactions to projects
- Client/project ledgers
- Client portal (basic)

**Deliverables**:
- Client management system
- Project tracking with financials
- Project-based reporting

### Phase 4: Invoicing (Weeks 11-13)
**Goal**: Complete invoicing system

**Tasks**:
- Invoice creation/editing
- Invoice templates
- PDF generation
- Email sending
- Payment recording
- Invoice status management
- Recurring invoices

**Deliverables**:
- Full invoicing functionality
- Professional PDF invoices
- Payment tracking

### Phase 5: Advanced Features (Weeks 14-16)
**Goal**: Subscriptions, tax, and automation

**Tasks**:
- Subscription management
- Tax configuration and calculation
- Recurring transactions
- Payment reminders
- Bank reconciliation (manual)

**Deliverables**:
- Subscription tracking
- Tax management
- Automated processes

### Phase 6: Reporting & Analytics (Weeks 17-19)
**Goal**: Comprehensive reporting

**Tasks**:
- Dashboard with charts
- Profit & Loss statement
- Balance sheet
- Cash flow statement
- Tax reports
- Custom report builder
- Export functionality
- Scheduled reports

**Deliverables**:
- Complete reporting suite
- Interactive dashboard
- Export capabilities

### Phase 7: User Management & Security (Weeks 20-21)
**Goal**: Multi-user support and security

**Tasks**:
- Role-based access control
- User invitation system
- Permission management
- Audit logging
- Activity tracking
- 2FA implementation

**Deliverables**:
- Multi-user system
- Comprehensive audit trail
- Enhanced security

### Phase 8: Polish & Testing (Weeks 22-24)
**Goal**: Production readiness

**Tasks**:
- UI/UX refinements
- Performance optimization
- Mobile responsiveness
- Browser compatibility testing
- Security audit
- User acceptance testing
- Documentation
- Bug fixes

**Deliverables**:
- Production-ready application
- User documentation
- Deployment to production

---

## 11. Success Metrics

### 11.1 Technical Metrics
- **Performance**:
  - Page load time < 2 seconds
  - Time to interactive < 3 seconds
  - API response time < 500ms
  - Lighthouse score > 90

- **Reliability**:
  - Uptime > 99.9%
  - Error rate < 0.1%
  - Zero data loss
  - Successful backup rate 100%

- **Security**:
  - Zero security incidents
  - 100% of endpoints authenticated
  - All sensitive data encrypted
  - Regular security audits passed

### 11.2 User Metrics
- **Adoption**:
  - 90% user activation within first week
  - Daily active users > 80%
  - Feature adoption rate > 70%

- **Satisfaction**:
  - User satisfaction score > 4/5
  - Net Promoter Score (NPS) > 50
  - Support ticket resolution < 24 hours

- **Efficiency**:
  - Time to create invoice < 2 minutes
  - Time to generate report < 30 seconds
  - 70% reduction in manual accounting time

### 11.3 Business Metrics
- **Financial Impact**:
  - Improved cash flow visibility
  - Reduced late payments by 40%
  - Faster month-end close (target: 2 days)

- **Operational**:
  - Reduced accounting errors by 80%
  - Decreased time spent on bookkeeping by 70%
  - Improved tax filing accuracy to 100%

---

## 12. Future Enhancements

### Phase 9+ (Post-Launch)

#### 12.1 Advanced Integrations
- **Bank Integration**: Direct bank feeds for transaction import
- **Payment Gateways**: Stripe, PayPal, Square integration
- **Accounting Software**: QuickBooks, Xero export
- **CRM Integration**: Salesforce, HubSpot sync
- **Email Integration**: Gmail, Outlook for invoice sending

#### 12.2 AI & Automation
- **Smart Categorization**: AI-powered expense categorization
- **Receipt OCR**: Automatic receipt data extraction
- **Expense Predictions**: ML-based spending forecasts
- **Anomaly Detection**: Flag unusual transactions
- **Smart Reminders**: Predictive payment reminders

#### 12.3 Advanced Features
- **Inventory Management**: Track products and stock
- **Payroll**: Employee salary management
- **Time Tracking**: Integrated time tracking for billable hours
- **Budget Planning**: Create and track budgets
- **Multi-Entity**: Support for multiple business entities
- **Consolidated Reporting**: Cross-entity reports

#### 12.4 Mobile Applications
- **iOS App**: Native iPhone/iPad app
- **Android App**: Native Android app
- **Offline Mode**: Work without internet, sync later
- **Mobile Receipts**: Photo capture and upload
- **Push Notifications**: Real-time alerts

#### 12.5 Advanced Reporting
- **Predictive Analytics**: Forecast future cash flow
- **Benchmarking**: Compare against industry standards
- **Visual Analytics**: Interactive charts and graphs
- **What-If Analysis**: Scenario planning tools
- **KPI Tracking**: Custom KPIs and scorecards

#### 12.6 Collaboration Features
- **Comments**: Add comments to transactions
- **Approvals**: Multi-level approval workflows
- **Shared Notes**: Team collaboration on financial items
- **Real-time Updates**: Live collaboration features
- **Version History**: Track changes to records

#### 12.7 Marketplace & Extensions
- **App Marketplace**: Third-party integrations
- **Custom Reports**: User-created report templates
- **API Access**: Developer API for custom integrations
- **Webhooks**: Event-driven integrations
- **Zapier Integration**: Connect to 5,000+ apps

---

## 13. Appendix

### 13.1 Glossary
- **RLS**: Row Level Security - Database-level access control
- **JWT**: JSON Web Token - Authentication token format
- **CRUD**: Create, Read, Update, Delete operations
- **P&L**: Profit & Loss statement
- **OCR**: Optical Character Recognition
- **2FA**: Two-Factor Authentication
- **KPI**: Key Performance Indicator
- **SLA**: Service Level Agreement

### 13.2 References
- Next.js Documentation: https://nextjs.org/docs
- Supabase Documentation: https://supabase.com/docs
- Tailwind CSS: https://tailwindcss.com/docs
- shadcn/ui: https://ui.shadcn.com
- React Hook Form: https://react-hook-form.com
- Recharts: https://recharts.org

### 13.3 Change Log
| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | Nov 13, 2025 | Initial PRD | Product Team |

---

## Document Approval

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Owner | | | |
| Technical Lead | | | |
| Business Owner | | | |

---

**End of Document**
