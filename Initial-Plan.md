# MomentOfUs-API Development Plan (Backend)

This document outlines the development plan for the backend API of the Moment of Us app, built using ASP.NET Core Web API.

## Phase 1: Project Setup, Authentication, and User Management (Estimated Time: 1 week)

* **1.1 Create the ASP.NET Core Web API Project:**
    * Use Visual Studio 2022 to create a new ASP.NET Core Web API project.
    * Choose a suitable project name (e.g., "MomentOfUs.API").
    * Set up the project structure with folders for Controllers, Models, Services, and Data Access.
* **1.2 Set Up Database:**
    * Create a new SQLite database file (e.g., `moment_of_us.db`).
    * Define the database schema with tables for `Users`, `JournalEntries`, and `SharedJournals`.
    * Use Entity Framework Core to create the `AppDbContext` and entity models.
* **1.3 Implement Authentication and Authorization:**
    * Implement JWT (JSON Web Token) authentication to secure the API.
    * Create API endpoints for:
        * User registration (`POST /api/users`)
        * User login (`POST /api/auth/login`)
        * Get current user profile (`GET /api/users/me`)
    * Add authorization middleware to protect endpoints that require authentication.
    * Implement role-based authorization (if needed) to control access to specific features.
* **1.4 Implement Basic Error Handling and Response Formatting:**
    * Set up global exception handling to catch and handle errors gracefully.
    * Define consistent response formats for successful and error responses.

## Phase 2: Core API Functionality (Estimated Time: 2-3 weeks)

* **2.1 Implement Journal Entry Endpoints:**
    * Create API endpoints for managing journal entries:
        * Create a new entry (`POST /api/journalentries`)
        * Get all entries for a user (`GET /api/journalentries`)
        * Get a specific entry (`GET /api/journalentries/{id}`)
        * Update an entry (`PUT /api/journalentries/{id}`)
        * Delete an entry (`DELETE /api/journalentries/{id}`)
* **2.2 Implement Sharing Endpoints:**
    * Create API endpoints for sharing journals:
        * Share a journal with another user (`POST /api/sharedjournals`)
        * Get shared journals for a user (`GET /api/sharedjournals`)
        * Update sharing permissions (`PUT /api/sharedjournals/{id}`)
        * Remove sharing (`DELETE /api/sharedjournals/{id}`)
* **2.3 Implement Mood Tracking Endpoints:**
    * Add API endpoints for managing mood tracking data:
        * Associate a mood with a journal entry.
        * Retrieve mood data for a user's entries (consider filtering by date range).
* **2.4 Implement Photo Upload Endpoints:**
    * Create API endpoints for handling photo uploads:
        * Upload a photo associated with a journal entry.
        * Retrieve photo data (consider using a cloud storage service and returning URLs).

## Phase 3: Real-time Collaboration with SignalR (Estimated Time: 1 week)

* **3.1 Add SignalR to the Project:**
    * Install the `Microsoft.AspNetCore.SignalR` NuGet package.
* **3.2 Create a SignalR Hub:**
    * Create a `JournalHub` class that inherits from `Hub`.
    * Define methods for:
        * Sending journal entries to clients in a shared journal group (`SendEntry`)
        * Joining a journal group (`JoinJournalGroup`)
        * Leaving a journal group (`LeaveJournalGroup`)
    * Add other methods for real-time collaboration features as needed.
* **3.3 Configure SignalR:**
    * In `Startup.cs`, configure SignalR in the `ConfigureServices` and `Configure` methods.
    * Map the `JournalHub` to a specific endpoint (e.g., `/journalHub`).

## Phase 4: Refinement and Testing (Estimated Time: 1 week)

* **4.1 API Documentation:**
    * Use Swagger/OpenAPI to generate API documentation.
    * Add detailed descriptions and examples to the documentation.
* **4.2  Testing:**
    * Write unit tests for API controllers and actions.
    * Write integration tests to test the API with the database.
    * Perform manual testing to ensure the API functions as expected.
    * Test SignalR functionality to ensure real-time updates are working correctly.
* **4.3  Error Handling and Validation:**
    * Implement robust error handling to provide informative error messages to the client.
    * Add validation to API requests to ensure data integrity.

## Phase 5: Deployment (Estimated Time: 1-2 days)

* **5.1 Choose a Hosting Platform:**
    * Select a hosting platform for your API (e.g., Azure, AWS, Heroku).
* **5.2  Configure Deployment:**
    * Configure your chosen hosting platform to deploy your API.
    * Set up environment variables and secrets for sensitive information (e.g., database connection string).
* **5.3 Deploy the API:**
    * Deploy the API to your chosen hosting platform.
    * Test the deployed API to ensure it's working correctly.

## Ongoing Development (Post-MVP)

* **Add more features:**
    * API endpoints for advanced text formatting
    * API endpoints for tagging and searching entries
    * API endpoints for calendar view
    * API endpoints for goal setting
    * API endpoints for exporting entries
* **Performance optimization:**
    * Optimize the API for speed and efficiency.
    * Implement caching strategies.
* **Security enhancements:**
    * Regularly review and update security measures.
    * Implement rate limiting to prevent abuse.
* **Monitoring and logging:**
    * Set up monitoring and logging to track API usage and identify potential issues.