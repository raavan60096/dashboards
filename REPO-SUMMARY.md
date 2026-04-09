# Repository Summary

> **Centralized BI Dashboard Portal** - A secure, role-based platform for accessing business intelligence dashboards with Xero integration and automated ETL pipelines.

---

## Root Configuration Files

| File | Description |
|------|-------------|
| `package.json` | NPM package manifest. Project originally named "policyai". Key dependencies: React 18.3.1, TypeScript, Supabase 2.49.8, TanStack Query 5.56.2, shadcn/ui, Tailwind CSS. Scripts for dev, build, lint, preview, and BMAD commands. |
| `vite.config.ts` | Vite build configuration with React SWC plugin, `@/*` path alias to `src/*`, dev server on port 8080, and Lovable component tagger for development. |
| `tsconfig.json` | Root TypeScript config with `@/*` path alias. Relaxed checking (`noImplicitAny: false`, `skipLibCheck: true`). References `tsconfig.app.json` and `tsconfig.node.json`. |
| `tsconfig.app.json` | TypeScript config for the React application source code. |
| `tsconfig.node.json` | TypeScript config for Node.js tooling (Vite config, scripts). |
| `tailwind.config.ts` | Tailwind CSS config with custom color variables, safelist for dynamic color utility generation, 2xl container, and accordion animations. |
| `components.json` | shadcn/ui configuration defining component paths, style, and import aliases. |
| `eslint.config.js` | ESLint configuration for linting TypeScript and React code. |
| `postcss.config.js` | PostCSS configuration for Tailwind CSS processing. |
| `.mcp.json` | MCP (Model Context Protocol) server configuration for Supabase (read-only) and Playwright testing. |
| `CLAUDE.md` | Guidance for Claude Code: project overview, dev commands, architecture, patterns, and security requirements. |
| `AGENTS.md` | BMAD-METHOD agent definitions (5352 lines) for 10 specialized agents: UX Expert, Scrum Master, QA, Product Owner, PM, Dev, Orchestrator, Master, Architect, Analyst. |
| `README.md` | Project overview, feature list, architecture diagram, tech stack summary, and setup instructions. |
| `IMPLEMENTATION-SUMMARY.md` | Tracks implementation status across 3 phases: Database Migration (100%), Edge Functions (3/3 complete), Frontend (100%). |

## Migration & Utility Scripts

| File | Description |
|------|-------------|
| `migration-direct.js` | Data migration script for directly migrating data between database schemas. |
| `migration-simple.js` | Simplified version of the migration script with reduced complexity. |
| `run-migration-service.js` | Runner service that executes database migrations in a controlled manner. |
| `verify-migration.js` | Post-migration verification script to confirm data integrity after migrations. |
| `patch-supabase.js` | Utility for patching Supabase client or configuration. |

---

## `src/` - Application Source Code

### `src/App.tsx`

Root application component. Sets up React Query (`QueryClient`), tooltip provider, `AuthProvider` context, toast notifications (Toaster + Sonner), and React Router with routes:
- `/` - BI Dashboard Portal (protected)
- `/settings` - Settings page (protected)
- `/auth` - Authentication page
- `*` - 404 Not Found

### `src/main.tsx`

Application entry point. Renders the `<App />` component into the `#root` DOM element.

### `src/index.css` / `src/App.css`

Global and app-level CSS styles with Tailwind CSS directives and custom CSS variables for theming.

### `src/vite-env.d.ts`

Vite environment type declarations for TypeScript.

---

### `src/contexts/`

| File | Description |
|------|-------------|
| `AuthContext.tsx` | Provides global authentication state: `user`, `session`, `loading`, `error`, `isAuthenticated`, `role`, and `signOut`. Fetches user role from the `profiles` table. Handles auth state changes (SIGNED_IN, SIGNED_OUT, TOKEN_REFRESHED) and manages session lifecycle. |

---

### `src/pages/`

| File | Description |
|------|-------------|
| `Auth.tsx` | Authentication page that renders the `AuthForm` component. Redirects already-authenticated users to the dashboard. |
| `BIDashboardPortal.tsx` | Main BI dashboard portal page. Fetches dashboards filtered by user role via `dashboard_permissions`. Renders a grid of embedded BI dashboards (iframes) and a Xero refresh button. Handles loading, error, and empty states. |
| `Dashboard.tsx` | Secondary dashboard page (legacy PolicyAI). Displays notebook cards in a grid. |
| `Settings.tsx` | User settings page showing account info (email, role, user ID), Xero connection wizard, and placeholder notification preferences. |
| `Index.tsx` | Landing/index page that redirects to the main dashboard. |
| `Notebook.tsx` | Legacy PolicyAI notebook page with sources sidebar, chat area, notes editor, and studio sidebar in a three-panel layout. |
| `NotFound.tsx` | 404 error page for unmatched routes. |

---

### `src/components/auth/`

| File | Description |
|------|-------------|
| `AuthForm.tsx` | Email/password sign-in form. Integrates with Supabase Auth. Handles errors (invalid credentials, unconfirmed email). Auto-redirects authenticated users. Toast notifications for feedback. |
| `ProtectedRoute.tsx` | Route protection component with optional role-based access control. Checks authentication status and optional `requiredRole` prop. Shows loading spinner during auth initialization, access denied message for unauthorized users. |

---

### `src/components/dashboard/`

| File | Description |
|------|-------------|
| `DashboardHeader.tsx` | Header component for the dashboard page displaying the title, user info, and navigation. |
| `EmptyDashboard.tsx` | Empty state component shown when no dashboards are available for the user's role. |
| `NotebookCard.tsx` | Card component for displaying individual notebook/dashboard items in the grid. Shows title, description, source count, and timestamps. |
| `NotebookGrid.tsx` | Grid layout component that renders a collection of `NotebookCard` components. Handles the responsive grid layout. |

---

### `src/components/xero/`

| File | Description |
|------|-------------|
| `XeroConnectionWizard.tsx` | Multi-step wizard for managing Xero OAuth connections. Displays connection status, provides OAuth initiation button, disconnect functionality, shows tenant ID and sync timestamps. |
| `XeroDataRefreshButton.tsx` | Button to manually trigger the Xero ETL pipeline. Disabled when no active connection. Shows loading state during sync and toast notifications for success/failure. |

---

### `src/components/notebook/`

Legacy PolicyAI notebook components:

| File | Description |
|------|-------------|
| `AddSourcesDialog.tsx` | Dialog for adding new data sources to a notebook (file upload, URL, paste text). |
| `ChatArea.tsx` | Chat interface for AI-powered Q&A over notebook sources. |
| `CopiedTextDialog.tsx` | Dialog displaying copied text content. |
| `MobileNotebookTabs.tsx` | Mobile-responsive tab navigation for notebook sections. |
| `MultipleWebsiteUrlsDialog.tsx` | Dialog for adding multiple website URLs as sources. |
| `NoteEditor.tsx` | Rich text editor for creating and editing notes. |
| `NotebookHeader.tsx` | Header for notebook page with title and actions. |
| `PasteTextDialog.tsx` | Dialog for pasting raw text as a source. |
| `RenameSourceDialog.tsx` | Dialog for renaming an existing source. |
| `SaveToNoteButton.tsx` | Button to save chat responses or selections to notes. |
| `SourcesSidebar.tsx` | Sidebar listing all sources attached to a notebook with management actions. |
| `StudioSidebar.tsx` | Right-side studio panel for notes and generated content. |
| `WebsiteUrlInput.tsx` | Input component for single website URL entry. |
| `YouTubeUrlInput.tsx` | Input component for YouTube video URL entry. |

---

### `src/components/chat/`

Legacy PolicyAI chat components:

| File | Description |
|------|-------------|
| `CitationButton.tsx` | Button component that links to source citations within chat responses. |
| `MarkdownRenderer.tsx` | Renders markdown-formatted chat messages with proper styling. |
| `SourceContentViewer.tsx` | Viewer for displaying full source content referenced in citations. |
| `SourceViewer.tsx` | Compact source preview component used in chat context. |

---

### `src/components/ui/`

Contains 50+ shadcn/ui components built on Radix UI primitives. These are pre-styled, accessible UI building blocks:

`accordion`, `alert`, `alert-dialog`, `aspect-ratio`, `avatar`, `badge`, `breadcrumb`, `button`, `calendar`, `card`, `carousel`, `chart`, `checkbox`, `collapsible`, `command`, `context-menu`, `dialog`, `drawer`, `dropdown-menu`, `form`, `hover-card`, `input`, `input-otp`, `label`, `Logo`, `menubar`, `navigation-menu`, `pagination`, `popover`, `progress`, `radio-group`, `resizable`, `scroll-area`, `select`, `separator`, `sheet`, `sidebar`, `skeleton`, `slider`, `sonner`, `switch`, `table`, `tabs`, `textarea`, `toast`, `toaster`, `toggle`, `toggle-group`, `tooltip`, `use-toast`

---

### `src/hooks/`

| File | Description |
|------|-------------|
| `useXeroConnection.tsx` | Manages Xero OAuth connection state. Functions: `fetchConnection`, `initiateOAuth`, `disconnectXero`, `triggerETL`, `refetch`. Tracks connection status, loading, and errors. |
| `useNotebooks.tsx` | TanStack Query hook for notebook CRUD. Fetches from `policy_documents` table. Includes real-time Supabase subscription for live updates. Create, update, delete mutations. |
| `useSources.tsx` | Manages data sources attached to notebooks. Fetch, add, and list operations. |
| `useSourceDelete.tsx` | Mutation hook for deleting a source from a notebook. |
| `useSourceUpdate.tsx` | Mutation hook for updating source metadata (e.g., renaming). |
| `useNotes.tsx` | Manages notes within notebooks. CRUD operations for user-generated notes. |
| `useNotebookDelete.tsx` | Mutation hook for deleting an entire notebook. |
| `useNotebookUpdate.tsx` | Mutation hook for updating notebook properties (title, description). |
| `useNotebookGeneration.tsx` | Hook for triggering AI-powered notebook content generation. |
| `useChatMessages.tsx` | Manages chat message history and sending new messages in notebook chat. |
| `useDocumentProcessing.tsx` | Handles document upload processing and text extraction workflows. |
| `useFileUpload.tsx` | File upload hook with progress tracking and Supabase Storage integration. |
| `use-mobile.tsx` | Detects mobile viewport for responsive behavior. |
| `useIsDesktop.tsx` | Detects desktop viewport as the inverse of mobile detection. |
| `use-toast.ts` | Toast notification hook wrapping shadcn/ui toast system. |

---

### `src/integrations/supabase/`

| File | Description |
|------|-------------|
| `client.ts` | Initializes and exports the Supabase client using `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` environment variables. |
| `types.ts` | Auto-generated TypeScript types from the Supabase database schema. Defines table row/insert/update types for all database tables. |

---

### `src/services/`

| File | Description |
|------|-------------|
| `authService.ts` | Authentication service layer abstracting Supabase Auth operations (sign in, sign up, sign out, session management). |

---

### `src/types/`

| File | Description |
|------|-------------|
| `message.ts` | TypeScript type definitions for chat message structures used in the notebook chat feature. |

---

### `src/lib/`

| File | Description |
|------|-------------|
| `utils.ts` | Shared utility functions, including the `cn()` helper for merging Tailwind CSS class names (uses `clsx` + `tailwind-merge`). |

---

## `supabase/` - Backend Infrastructure

### `supabase/config.toml`

Local Supabase configuration. Project ID: `jprwawlxjogdwhmorfpj`. Enables Auth (with signup, no email confirmation required), PostgreSQL 15 on port 54322, Realtime, Studio on port 54323, and Edge Functions runtime with JWT verification.

### `supabase/migrations/`

| File | Description |
|------|-------------|
| `20251015000001_create_bi_portal_schema.sql` | Creates the full BI portal database schema: `profiles` (user metadata with roles), `dashboards` (BI dashboard metadata), `dashboard_permissions` (role-to-dashboard mapping), `xero_connections` (OAuth tokens with encryption), `xero_data_cache` (financial metrics). Enables RLS on all tables with policies enforcing user/role-based access. Creates indexes for performance. |

### `supabase/functions/_shared/`

| File | Description |
|------|-------------|
| `encryption.ts` | Shared AES-256-GCM encryption utility. Exports `encryptToken(token, key)` and `decryptToken(encrypted, key)` for securely storing and retrieving Xero refresh tokens. |

### `supabase/functions/xero-oauth-callback/`

| File | Description |
|------|-------------|
| `index.ts` | Edge Function handling the Xero OAuth 2.0 callback. Exchanges the authorization code for access/refresh tokens, retrieves the tenant (organization) ID from Xero, encrypts the refresh token with AES-256-GCM, stores it in `xero_connections`, and redirects the user back to the frontend with success/error status. |

### `supabase/functions/xero-refresh-token/`

| File | Description |
|------|-------------|
| `index.ts` | Edge Function for refreshing expired Xero access tokens. Decrypts stored refresh token, calls Xero token endpoint, re-encrypts new refresh token, and updates `xero_connections`. |

### `supabase/functions/xero-etl-extract/`

| File | Description |
|------|-------------|
| `index.ts` | Primary ETL Edge Function. Loads all active Xero connections, refreshes access tokens, extracts data from Xero APIs (BankTransactions, Accounts, ProfitAndLoss), transforms into financial metrics (weekly income, avg wages, avg expenses), and upserts to `xero_data_cache`. Triggered daily at 2 AM UTC via `pg_cron` or manually via the UI. |

---

## `n8n/` - Workflow Automations

Legacy PolicyAI n8n workflow exports (JSON format), available as reference or fallback ETL:

| File | Description |
|------|-------------|
| `Import_Insights_LM_Workflows.json` | Manifest/import file for loading all InsightsLM workflows into an n8n instance. |
| `InsightsLM___Chat.json` | Chat workflow for AI-powered conversations over ingested documents. |
| `InsightsLM___Extract_Text.json` | Text extraction workflow for processing uploaded documents (PDF, DOC, TXT). |
| `InsightsLM___Generate_Notebook_Details.json` | Workflow for generating notebook metadata and summaries from sources. |
| `InsightsLM___Process_Additional_Sources.json` | Handles processing of additional data sources (websites, YouTube, etc.). |
| `InsightsLM___Upsert_to_Vector_Store.json` | Embeds extracted text and upserts vectors to a vector store for semantic search. |

---

## `docs/` - Documentation

### Top-Level Docs

| File | Description |
|------|-------------|
| `architecture.md` | Comprehensive architecture document (1384 lines, v2.0). Covers brownfield project context, component responsibilities, tech stack, frontend/backend/ETL architecture, data models, security model, and deployment strategy. |
| `prd.md` | Product Requirements Document (317 lines). Defines goals (centralized BI access, RBAC, automated ETL), functional requirements, non-functional requirements (99% uptime, daily refresh), UI/UX vision, and technical assumptions. |
| `ui-ux-spec.md` | UI/UX specification defining design patterns, component layouts, color scheme, typography, and interaction patterns for the BI dashboard portal. |
| `supabase-cred.md` | Supabase credential references and connection details. |

### `docs/architecture/`

| File | Description |
|------|-------------|
| `index.md` | Architecture documentation index with links to all sub-documents. |
| `high-level-architecture.md` | High-level system architecture overview with component diagrams. |
| `tech-stack.md` | Detailed technology stack decisions and rationale. |
| `data-models-database-schema.md` | Database schema documentation with entity relationships. |
| `api-specification.md` | API endpoint specifications for Edge Functions and external integrations. |
| `security.md` | Security architecture: RBAC, RLS policies, token encryption, OAuth flows. |
| `testing-strategy.md` | Testing strategy covering unit, integration, E2E, and API tests. |
| `development-workflow.md` | Development workflow and branching strategy documentation. |
| `unified-project-structure.md` | Unified project directory structure and organization guide. |

### `docs/dashboard_docs/`

| File | Description |
|------|-------------|
| `dashboard_project-brief.md` | Project brief specific to the dashboard portal feature set. |
| `dsahboard_prd.md` | Dashboard-specific PRD with detailed requirements for BI embedding. |
| `dashboard_UI-UX Specifications.md` | UI/UX specifications for dashboard components, layouts, and interactions. |

### `docs/archive_stories/`

| File | Description |
|------|-------------|
| `1.1.project-foundation-rebranding.md` | Story: Project foundation setup and rebranding from PolicyAI to BI Dashboard Portal. |
| `1.2.database-schema-role-setup.md` | Story: Database schema creation and role-based access setup. |
| `1.3.administrator-document-upload.md` | Story: Administrator document upload functionality implementation. |

---

## `public/` - Static Assets

| File | Description |
|------|-------------|
| `favicon.ico` | Browser tab icon for the application. |
| `placeholder.svg` | Placeholder image used as default/fallback in UI components. |
| `robots.txt` | Search engine crawler directives. |
| `video.png` | Video thumbnail placeholder image. |
| `file-types/DOC (1).png` | File type icon for DOC documents. |
| `file-types/MP3 (1).png` | File type icon for MP3 audio files. |
| `file-types/PDF (1).svg` | File type icon for PDF documents. |
| `file-types/TXT (1).png` | File type icon for TXT text files. |
| `file-types/WEB (1).svg` | File type icon for web/URL sources. |

---

## `.github/` - GitHub Configuration

### `.github/workflows/`

| File | Description |
|------|-------------|
| `deploy.yml` | Supabase deployment pipeline triggered manually (workflow_dispatch). Installs Node.js 20, Supabase CLI, authenticates, links project, deploys Edge Functions, and runs migrations. Requires `SUPABASE_ACCESS_TOKEN`, `SUPABASE_PROJECT_ID`, `SUPABASE_DB_PASSWORD` secrets. |
| `claude.yml` | Claude Code integration workflow configuration. |
| `claude-code-review.yml` | Automated code review workflow using Claude. |

### `.github/ISSUE_TEMPLATE/`

| File | Description |
|------|-------------|
| `bug_report.md` | GitHub issue template for reporting bugs with structured sections. |

### `.github/chatmodes/`

BMAD agent chatmode definitions for IDE integration:

| File | Description |
|------|-------------|
| `analyst.chatmode.md` | Business analyst agent for requirements gathering and analysis. |
| `architect.chatmode.md` | Software architect agent for technical design decisions. |
| `bmad-master.chatmode.md` | Master agent that coordinates all other BMAD agents. |
| `bmad-orchestrator.chatmode.md` | Orchestrator for managing multi-agent workflows. |
| `dev.chatmode.md` | Developer agent for implementation and coding tasks. |
| `pm.chatmode.md` | Project manager agent for planning and tracking. |
| `po.chatmode.md` | Product owner agent for backlog and priority management. |
| `qa.chatmode.md` | QA agent for testing strategy and quality assurance. |
| `sm.chatmode.md` | Scrum master agent for agile process management. |
| `ux-expert.chatmode.md` | UX expert agent for design and usability guidance. |

---

## `.ai/` - AI Assistant Guidance

| File | Description |
|------|-------------|
| `Bootstrap Next.js app with Supabase Auth.md` | Guide for bootstrapping a Next.js app with Supabase authentication. |
| `Database-Create RLS policies.md` | Guide for creating Row Level Security policies in Supabase. |
| `Database-Create functions.md` | Guide for creating Supabase database functions. |
| `Database-Create migration.md` | Guide for creating and managing database migrations. |
| `Database-Declarative Database Schema.md` | Guide for declarative database schema definitions. |
| `Postgres SQL Style Guide.md` | SQL style guide for consistent PostgreSQL code. |
| `Supabase Realtime AI Assistant Guide.md` | Guide for building real-time AI features with Supabase. |
| `Writing Supabase Edge Functions.md` | Guide for writing and deploying Supabase Edge Functions. |

---

## `tests/` - Test Suite

| File | Description |
|------|-------------|
| `integration/migration-security.test.ts` | Integration tests verifying database migration security, ensuring RLS policies are correctly applied and no cross-role data leakage occurs. |

---

## Database Schema Overview

| Table | Purpose |
|-------|---------|
| `profiles` | User metadata (email, full name, role). Linked to `auth.users`. Roles: `admin`, `role_a`, `role_b`. |
| `dashboards` | BI dashboard metadata (name, embed URL, BI tool type: looker/powerbi/metabase). |
| `dashboard_permissions` | Maps roles to dashboards (many-to-many). Composite PK on `(role, dashboard_id)`. |
| `xero_connections` | Stores Xero OAuth connections per user. Encrypted refresh tokens. One connection per user (UNIQUE on `user_id`). |
| `xero_data_cache` | Cached financial metrics from Xero (weekly income, avg wages, avg expenses, etc.). UNIQUE on `(user_id, date)`. |

---

## Security Architecture

- **Authentication**: Supabase Auth with email/password
- **Authorization**: RBAC with three roles (`admin`, `role_a`, `role_b`)
- **Database Security**: Row Level Security (RLS) on all tables
- **Token Security**: AES-256-GCM encryption for Xero refresh tokens
- **API Security**: JWT verification on all Edge Functions
- **Dashboard Isolation**: Role-based filtering prevents cross-role access
