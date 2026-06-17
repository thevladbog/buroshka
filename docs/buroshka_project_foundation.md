# Buroshka — Product & Architecture Foundation

**Status:** Concept foundation for further product design and development  
**Language:** English  
**Working brand:** **Buroshka** / **Бюрошка**  
**Product type:** Web CRM and lightweight back-office platform for solo professionals, freelancers, creators, photographers, consultants, bloggers, and small creative teams.

---

## 1. Product Summary

**Buroshka** is a web platform for people who work for themselves and need a simple, friendly, but reliable way to manage clients, deals, documents, payments, tasks, and routine business operations.

The product should not feel like a heavy enterprise CRM. It should feel like a small personal office: warm, organized, helpful, and slightly playful. The core idea is to replace the common chaotic workflow of spreadsheets, messengers, Google Docs, manually edited Word files, banking exports, and scattered reminders with one focused workspace.

### Short positioning

> **Buroshka is a tiny business office for freelancers, creators, and solo professionals.**

### Russian positioning

> **Бюрошка — личный рабочий кабинет для тех, кто работает на себя: клиенты, сделки, документы и оплаты в одном месте.**

### Main promise

Buroshka helps a solo professional turn a client request into a properly managed deal with documents, tasks, payments, and history.

---

## 2. Target Audience

The platform is intended for independent specialists and small service businesses that do not need a heavy enterprise CRM but still need order, traceability, and document discipline.

### Primary segments

- Photographers
- Bloggers and creators
- Designers
- Consultants
- Tutors and mentors
- Event hosts and performers
- Small studios and creative teams
- Freelance developers or IT consultants
- Self-employed professionals

### Typical users

#### Photographer

Needs to manage inquiries, shoots, contracts, prepayments, remaining payments, delivery deadlines, acts, and client communication.

#### Blogger / Creator

Needs to track brand requests, advertising integrations, briefs, approvals, publications, reports, invoices, acts, and payments.

#### Designer

Needs to manage clients, project stages, proposals, contracts, revision rounds, deliverables, invoices, and acts.

#### Consultant

Needs to manage leads, calls, service packages, agreements, payment status, session history, and reminders.

---

## 3. Problem Statement

Solo professionals often operate like small businesses but lack a proper operational system.

Their work is commonly split across:

- Messengers for client communication
- Spreadsheets for deals and payments
- Google Docs or Word for contracts and acts
- Manual PDF generation
- Bank statements for payment checks
- Calendar reminders
- Cloud folders for files
- Tax or invoicing tools for receipts and compliance

This creates recurring problems:

- Lost client requests
- Forgotten follow-ups
- Confusing payment status
- Manually edited documents with mistakes
- Inconsistent document numbering
- No single deal history
- No clear view of expected income
- No structured archive of clients and documents
- No simple reconciliation between bank payments and deals

Buroshka should solve these problems by becoming the user's lightweight business control center.

---

## 4. Product Principles

### 4.1 Not an enterprise CRM

The product should avoid enterprise vocabulary where possible. Instead of focusing on “pipelines”, “opportunities”, “enterprise sales”, and “accounts”, Buroshka should focus on:

- Clients
- Deals
- Orders
- Documents
- Payments
- Tasks
- Templates
- Files
- Reminders

### 4.2 Documents are a core feature, not an add-on

The main differentiator is document-driven workflow. Contracts, invoices, acts, proposals, briefs, and other business documents should be generated from deal data using templates and numbering rules.

### 4.3 Designed for solo work first

The product should work beautifully for one person. Team features can be added later, but the MVP should not be overloaded with complex collaboration.

### 4.4 Practical over decorative

The interface can be warm and friendly, but it must remain useful, fast, and trustworthy. The product handles documents, money, and client commitments, so reliability matters.

### 4.5 Local-market awareness

The platform should support workflows common in Russia and similar markets, including:

- Self-employed professionals
- Document numbering
- Invoices, acts, contracts, and proposals
- Manual receipt tracking
- Bank statement import in the 1C Client-Bank exchange format
- Payment reconciliation against deals and documents

---

## 5. Brand Direction

### Working name

**Бюрошка / Buroshka**

### Brand feeling

Buroshka should feel like:

- A small personal office
- A friendly document keeper
- A neat business assistant
- A cozy but capable workspace
- A place where clients, documents, payments, and tasks are kept in order

### Visual direction

The current preferred logo concept uses a warm bureau/drawer/organizer character with documents, a stamp, and a checkmark. It feels friendly, document-oriented, and suitable for a small business SaaS product.

### Possible tagline options

English:

- **Your tiny business office**
- **Clients, deals, documents, and payments in one place**
- **A friendly back office for solo professionals**
- **From client request to paid deal**

Russian:

- **Клиенты, сделки, документы и оплаты в одном месте**
- **Личный бэк-офис для тех, кто работает на себя**
- **От заявки клиента до закрытой сделки**
- **Порядок в клиентах, документах и оплатах**

---

## 6. Core Product Concept

Buroshka should be built around the lifecycle of a client deal.

A typical workflow:

1. A user receives a client request.
2. The user creates a client profile.
3. The user creates a deal/order.
4. The user fills in service details, amount, dates, and payment terms.
5. The system generates a contract or proposal from a template.
6. The system assigns a document number according to the configured numbering rules.
7. The user sends the document to the client.
8. The user tracks prepayment and final payment.
9. The user uploads a bank statement export and reconciles payments.
10. The system updates deal payment status.
11. The user completes work, generates an act, and closes the deal.
12. All documents, payments, notes, files, and actions remain in the deal history.

---

## 7. Main Functional Modules

## 7.1 Clients

The Clients module stores people and organizations the user works with.

### Client fields

- Client name
- Client type:
  - Individual
  - Self-employed
  - Individual entrepreneur
  - Legal entity
- Phone
- Email
- Messenger links
- Social links
- Tax ID / INN
- Legal name
- Bank details
- Address
- Notes
- Tags
- Source
- Attached files
- Related deals
- Document history
- Payment history

### Client features

- Client list
- Search and filtering
- Client profile
- Deal history
- Document history
- Payment history
- Notes and internal comments
- File attachments
- Duplicate detection later

---

## 7.2 Deals

The Deal is the central entity of the product.

A deal represents a client request, project, shoot, integration, consultation package, order, or any other paid service.

### Deal fields

- Deal title
- Client
- Deal type / service type
- Status
- Amount
- Currency
- Prepayment amount
- Remaining amount
- Payment status
- Date of service / event / deadline
- Start date
- Due date
- Responsible user
- Source
- Tags
- Notes
- Tasks
- Documents
- Files
- Payments
- Activity history

### Suggested deal statuses

- New lead
- Discussion
- Waiting for prepayment
- Confirmed
- In progress
- Waiting for final payment
- Waiting for documents
- Completed
- Cancelled
- Archived

### Deal views

- Table view
- Kanban/status board
- Calendar view later
- Deal details page
- Right-side quick preview panel

### Deal-specific workflow examples

#### Photographer workflow

New inquiry → Quote sent → Contract generated → Waiting for prepayment → Shoot scheduled → Editing → Materials delivered → Act generated → Closed

#### Blogger workflow

Brand request → Brief received → Proposal sent → Agreement signed → Content creation → Publication → Report sent → Payment received → Closed

#### Designer workflow

Lead → Discovery → Proposal → Contract → Work in progress → Revisions → Delivery → Act → Closed

---

## 7.3 Documents

Documents are one of the main product differentiators.

Buroshka should support generating documents from templates using deal, client, user, and business data.

### Document types

- Contract
- Invoice
- Act of services rendered
- Commercial proposal
- Brief
- Appendix to contract
- Additional agreement
- NDA
- Delivery confirmation
- Work acceptance document
- Internal order
- Custom document type

### Document lifecycle

- Draft
- Generated
- Sent
- Signed
- Cancelled
- Archived

### Document generation formats

MVP:

- PDF
- DOCX

Later:

- HTML preview
- Editable web document
- E-signature-ready PDF
- Public client-facing document link

### Document features

- Generate from deal
- Generate from client
- Generate from custom form
- Store document snapshot
- Store generated PDF/DOCX files
- Track document status
- Link document to deal
- Link document to client
- Download document
- Regenerate from newer template version with explicit action
- Preserve old generated versions

---

## 7.4 Document Templates

The Template module allows users to create reusable templates for contracts, acts, invoices, proposals, briefs, and other documents.

### Template concept

A template contains static text and dynamic placeholders.

Example placeholders:

```text
{{client.name}}
{{client.legalName}}
{{client.inn}}
{{client.phone}}
{{deal.title}}
{{deal.amount}}
{{deal.currency}}
{{deal.date}}
{{deal.prepaymentAmount}}
{{document.number}}
{{document.date}}
{{user.fullName}}
{{user.inn}}
{{business.name}}
{{business.bankAccount}}
```

### Template features

- Template list
- Template editor
- Placeholder picker
- Template preview
- Test generation using sample data
- Template categories
- Template versioning
- Duplicate template
- Archive template
- Default templates by profession
- Custom variables later

### Profession-specific template packs

#### Photographer pack

- Photoshoot contract
- Wedding shoot contract
- Act of services rendered
- Prepayment invoice
- Client brief
- Delivery confirmation

#### Blogger / Creator pack

- Advertising integration contract
- Brief
- Content approval checklist
- Act
- Report template
- Commercial proposal

#### Designer pack

- Design service contract
- Proposal
- Revision agreement
- Act
- Project brief

---

## 7.5 Document Numbering

Document numbering must be designed as a first-class domain from the beginning.

Users must be able to configure numbering rules separately for each document type.

### Numbering settings

For each document type:

- Prefix
- Pattern
- Separator
- Counter length / padding
- Start number
- Reset policy:
  - Never
  - Yearly
  - Monthly
- Manual editing allowed / not allowed
- Uniqueness scope:
  - Per document type
  - Per tenant
  - Per series
- Draft numbering mode:
  - No number until finalization
  - Temporary draft number
  - Reserve permanent number immediately
- Timezone
- Series support
- Document type short code

### Example numbering patterns

```text
{{prefix}}-{{year}}-{{sequence}}
{{docType}}/{{year}}/{{month}}/{{sequence}}
{{businessCode}}-{{year}}-{{sequence}}
CON-{{year}}-{{sequence}}
INV-{{year}}-{{month}}-{{sequence}}
```

### Example resulting numbers

```text
CON-2026-0001
INV-2026-0007
ACT-2026-0003
CP-2026-0015
Д-2026-0001
СЧ-2026-0001
А-2026-0001
```

### Recommended numbering behavior

- Drafts may use temporary numbers.
- Finalized documents receive committed permanent numbers.
- Cancelled numbers must not be reused.
- Manual number changes should require permission.
- Number changes should be written to audit log.
- Number assignment must be transactional.
- Two documents must never receive the same number.

### Suggested data model

```text
NumberingSequence
  id
  tenantId
  documentType
  prefix
  pattern
  currentValue
  resetPeriod
  padding
  startsFrom
  timezone
  isActive

NumberingReservation
  id
  sequenceId
  documentId
  number
  status: reserved | committed | cancelled
  createdAt
  committedAt
  cancelledAt
```

---

## 7.6 Payments

The Payments module tracks money related to deals.

### Payment fields

- Deal
- Client
- Amount
- Currency
- Direction:
  - Incoming
  - Outgoing
- Status:
  - Planned
  - Received
  - Partially received
  - Failed
  - Refunded
  - Unmatched
- Payment date
- Bank transaction reference
- Payment method
- Comment
- Linked invoice
- Linked document
- Receipt issued flag
- Receipt file or link
- Source:
  - Manual
  - Bank import
  - Future integration

### Deal payment status

- Not paid
- Partially paid
- Prepayment received
- Fully paid
- Overpaid
- Refunded
- Requires review

---

## 7.7 Bank Statement Import in 1C Format

A key feature for the Russian market is importing bank statements exported in the 1C Client-Bank exchange format.

Many banks allow users to export payment statements in a text format compatible with 1C workflows. Buroshka should support uploading and parsing these files in order to reconcile incoming payments with deals, invoices, and clients.

### Import workflow

1. User opens Payments → Bank imports.
2. User uploads a `.txt` file exported from the bank.
3. System detects encoding.
4. System parses key-value records.
5. System normalizes dates, amounts, payer details, recipient details, accounts, INN, and payment purpose.
6. System deduplicates transactions.
7. System suggests matches with invoices and deals.
8. User confirms or rejects suggested matches.
9. Confirmed payments update deal and invoice payment statuses.
10. Unmatched payments remain in a review queue.

### Important parser requirements

- Support common text encodings.
- Preserve raw original payload.
- Normalize amounts and dates.
- Extract payer and recipient data.
- Extract payment purpose.
- Support duplicate import detection.
- Support partial imports.
- Support error reports.
- Store import logs.
- Never automatically delete imported data without user action.

### Payment matching logic

Suggested matching signals:

- Exact invoice number in payment purpose
- Exact document number in payment purpose
- Exact amount match
- Client INN match
- Client name similarity
- Bank account match
- Payment date close to invoice date
- Deal amount match
- Deal title or service keyword in payment purpose

### Match confidence levels

- Exact match
- High-confidence match
- Possible match
- No match

### Payment review statuses

- Suggested
- Confirmed
- Rejected
- Manually linked
- Ignored

### Suggested data model

```text
PaymentImport
  id
  tenantId
  source: bank_1c
  fileId
  status
  importedAt
  importedBy
  errorMessage

PaymentTransaction
  id
  tenantId
  importId
  amount
  currency
  direction
  payerName
  payerInn
  payerAccount
  recipientName
  recipientInn
  recipientAccount
  purpose
  operationDate
  documentNumber
  rawPayload
  rawPayloadHash

PaymentMatch
  id
  transactionId
  dealId
  invoiceId
  confidence
  status: suggested | confirmed | rejected | manual
  reason
  createdAt
  confirmedAt
```

---

## 7.8 Tasks and Reminders

Tasks should be simple and deal-oriented.

### Task examples

- Send contract
- Check prepayment
- Prepare shoot brief
- Deliver materials
- Generate act
- Issue receipt
- Follow up with client
- Confirm publication date
- Request final payment

### Task features

- Task list
- Due date
- Related deal
- Related client
- Related document
- Status
- Assignee
- Reminders
- Automatically generated tasks based on deal status later

### Possible automatic task rules

- When deal status becomes “Waiting for prepayment”, create task “Check payment”.
- When contract is generated, create task “Send contract to client”.
- When deal is completed, create task “Generate act”.
- When payment is received, create task “Issue receipt”.
- When delivery date is close, create reminder.

---

## 7.9 Files

The Files module stores attachments related to clients, deals, documents, imports, and generated files.

### File types

- Generated PDF documents
- Generated DOCX documents
- Bank import files
- Client attachments
- Project files
- Receipts
- Brief files
- Logos and images used in templates
- Export files

### Storage principle

Files should not be stored directly in the database.

Use S3-compatible object storage. The database stores only metadata.

### Suggested data model

```text
File
  id
  tenantId
  bucket
  storageKey
  originalName
  mimeType
  size
  checksum
  createdBy
  createdAt
  relatedEntityType
  relatedEntityId
```

---

## 7.10 Dashboard

The dashboard should show the user what matters today.

### MVP dashboard blocks

- Active deals
- Expected income
- Overdue tasks
- Waiting for payment
- Recently generated documents
- Unmatched bank payments
- Deals by status
- Upcoming deadlines

### Later dashboard blocks

- Monthly income
- Conversion by source
- Average deal value
- Repeat clients
- Best service types
- Documents awaiting signature
- Payment delays

---

## 7.11 Settings

Settings should be important but not overwhelming.

### Settings sections

- Profile
- Business details
- Legal/tax details
- Bank details
- Document templates
- Document numbering
- Payment import settings
- Team and access
- Notification preferences
- Profession preset
- Branding later

### Business profile fields

- Display name
- Legal name
- INN
- Phone
- Email
- Website
- Bank name
- Bank account
- Correspondent account
- BIC
- Address
- Logo
- Signature image later
- Stamp image later

---

## 8. MVP Scope

The MVP should focus on a complete practical workflow rather than a broad but shallow CRM.

### MVP must include

1. Authentication
2. Tenant/workspace creation
3. Client management
4. Deal management
5. Basic deal statuses
6. Document template management
7. Document generation from templates
8. PDF/DOCX output
9. Document snapshots
10. Document numbering settings
11. Manual payment tracking
12. Bank statement import in 1C format
13. Payment matching and confirmation
14. Basic tasks
15. File storage
16. Dashboard
17. Audit log for important actions

### MVP should not include yet

- Full accounting
- Direct bank API integrations
- Online acquiring
- Electronic signature
- Complex team permissions
- Built-in chat
- Omnichannel communication
- Advanced analytics
- Public client portal
- Mobile app
- Full tax automation
- Marketplace of templates

---

## 9. Future Roadmap

### Stage 1 — MVP

- Clients
- Deals
- Templates
- Documents
- Numbering
- Payments
- 1C bank import
- Manual matching
- Tasks
- Dashboard

### Stage 2 — Professional workflow

- Profession-specific presets
- Advanced template editor
- Better document preview
- More document formats
- Email sending
- Public document links
- Client-facing approval links
- Notifications
- More advanced roles

### Stage 3 — Automation

- Workflow rules
- Auto-created tasks
- Auto-matching payments
- Payment reminders
- Calendar integration
- Telegram bot or notifications
- Repeat deal templates
- Recurring services

### Stage 4 — Business layer

- Basic financial reports
- Income analytics
- Repeat clients
- Service profitability
- Expense tracking
- Tax-related reminders
- Receipt tracking improvements

### Stage 5 — Platform expansion

- Template marketplace
- Client portal
- E-signature integrations
- Direct bank integrations
- External API
- Mobile app
- Team collaboration
- Multi-brand workspaces

---

## 10. Architecture Decision

The project should be built as a modular monolith first.

A modular monolith is preferred because it allows fast development, simpler deployment, and strong transactional consistency while still keeping the codebase organized by business domains.

Microservices are not recommended at the start. They can be introduced later only if a specific module requires independent scaling or isolation.

---

## 11. Recommended Technology Stack

### Frontend

```text
React
TypeScript
Fluent UI React
TanStack Query
React Hook Form
Zod
Vite or Next.js as frontend foundation
```

### Backend

```text
Kotlin
Spring Boot
PostgreSQL
jOOQ as preferred data access layer
Spring Data JPA optionally for simple CRUD
Flyway or Liquibase for migrations
Quartz / Spring Scheduler / Spring Batch for background jobs
S3-compatible storage for files
```

### Infrastructure

```text
Docker
Docker Compose for local development
PostgreSQL
Redis if queue/event processing is needed
S3-compatible storage: MinIO locally, S3-compatible service in production
Reverse proxy: Nginx / Traefik / Caddy
```

### Why Kotlin

Kotlin is chosen as the backend language because it provides:

- Strong typing
- Null safety
- Good domain modeling
- Concise syntax
- JVM ecosystem maturity
- Strong fit for business systems
- Good compatibility with Spring Boot
- Good long-term maintainability

### Why Spring Boot

Spring Boot is chosen as the main backend framework because it is well suited for:

- Business applications
- REST APIs
- Dependency injection
- Transactions
- Security
- Background jobs
- Integration-heavy systems
- Modular architecture
- Enterprise-style workflows

### Why PostgreSQL

PostgreSQL is a strong fit because the product requires:

- Relational data
- Transactions
- Complex queries
- JSON fields where needed
- Reporting
- Reliable constraints
- Concurrent document numbering
- Payment matching
- Audit logs

### Why jOOQ

jOOQ is recommended because the project will require advanced SQL and reporting logic:

- Payment matching
- Payment reconciliation
- Document numbering with locks
- Dashboard queries
- Financial summaries
- Deduplication
- Complex filters
- Search and analytics later

A practical compromise is possible:

- Use Spring Data JPA for simple CRUD.
- Use jOOQ for complex queries and transactional business logic.

---

## 12. High-Level System Architecture

```text
[React + Fluent UI Web App]
              |
              | REST API
              v
[Kotlin + Spring Boot API]
              |
              +---- PostgreSQL
              |
              +---- S3-compatible file storage
              |
              +---- Background jobs
              |
              +---- Email/notification providers later
```

### Suggested application structure

```text
apps/
  web/
    React frontend

  api/
    Kotlin Spring Boot backend

  worker/
    Optional separate worker process later

packages/
  shared-contracts/
    OpenAPI-generated types or shared schemas

  docs/
    Product docs, architecture docs, API docs
```

### Backend module structure

```text
auth
tenants
users
clients
deals
documents
document-templates
numbering
payments
bank-imports
files
tasks
notifications
audit-log
settings
```

---

## 13. Backend Domain Modules

## 13.1 Auth Module

Responsible for authentication, sessions, and access tokens.

MVP options:

- Email/password authentication
- JWT access tokens
- Refresh tokens
- Session table
- Password reset flow later

Future options:

- OAuth
- Google login
- Yandex login
- SSO for teams later

---

## 13.2 Tenants Module

Represents a workspace or business account.

Even if the product is solo-first, multi-tenancy should be designed from the beginning.

### Tenant examples

- Personal photographer workspace
- Creator business workspace
- Design studio workspace
- Consulting brand workspace

### Key entities

```text
Tenant
User
Membership
Role
Permission
```

### Initial roles

- Owner
- Admin
- Manager
- Accountant
- Viewer

For MVP, only Owner may be implemented, but the data model should not block future roles.

---

## 13.3 Clients Module

Handles client profiles, contact details, legal details, and client history.

---

## 13.4 Deals Module

Handles deal lifecycle, statuses, amounts, deadlines, and links to clients, documents, payments, tasks, and files.

---

## 13.5 Documents Module

Handles generated documents, document snapshots, statuses, files, and links to templates and deals.

---

## 13.6 Templates Module

Handles document templates, template versions, placeholder validation, and preview generation.

---

## 13.7 Numbering Module

Handles numbering rules, sequences, reservations, committed numbers, and numbering audit.

This module must be designed carefully because it affects legal and operational reliability.

---

## 13.8 Payments Module

Handles manual payments, imported transactions, payment statuses, deal payment state, and reconciliation.

---

## 13.9 Bank Imports Module

Handles uploaded bank statement files, parsing, import status, error reporting, transaction extraction, and deduplication.

---

## 13.10 Files Module

Handles file metadata, storage, access permissions, and download links.

---

## 13.11 Tasks Module

Handles tasks, reminders, due dates, and task links to deals, clients, and documents.

---

## 13.12 Audit Log Module

Handles important system activity.

### Audit examples

- Client created
- Deal created
- Document generated
- Document number assigned
- Number manually changed
- Payment imported
- Payment matched
- Payment match rejected
- Deal closed
- Template changed
- User settings changed

---

## 14. Suggested Database Entities

This is not a final schema, but a starting domain model.

```text
tenants
users
memberships
roles
permissions

clients
client_contacts
client_bank_details

deals
deal_status_history
deal_notes

document_templates
document_template_versions
documents
document_snapshots
document_files

numbering_sequences
numbering_reservations

payments
payment_imports
payment_transactions
payment_matches

tasks
files
audit_logs
settings
```

### Common fields

Most business tables should include:

```text
id
tenant_id
created_at
updated_at
created_by
updated_by
deleted_at
```

Soft delete should be considered for business entities such as clients, deals, documents, and templates.

---

## 15. Document Snapshot Principle

Generated documents must not depend only on live mutable data.

When a document is generated, the system must store a snapshot of all data used for generation.

Example:

```json
{
  "client": {
    "name": "Anna Ivanova",
    "inn": "123456789012"
  },
  "deal": {
    "title": "Wedding photoshoot",
    "amount": "50000",
    "currency": "RUB"
  },
  "document": {
    "number": "CON-2026-0007",
    "date": "2026-06-16"
  },
  "business": {
    "name": "Buroshka Demo Studio",
    "inn": "9876543210"
  }
}
```

This prevents old contracts from changing when the client profile, deal amount, or template is edited later.

---

## 16. API Design

REST API is recommended for MVP.

GraphQL is not necessary at the beginning. REST is easier to document, test, and integrate with external clients later.

### Example endpoints

```text
POST   /auth/login
POST   /auth/logout
GET    /me

GET    /clients
POST   /clients
GET    /clients/{id}
PATCH  /clients/{id}
DELETE /clients/{id}

GET    /deals
POST   /deals
GET    /deals/{id}
PATCH  /deals/{id}
PATCH  /deals/{id}/status

GET    /templates
POST   /templates
GET    /templates/{id}
POST   /templates/{id}/versions

POST   /documents/generate
GET    /documents/{id}
GET    /documents/{id}/download

GET    /numbering/sequences
POST   /numbering/sequences
PATCH  /numbering/sequences/{id}

POST   /payments
GET    /payments

POST   /bank-imports
GET    /bank-imports/{id}
GET    /bank-imports/{id}/transactions

POST   /payment-matches/{id}/confirm
POST   /payment-matches/{id}/reject

GET    /tasks
POST   /tasks
PATCH  /tasks/{id}

GET    /dashboard
```

### API documentation

Use OpenAPI from the beginning.

Frontend types can be generated from OpenAPI to reduce mismatch between backend and frontend.

---

## 17. Frontend Architecture

### Main frontend stack

```text
React
TypeScript
Fluent UI React
TanStack Query
React Hook Form
Zod
Vite or Next.js
```

### UI style

Use Fluent UI as the base component library, but customize the theme to feel warmer and less corporate.

The interface should feel:

- Clean
- Soft
- Business-like
- Friendly
- Slightly playful
- Useful for daily work

### Main layout

```text
Sidebar
  Dashboard
  Clients
  Deals
  Documents
  Payments
  Tasks
  Files
  Settings

Top bar
  Global search
  Create button
  Notifications
  Workspace switcher
  User menu

Main area
  Tables, boards, cards, editors, detail pages

Right panel
  Quick preview for client, deal, document, or payment
```

### Important screens

- Dashboard
- Client list
- Client profile
- Deal list
- Deal board
- Deal details
- Document templates
- Template editor
- Generated documents
- Numbering settings
- Payments
- Bank import review
- Payment matching screen
- Tasks
- Settings

---

## 18. UX Scenarios

## 18.1 Create a new deal

1. User clicks “New deal”.
2. User selects or creates a client.
3. User enters service type, title, amount, date, and prepayment.
4. User saves the deal.
5. The system creates default tasks based on the selected workflow later.
6. The deal appears in the active deals list.

---

## 18.2 Generate a contract

1. User opens a deal.
2. User clicks “Generate document”.
3. User selects “Contract”.
4. System shows a preview with substituted data.
5. User confirms.
6. System assigns a document number.
7. System stores a document snapshot.
8. System generates PDF/DOCX.
9. Document appears in the deal timeline.

---

## 18.3 Import bank statement

1. User opens Payments → Bank imports.
2. User uploads a 1C-format bank statement file.
3. System parses the file.
4. System displays imported transactions.
5. System suggests matches with deals and invoices.
6. User confirms matches.
7. System updates payment statuses.

---

## 18.4 Configure document numbering

1. User opens Settings → Documents → Numbering.
2. User selects document type.
3. User configures prefix, pattern, reset period, and padding.
4. User previews generated numbers.
5. User saves settings.
6. New documents use the updated numbering rule.

---

## 19. Background Jobs

Some operations should not run synchronously in HTTP requests.

### Job examples

- Generate PDF document
- Generate DOCX document
- Parse bank import file
- Match imported payments
- Send notification
- Send email later
- Generate export
- Clean temporary files
- Recalculate dashboard aggregates later

### Initial approach

For MVP, some background jobs may run inside the backend application using Spring scheduling or async execution.

Later, a separate worker process can be introduced.

---

## 20. Security and Reliability

### Security basics

- Tenant isolation
- User authentication
- Role-based access control later
- Input validation
- File type validation
- Secure file URLs
- Audit log
- Rate limiting later
- Backups
- Database constraints
- Transactional number generation

### Important reliability requirements

- No duplicate document numbers
- No silent overwriting of generated documents
- No automatic destructive operations on imported payments
- Imported bank transactions must be deduplicated
- Old document snapshots must remain stable
- User actions that affect money or legal documents must be auditable

---

## 21. Data Integrity Rules

### Document numbers

- Must be unique within their configured scope.
- Must be assigned transactionally.
- Must not be reused after cancellation.
- Manual changes must be audited.

### Payments

- Imported transactions must have raw payload hashes.
- Duplicate transactions should be detected.
- Payment matching must be confirmable by the user.
- Automatic matching should be a suggestion, not a destructive action.

### Documents

- A generated document must keep its snapshot.
- A generated file must remain attached to the document version.
- Template changes must not automatically mutate old documents.

### Deals

- Deal amount and payment status must be recalculated from confirmed payments.
- Manual overrides should be explicit and audited.

---

## 22. Local Development Environment

### Recommended local services

```text
Frontend dev server
Backend Spring Boot app
PostgreSQL
MinIO
Redis optional
```

### Docker Compose services

```text
postgres
minio
redis
api
web
```

Redis may be optional in the first MVP if background processing is simple, but it is useful for future queues and task processing.

---

## 23. Testing Strategy

### Backend tests

- Unit tests for domain logic
- Integration tests for repositories
- API tests for critical endpoints
- Transaction tests for numbering
- Parser tests for 1C bank imports
- Payment matching tests
- Document generation tests
- Security tests for tenant isolation

### Frontend tests

- Component tests for forms and tables
- UI tests for critical flows
- E2E tests for:
  - Create client
  - Create deal
  - Generate document
  - Upload bank import
  - Match payment
  - Configure numbering

### Critical test areas

- Concurrent document number generation
- Duplicate bank import detection
- Payment matching correctness
- Document snapshot stability
- Tenant data isolation

---

## 24. Suggested Repository Structure

```text
buroshka/
  README.md

  apps/
    web/
      src/
        app/
        pages/
        features/
        entities/
        shared/
        widgets/

    api/
      src/main/kotlin/
        app/buroshka/
          auth/
          tenants/
          users/
          clients/
          deals/
          documents/
          templates/
          numbering/
          payments/
          bankimports/
          files/
          tasks/
          audit/
          settings/

      src/main/resources/
        db/migration/

  docs/
    product/
      product-vision.md
      mvp-scope.md
      personas.md

    architecture/
      architecture-overview.md
      backend-modules.md
      database-model.md
      document-generation.md
      payment-imports.md
      numbering.md

    design/
      brand.md
      ui-principles.md
```

---

## 25. Open Questions

These questions should be answered during the next product design stage.

### Product questions

- Should the first MVP target photographers specifically or all solo professionals?
- Should the product use “deals”, “orders”, or “projects” as the main user-facing term?
- Should users be able to customize deal statuses in MVP?
- Should the system include profession presets in MVP?
- Should the first template editor be visual or text-based with variables?
- Should generated documents be editable after generation?
- Should there be a public link for clients in MVP?

### Technical questions

- Should the frontend use Vite or Next.js?
- Should data access be jOOQ-only or JPA + jOOQ?
- Should Redis be included from day one?
- Should background jobs run in the API process first or in a separate worker?
- Should document generation use HTML-to-PDF, DOCX templates, or both?
- Should OpenAPI be generated from backend annotations or written contract-first?

### Business questions

- Is the first market Russia-focused or bilingual from the beginning?
- Should the product support only self-employed users first or also small teams?
- What pricing model should be used?
- Should template packs be part of paid plans?
- Should bank import be a premium feature?

---

## 26. Recommended Next Steps

### Step 1 — Product specification

Create detailed user stories and MVP acceptance criteria for:

- Clients
- Deals
- Documents
- Templates
- Numbering
- Payments
- Bank import
- Payment matching

### Step 2 — Information architecture

Design the main navigation and screen structure.

### Step 3 — Data model

Create the first ERD and database schema draft.

### Step 4 — API contract

Prepare the first OpenAPI contract for MVP endpoints.

### Step 5 — UI concept

Create initial UI mockups based on Fluent UI and the Buroshka brand direction.

### Step 6 — Technical prototype

Build a small vertical slice:

1. Create client.
2. Create deal.
3. Generate contract from template.
4. Assign document number.
5. Upload bank statement.
6. Match payment to deal.

This vertical slice will validate the core product idea.

---

## 27. One-Sentence Product Definition

**Buroshka is a friendly web CRM and back-office platform for solo professionals that combines clients, deals, document generation, numbering, payments, bank statement import, and daily tasks in one simple workspace.**

---

## 28. MVP Success Criteria

The MVP can be considered successful if a user can:

1. Add a real client.
2. Create a real deal.
3. Generate a contract or invoice from a template.
4. Receive a correctly numbered document.
5. Track prepayment and final payment.
6. Upload a bank statement in 1C format.
7. Match an incoming payment to the deal.
8. Generate an act or closing document.
9. Close the deal with a clear history of documents, payments, and tasks.

If this workflow feels faster, safer, and more organized than using spreadsheets and manually edited documents, the product has a strong foundation.
