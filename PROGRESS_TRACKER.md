
# Project: Daily Intentions

## Overview
Daily Intentions is a web application that allows users to create and manage "Always Do" and "Never Do" lists to help them stay focused on their personal goals. The app sends daily email reminders with both lists at user-specified times and provides a clean interface for managing these intentions.

## Tech Stack Requirements
**IMPORTANT**: Before starting implementation, research current Next.js best practices and conventions as they change frequently.
- Framework: Next.js 15+ with App Router
- Auth: NextAuth (refer to docs/document-1.md for auth requirements)
- Database: PostgreSQL with Prisma ORM
- Email Service: Resend or SendGrid
- Payments: Not applicable for this project

## Phase 1: Foundation & Setup
### Objectives
- Set up Next.js project with TypeScript and App Router
- Configure NextAuth authentication
- Initialize PostgreSQL database with Prisma schema
- Implement base layouts and routing structure

### Functional Requirements
- User should be able to register with email (docs/document-1.md)
- User should be able to log in and log out
- System should create user records in database
- Base routing structure should include dashboard and list management pages

### Success Criteria
- [ ] Next.js app runs locally with proper TypeScript config
- [ ] NextAuth auth flow works (sign up, sign in, sign out)
- [ ] PostgreSQL database connected with Prisma schema deployed
- [ ] Base routing structure includes authentication-protected dashboard

## Phase 2: Core Features
### Objectives
- Implement list creation and management functionality
- Build main data models for users, lists, and list items
- Create essential UI components for list management

### Functional Requirements
- Users can create "Always Do" and "Never Do" lists (docs/document-2.md)
- Users can add items to both lists
- Users can edit items in both lists
- Users can delete items from both lists
- All changes should persist immediately to database

### Success Criteria
- [ ] User can create separate "Always Do" and "Never Do" lists
- [ ] User can add, edit, and delete list items
- [ ] Data persists correctly in PostgreSQL database
- [ ] UI displays lists and items in real-time

## Phase 3: Enhanced Features
### Objectives
- Implement notification settings management
- Add list item ordering/reordering functionality
- Enhance form validation and error handling

### Functional Requirements
- Users can set preferred daily notification time (docs/document-3.md)
- Users can reorder items within their lists
- Form validation provides clear error messages
- UI provides visual feedback for user actions

### Success Criteria
- [ ] Users can configure their preferred email notification time
- [ ] Users can reorder items within their lists
- [ ] Form validation displays helpful error messages
- [ ] UI provides immediate visual feedback for actions

## Phase 4: Integration & Polish
### Objectives
- Integrate email notification system
- Implement mobile-responsive design
- Polish UI/UX and visual design

### Functional Requirements
- Email service integration with Resend or SendGrid (docs/document-4.md)
- Daily emails sent automatically at user-specified times
- Emails display both lists in clean format
- Application works correctly on mobile devices

### Success Criteria
- [ ] Email service connected and operational
- [ ] Daily emails sent at user-specified times
- [ ] Mobile-responsive design implemented across all pages
- [ ] Loading states and error boundaries implemented

## Phase 5: Testing & Deployment
### Objectives
- Comprehensive testing of all features
- Deploy to Vercel
- Set up monitoring and error tracking

### Functional Requirements
- All features from docs/ work as specified
- Performance requirements met (page load < 1 second)
- Email delivery rate > 99%
- Application ready for production use

### Success Criteria
- [ ] All user flows tested and working
- [ ] Deployed to Vercel successfully
- [ ] Environment variables configured properly
- [ ] Monitoring and error tracking active
- [ ] Page load time under 1 second

## Implementation Notes
- Check Next.js documentation for latest App Router patterns
- Use Server Components where possible for performance
- Implement proper loading.tsx and error.tsx files
- Follow NextAuth's Next.js integration guide
- Use Prisma migrations for database schema changes
- Reference docs/ folder for detailed requirements

## Key User Flows
1. User signs up → creates "Always Do" and "Never Do" lists → sets notification time → receives daily emails
2. User logs in → views existing lists → adds new items → reorders items → saves changes
3. User updates notification preferences → receives email at new time
4. User uses mobile device to access lists → makes changes → sees updates reflected immediately