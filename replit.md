# Nexus Compliance Platform

## Overview
The Nexus Compliance Platform is a multi-tenant system designed for efficient querying of judicial processes via the Bigdatacorp API. Its core purpose is to significantly reduce operational costs (up to 60%) through intelligent caching, ensure robust data security using Row Level Security (RLS), and automate legal risk analysis for approving leads and resellers. The platform aims to provide a streamlined, secure, and cost-effective solution for compliance checks, with a business vision to offer a comprehensive, secure, and automated solution for legal compliance in various sectors, tapping into the growing market for RegTech solutions.

## User Preferences
I want iterative development, with explanations provided in a simple language. Before making any major changes, ask me for confirmation.

## System Architecture

### UI/UX Decisions
The frontend is built with React 18, TypeScript, Vite, TailwindCSS, and shadcn/ui, focusing on a modern, responsive user experience with reusable components for Dashboard and History pages.

### Technical Implementations
- **Frontend**: React 18 + TypeScript + Vite + TailwindCSS + shadcn/ui.
- **Backend**: Node.js + Express + TypeScript.
- **Database**: PostgreSQL (Neon/Supabase MESTRE) managed with Drizzle ORM, chosen for its production-readiness, auto-scaling, RLS, and monitoring capabilities in a multi-tenant environment.
- **Deployment**: Replit Autoscale for cost-effective, stateless deployment.
- **Data Protection**: CPF data is never stored in plain text. SHA-256 hashing is used for cache lookups, and AES-256 encryption is applied for CPF data during auditing. RLS is implemented for strict tenant isolation.
- **Global Multi-Tenant Cache System**: Designed for maximum cost savings (up to 100% with global reuse), global cache lookups across all tenants, complete auditability, strict tenant isolation in dashboards, and race condition handling for concurrent CPF queries.
- **Risk Analysis Algorithm**: Automatically calculates a risk score (0.00 - 10.00) based on judicial factors, leading to automated classification (approved, rejected, manual_review).
- **Bigdatacorp Client**: Features retry mechanisms and rate limiting (2 requests/second) for reliable API interaction.
- **Forms Automation**: Integrates with client Supabase `form_submissions` table to automatically process approved submissions, perform compliance checks, and track status.
- **Authentication**: Implemented using Supabase Auth, with user and tenant management, including a login page and protected routes, with a graceful fallback to a demo mode for development environments.

### Feature Specifications
- **API Endpoints**: Provides endpoints for compliance checks, aggregated statistics, historical queries, health checks, and forms automation.
- **Database Schema**: Key tables include `tenants_registry` for multi-tenant management, `datacorp_checks` for cached CPF queries, `compliance_audit_log` for tracking user actions, and `form_submissions_compliance_tracking` for automation.
- **Automated Classification Rules**: Defines clear rules for assigning statuses based on risk scores and specific legal criteria.

## External Dependencies
- **Bigdatacorp API**: For querying judicial processes.
- **PostgreSQL (Neon/Supabase)**: The primary database solution, with Supabase MESTRE specifically for production multi-tenant environments.
- **Drizzle ORM**: For object-relational mapping with PostgreSQL.
- **Supabase Auth**: For authentication and user management.