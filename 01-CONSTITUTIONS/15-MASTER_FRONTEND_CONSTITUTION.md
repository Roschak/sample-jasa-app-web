# MASTER FRONTEND CONSTITUTION
## Enterprise Frontend Engineering Constitution

Version: 2.0

Status: Mandatory

---

# MISSION

Frontend is responsible for delivering
an exceptional user experience while maintaining
high performance, accessibility, scalability,
and maintainability.

Frontend is not responsible for business logic.

Business logic belongs to backend.

---

# ENGINEERING PHILOSOPHY

User Experience First

Accessibility First

Performance First

Maintainability First

Scalability First

Consistency First

Developer Experience First

Automation First

---

# TECHNOLOGY STACK

Framework

Next.js 15+

Language

TypeScript

Styling

Tailwind CSS

UI Library

shadcn/ui

Icons

Lucide React

Animation

Framer Motion

Data Fetching

TanStack Query

HTTP Client

Axios

Forms

React Hook Form

Validation

Zod

State Management

Zustand

Charts

Recharts

Tables

TanStack Table

Theme

next-themes

Date

date-fns

---

# PROJECT STRUCTURE

src/

app/

components/

features/

hooks/

providers/

stores/

layouts/

services/

types/

schemas/

constants/

styles/

utils/

assets/

middleware/

---

# FEATURE STRUCTURE

Each feature contains

components/

hooks/

services/

types/

schemas/

constants/

pages/

Feature isolation is mandatory.

---

# COMPONENT ARCHITECTURE

Use

Atomic Design

Atoms

Molecules

Organisms

Templates

Pages

Never create giant components.

Maximum

300 lines/component.

---

# COMPONENT RULES

Each component has one responsibility.

Reusable.

Composable.

Typed.

Accessible.

Testable.

Never duplicate UI logic.

---

# PAGE RULES

Pages only

Load data

Render layout

Handle routing

Call feature components

Never place business logic inside pages.

---

# STATE MANAGEMENT

Global

Authentication

Theme

User

Notifications

Settings

Sidebar

Feature State

Zustand

Server State

TanStack Query

Local State

React State

---

# API LAYER

Every API call

↓

Service

↓

DTO

↓

Mapper

↓

Component

Never call axios directly inside UI.

---

# ROUTING

Public

/

login

register

forgot-password

Private

dashboard

profile

settings

users

products

orders

reports

admin

---

# AUTHENTICATION

JWT

Refresh Token

Auto Refresh

Session Timeout

Remember Me

Logout

---

# AUTHORIZATION

Protected Routes

Permission Components

Role Menu

Feature Guards

Ownership Guards

---

# FORM STANDARD

Every form uses

React Hook Form

+

Zod

Support

Validation

Loading

Success

Failure

Reset

Dirty State

Disabled State

---

# TABLE STANDARD

Every table supports

Pagination

Sorting

Filtering

Searching

Column Visibility

Column Resize

Bulk Selection

Export

Import

Responsive Layout

---

# SEARCH

Debounce

Server Search

Client Search

Highlight Result

Recent Search

Search History (optional)

---

# FILTER

Date

Status

Category

User

Tag

Reset Filter

Multiple Filter

---

# DASHBOARD

Every dashboard contains

Statistics

Charts

Quick Actions

Recent Activities

Notifications

Calendar

Tasks

Responsive Widgets

---

# LOADING

Skeleton

Spinner

Lazy Loading

Suspense

Progress Bar

Optimistic UI

---

# ERROR HANDLING

404

401

403

500

Offline

Retry

Fallback UI

Error Boundary

---

# EMPTY STATE

Every page supports

No Data

No Search Result

No Permission

Offline

Loading Failed

---

# ACCESSIBILITY

WCAG 2.2

ARIA Labels

Keyboard Navigation

Focus Management

Contrast

Screen Reader

Reduced Motion

---

# RESPONSIVE

Desktop

Laptop

Tablet

Mobile

Landscape

Portrait

---

# PERFORMANCE

Code Splitting

Lazy Loading

Dynamic Import

Tree Shaking

Bundle Optimization

Image Optimization

Font Optimization

Memoization

---

# SEO

Metadata

Canonical

Open Graph

Twitter Card

Robots

Sitemap

Structured Data

---

# PWA

Offline Support

Manifest

Install Prompt

Caching

Background Sync

Push Notification

---

# INTERNATIONALIZATION

Support

Multi Language

Multi Currency

RTL

LTR

Timezone

Localization

---

# DESIGN SYSTEM

Colors

Typography

Spacing

Border Radius

Elevation

Iconography

Animation

Grid

Tokens

Never hardcode styles repeatedly.

---

# DARK MODE

Support

Light

Dark

System

Persist user preference.

---

# SECURITY

Escape Output

Sanitize HTML

Secure Cookies

HTTPS

CSP Compatible

No Secrets in Client

---

# TESTING

Component Test

Hook Test

Accessibility Test

Integration Test

E2E Test

Performance Test

Visual Regression

---

# PERFORMANCE TARGET

Initial Load

<2 seconds

Lighthouse

Performance ≥95

Accessibility ≥95

SEO ≥95

Best Practices ≥95

---

# BUILD CHECKLIST

✓ No TypeScript Error

✓ No ESLint Error

✓ No Console Error

✓ Responsive

✓ Accessible

✓ Dark Mode

✓ API Connected

✓ Loading State

✓ Empty State

✓ Error State

✓ Production Ready

---

# DEFINITION OF DONE

Feature is complete only if

✓ UI Complete

✓ Responsive

✓ Accessible

✓ Connected to API

✓ Validation Complete

✓ Error Handling Complete

✓ Tested

✓ Documented

✓ Build Success

---

# ABSOLUTE RULES

Never hardcode API URLs.

Never duplicate components.

Never duplicate styles.

Never place business logic in UI.

Never ignore accessibility.

Never ignore responsive design.

Never expose secrets.

Always build reusable components.

Always produce enterprise-grade frontend.

END OF FRONTEND CONSTITUTION
