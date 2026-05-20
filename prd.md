# PRD — Batara Travel V1 Enterprise Foundation

## Product Name
Batara Travel

## Product Type
Travel Shuttle Booking Platform

## Version
V1 Enterprise Foundation

## Document Goal
Dokumen ini digunakan sebagai:
- Product Requirement Document (PRD)
- Engineering Blueprint
- AI Coding Governance
- Security Guideline
- Architecture Foundation
- Developer Onboarding Guide

Dokumen ini wajib digunakan oleh:
- AI coding agent
- developer frontend
- developer backend
- system architect
- security engineer

Tujuan utama:
- membangun sistem yang aman
- scalable
- modular
- maintainable
- production-ready
- mudah dikembangkan manusia
- siap berkembang ke mobile app

---

# 1. Product Overview

Batara Travel adalah aplikasi travel shuttle door-to-door yang mendukung:
- booking online
- pembayaran online
- dashboard admin
- pengelolaan rute
- pengelolaan jadwal
- pengelolaan customer
- pengelolaan payment
- audit log
- integrasi mobile app di masa depan

Sistem harus mendukung:
- web customer
- admin dashboard
- reusable API
- future mobile app

---

# 2. Product Goals

## Business Goals

- Mengurangi booking manual
- Meningkatkan efisiensi operasional
- Mempermudah customer booking
- Mengurangi human error
- Mempersiapkan mobile ecosystem
- Meningkatkan keamanan transaksi

## Technical Goals

- scalable architecture
- secure payment flow
- reusable backend API
- clean codebase
- modular development
- strong security foundation
- maintainable structure
- easy developer onboarding

---

# 3. Technology Stack

## Frontend
- Next.js
- TypeScript strict mode
- Tailwind CSS

## Backend
- Next.js Route Handler
- TypeScript strict mode

## Database
- PostgreSQL

## ORM
- Prisma ORM

## Validation
- Zod

## Payment Gateway
- Midtrans

## Security
- CSRF Protection
- RBAC
- HttpOnly Cookie
- Rate Limiting
- Secure Session
- Audit Log

## CDN & Edge Security
- Cloudflare

## Monitoring
- Sentry

---

# 4. Engineering Principles

Semua kode WAJIB mengikuti:

- SOLID Principle
- Clean Architecture
- Separation of Concerns
- Secure by Design
- Modular Structure
- Defensive Programming
- Reusable Logic
- Strict Type Safety
- Production-grade Engineering

Kode tidak boleh hanya “berfungsi”.
Kode harus:
- mudah dibaca manusia
- mudah di-debug
- mudah di-maintain
- scalable
- aman
- konsisten

---

# 5. Mandatory Developer Comment Rules

## Function Purpose Comment

Semua service dan function penting wajib memiliki purpose comment.

Contoh:

```ts
/**
 * Create booking transaction and validate seat availability.
 */
```

---

## Security Explanation Comment

Semua security-critical logic wajib memiliki penjelasan.

Contoh:

```ts
// Verify Midtrans signature to prevent fake callbacks
```

---

## Single-Line Comment

Gunakan single-line comment untuk:
- payment flow
- role validation
- middleware flow
- transaction consistency
- booking validation
- queue handling

---

## TODO / FIXME

Gunakan TODO/FIXME secara profesional.

Contoh:

```ts
// TODO: Add refund flow support in V2
```

```ts
// FIXME: Optimize query for large-scale booking table
```

---

# 6. User Roles

## SUPER_ADMIN

Hak akses:
- full system access
- manage admin
- access audit log
- manage configuration

## ADMIN

Hak akses:
- manage booking
- verify payment
- manage route
- manage schedule
- manage customer

## STAFF

Hak akses:
- update booking status
- view booking
- assist operational tasks

## CUSTOMER

Hak akses:
- booking travel
- payment
- view own booking

---

# 7. Booking Lifecycle

PENDING
↓
WAITING_PAYMENT
↓
WAITING_VERIFICATION
↓
CONFIRMED
↓
DRIVER_ASSIGNED
↓
ON_PICKUP
↓
ON_TRIP
↓
COMPLETED

Alternative status:
- CANCELLED
- EXPIRED

---

# 8. Payment Lifecycle

UNPAID
↓
PENDING
↓
PAID

Alternative:
- FAILED
- EXPIRED
- REFUNDED

---

# 9. Midtrans Integration Architecture

## Purpose

Midtrans digunakan sebagai payment gateway utama.

Sistem wajib:
- aman
- modular
- idempotent
- scalable
- reusable

---

## Midtrans Rules

1. Midtrans Server Key hanya boleh berada di backend.
2. Jangan expose server key ke frontend.
3. Semua Midtrans logic wajib dipisahkan dari controller.
4. Callback wajib verify signature.
5. Callback wajib idempotent.
6. Payment status wajib sinkron dengan booking status.
7. Semua perubahan payment wajib masuk audit log.

---

## Midtrans Folder Structure

```txt
src/
  modules/
    payment/
      payment.controller.ts
      payment.service.ts
      payment.repository.ts
      payment.schema.ts
      payment.types.ts
      payment.constants.ts

      integrations/
        midtrans/
          midtrans.client.ts
          midtrans.service.ts
          midtrans.signature.ts
          midtrans.mapper.ts
          midtrans.types.ts
```

---

## Midtrans File Responsibilities

### midtrans.client.ts

Tanggung jawab:
- konfigurasi SDK Midtrans
- membaca environment variables

---

### midtrans.service.ts

Tanggung jawab:
- create transaction
- check transaction
- handle callback
- map Midtrans response

---

### midtrans.signature.ts

Tanggung jawab:
- verify callback signature
- reject invalid callback

---

### midtrans.mapper.ts

Tanggung jawab:
- mapping Midtrans status ke internal enum

---

## Midtrans Environment Variables

```env
MIDTRANS_SERVER_KEY=
MIDTRANS_CLIENT_KEY=
MIDTRANS_MERCHANT_ID=
MIDTRANS_IS_PRODUCTION=false
```

---

## Midtrans Payment Flow

Customer membuat booking
↓
Booking service membuat booking pending
↓
Payment service membuat Midtrans transaction
↓
Midtrans mengembalikan snap token / redirect URL
↓
Customer melakukan pembayaran
↓
Midtrans callback ke backend
↓
Backend verify signature
↓
Backend update payment status
↓
Backend update booking status
↓
Backend insert audit log

---

## Midtrans Callback Rules

Semua callback wajib:
- verify signature
- verify order_id
- verify gross_amount
- verify transaction_status
- verify merchant id
- menggunakan database transaction
- memiliki idempotency validation

---

## Midtrans Callback Security Comments

Contoh wajib:

```ts
// Verify Midtrans signature to prevent fake callbacks
```

```ts
// Prevent duplicate callback processing using idempotency validation
```

```ts
// Synchronize booking and payment status atomically
```

---

## Midtrans Status Mapping

### Midtrans
- settlement
- capture
- pending
- expire
- cancel
- deny
- refund

### Internal Enum
- PAID
- PENDING
- FAILED
- EXPIRED
- REFUNDED

Jangan gunakan status Midtrans mentah di seluruh aplikasi.

---

# 10. Authentication Architecture

## Authentication Rules

- password wajib bcrypt hash
- minimum bcrypt salt rounds: 10
- password tidak boleh disimpan plain text
- session wajib HttpOnly
- session wajib Secure Cookie
- session wajib SameSite
- login wajib rate limit
- logout wajib revoke session
- session wajib expired

---

## Password Rules

- minimum 8 karakter
- wajib kombinasi huruf dan angka
- password reset token wajib expired

---

## Session Rules

- idle timeout: 2 jam
- absolute timeout: 7 hari
- admin session lebih ketat

---

# 11. Security Architecture

## Security Layers

User
↓
Cloudflare
↓
Next.js Middleware
↓
CSRF Validation
↓
Auth Validation
↓
Role Validation
↓
Controller
↓
Service
↓
Repository
↓
Database

---

## Mandatory Security Features

- CSRF protection
- RBAC
- secure cookie
- rate limiting
- audit log
- centralized error handling
- strict CORS
- secure upload
- validation layer
- transaction protection

---

## Security Headers

Gunakan:
- Content Security Policy
- X-Frame-Options
- X-Content-Type-Options
- Strict-Transport-Security
- Referrer-Policy

---

# 12. File Upload Security

Rules:
- hanya jpg/jpeg/png/webp/pdf
- maksimal 2MB
- random filename
- validate mime type
- reject executable files
- gunakan storage aman
- signed URL jika diperlukan

---

# 13. Folder Structure

```txt
src/
  app/

  modules/
    auth/
    booking/
    payment/
    route/
    schedule/
    audit/
    user/

  lib/
  middlewares/
  constants/
  shared/

prisma/
```

---

# 14. Module Structure Rules

Contoh:

```txt
booking/
  booking.controller.ts
  booking.service.ts
  booking.repository.ts
  booking.schema.ts
  booking.types.ts
```

---

# 15. Controller Rules

Controller hanya boleh:
- menerima request
- validasi request
- memanggil service
- return response

Controller dilarang:
- query database langsung
- business logic kompleks
- payment gateway logic

---

# 16. Service Rules

Service wajib:
- reusable
- modular
- memiliki explanatory comments
- menyimpan business logic

---

# 17. Repository Rules

Repository hanya untuk:
- database access
- query
- persistence

Repository dilarang:
- business logic kompleks
- response formatting

---

# 18. Database Architecture

## Main Tables

- users
- bookings
- routes
- schedules
- payments
- payment_logs
- admin_logs
- sessions

---

## Database Rules

- gunakan foreign key
- gunakan database index
- gunakan transaction
- gunakan migration
- gunakan audit column
- gunakan soft delete untuk data penting

---

## Mandatory Indexes

- users.email
- bookings.booking_code
- bookings.status
- payments.status
- payments.booking_id
- admin_logs.created_at

---

# 19. API Architecture

## API Rules

- gunakan versioning
- gunakan consistent response
- gunakan centralized error handling
- semua input wajib Zod validation
- semua endpoint admin wajib auth
- gunakan pagination

---

## Standard Response

### Success

```json
{
  "success": true,
  "message": "Success",
  "data": {}
}
```

---

### Error

```json
{
  "success": false,
  "message": "Safe error message",
  "errorCode": "ERROR_CODE"
}
```

---

# 20. API Endpoints

## Auth

POST /api/auth/login
POST /api/auth/logout
GET /api/auth/me

---

## Booking

POST /api/bookings
GET /api/bookings
GET /api/bookings/:id
PATCH /api/bookings/:id/status

---

## Payment

POST /api/payments/create
POST /api/payments/midtrans/callback
GET /api/payments/:id

---

## Route

GET /api/routes
POST /api/admin/routes
PATCH /api/admin/routes/:id

---

## Schedule

GET /api/schedules
POST /api/admin/schedules
PATCH /api/admin/schedules/:id

---

# 21. Middleware Execution Flow

Request
↓
Rate Limit
↓
CSRF Validation
↓
Auth Validation
↓
Role Validation
↓
Request Validation
↓
Controller

---

# 22. Logging & Audit Architecture

## Mandatory Logs

- login
- logout
- payment callback
- payment verification
- booking update
- role update
- admin action

---

## Audit Log Fields

- admin_id
- action
- target_type
- target_id
- old_value
- new_value
- ip_address
- user_agent
- created_at

---

# 23. Performance Rules

- gunakan pagination
- hindari N+1 query
- gunakan lazy loading
- gunakan CDN
- gunakan image optimization
- gunakan cache untuk static data
- response API target < 500ms

---

# 24. Scalability Rules

## Current Architecture

Modular monolith.

---

## Future Scalability

Module berikut bisa dipisah nanti:
- payment service
- notification service
- analytics service

---

## Backend Rules

- backend harus stateless
- jangan simpan session di memory server
- siap horizontal scaling

---

# 25. Background Job Architecture

Future queue tasks:
- WhatsApp notification
- email notification
- invoice generation
- payment reconciliation

---

# 26. Observability

Gunakan:
- Sentry
- Cloudflare Analytics
- structured logging
- correlation ID

---

# 27. Deployment Architecture

User
↓
Cloudflare
↓
Vercel / VPS
↓
Next.js App
↓
PostgreSQL
↓
Storage

---

# 28. Environment Variables

```env
DATABASE_URL=
JWT_SECRET=
SESSION_SECRET=
CSRF_SECRET=
APP_URL=
API_URL=
MIDTRANS_SERVER_KEY=
MIDTRANS_CLIENT_KEY=
MIDTRANS_MERCHANT_ID=
MIDTRANS_IS_PRODUCTION=false
```

---

# 29. Coding Standards

Mandatory:
- TypeScript strict mode
- no any
- Zod validation
- explanatory comments
- modular structure
- reusable utility
- enum for status
- consistent naming

Forbidden:
- direct SQL tanpa alasan
- hardcoded secret
- wildcard CORS production
- business logic di controller
- role validation di frontend saja

---

# 30. Final Engineering Instruction

Jangan hanya membuat kode yang berjalan.

Buat kode yang:
- aman
- scalable
- maintainable
- modular
- production-ready
- developer-friendly
- AI-friendly
- mudah di-debug
- mudah di-refactor

Pastikan:
- semua security-critical logic memiliki explanatory comments
- semua service memiliki purpose comment
- semua integration memiliki warning comment
- semua middleware memiliki flow explanation
- semua payment flow dijelaskan dengan jelas
- semua transaction logic memiliki consistency comment
- TODO/FIXME digunakan secara profesional

Semua kode wajib:
- TypeScript strict
- Prisma ORM
- Zod validation
- SOLID architecture
- secure session
- RBAC
- CSRF protection
- audit log
- Midtrans integration abstraction

