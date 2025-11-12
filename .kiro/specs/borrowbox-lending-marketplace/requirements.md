# Requirements Document

## Introduction

BorrowBox is a community lending marketplace mobile application that enables users to lend and borrow everyday items from nearby community members. The system manages the complete lending lifecycle from item listing through booking, pickup, return, and payment settlement using a credit-based system. The application includes user authentication with KYC verification, real-time messaging, notifications, and a comprehensive administrative back-office for moderation and compliance.

## Glossary

- **BorrowBox System**: The complete mobile application and backend services that facilitate community lending
- **User**: Any authenticated person using the mobile application (can be both Borrower and Owner)
- **Borrower**: A User who requests to borrow an item from another User
- **Owner**: A User who lists items for lending to other Users
- **Admin**: A privileged User with access to back-office controls and moderation tools
- **Moderator**: A privileged User with permissions to review content and manage reviews
- **Support Staff**: A privileged User with permissions to handle tickets and disputes
- **Finance Staff**: A privileged User with permissions to manage wallet adjustments and transactions
- **Item**: A physical object listed by an Owner for lending to Borrowers
- **Booking**: A lending transaction record tracking the lifecycle from request through completion
- **Credit**: The virtual currency unit used within BorrowBox for transactions
- **Wallet**: A User's account balance containing Credits for transactions
- **KYC**: Know Your Customer verification process requiring CNIC document submission
- **CNIC**: Computerized National Identity Card used for user verification
- **Booking Status**: The current state of a Booking in its lifecycle (Requested, Pending, Accepted, Declined, Canceled, PickedUp, Returned, Completed)
- **Chat**: One-to-one text messaging between Borrower and Owner for a specific Booking
- **Ticket**: A dispute or complaint record requiring administrative review
- **RBAC**: Role-Based Access Control system defining permissions for different user roles

## Requirements

### Requirement 1: User Authentication and Account Management

**User Story:** As a new user, I want to create an account and log in securely, so that I can access the BorrowBox marketplace.

#### Acceptance Criteria

1. THE BorrowBox System SHALL provide email and password based signup functionality
2. THE BorrowBox System SHALL provide email and password based login functionality
3. WHEN a User completes signup, THE BorrowBox System SHALL create a User account with Pending status
4. THE BorrowBox System SHALL prevent access to marketplace features for Users with Pending status
5. THE BorrowBox System SHALL display the current account status to the User (Pending, Approved, or Rejected)

### Requirement 2: KYC Verification Process

**User Story:** As a new user, I want to submit my identity documents for verification, so that I can gain full access to the marketplace.

#### Acceptance Criteria

1. THE BorrowBox System SHALL provide functionality to upload CNIC front image
2. THE BorrowBox System SHALL provide functionality to upload CNIC back image
3. WHEN a User submits KYC documents, THE BorrowBox System SHALL store the documents for Admin review
4. THE BorrowBox System SHALL display masked CNIC information in general user views
5. WHEN an Admin approves KYC documents, THE BorrowBox System SHALL update User status to Approved
6. WHEN an Admin rejects KYC documents, THE BorrowBox System SHALL update User status to Rejected with reason

### Requirement 3: First-Time User Onboarding

**User Story:** As a newly approved user, I want to set up my preferences on first login, so that I can see relevant items in my area.

#### Acceptance Criteria

1. WHEN an Approved User logs in for the first time, THE BorrowBox System SHALL prompt the User to select a city or area
2. WHEN an Approved User logs in for the first time, THE BorrowBox System SHALL prompt the User to select favorite categories
3. THE BorrowBox System SHALL store the selected city and categories in the database
4. THE BorrowBox System SHALL use stored preferences to personalize the User experience

### Requirement 4: Item Listing Creation

**User Story:** As an owner, I want to list my items for lending, so that nearby borrowers can request to borrow them.

#### Acceptance Criteria

1. THE BorrowBox System SHALL allow an Approved User to create an Item listing with photo, title, description, and rules
2. THE BorrowBox System SHALL allow an Owner to specify Credit rate per time unit for an Item
3. THE BorrowBox System SHALL allow an Owner to define availability time slots for an Item
4. WHEN an Owner submits a new Item listing, THE BorrowBox System SHALL set the listing status to Pending moderation
5. THE BorrowBox System SHALL prevent display of Items with Pending moderation status in search results

### Requirement 5: Home Feed and Item Discovery

**User Story:** As a borrower, I want to browse available items near me, so that I can find what I need to borrow.

#### Acceptance Criteria

1. THE BorrowBox System SHALL display a home feed containing Item cards with photo, title, distance, Credit rate, and rating
2. THE BorrowBox System SHALL calculate and display distance between User location and Item location
3. THE BorrowBox System SHALL display only Items with Approved moderation status in the home feed
4. THE BorrowBox System SHALL display due date for Items currently borrowed by the User
5. THE BorrowBox System SHALL cache the last-seen feed for offline viewing

### Requirement 6: Search and Filtering

**User Story:** As a borrower, I want to search and filter items by various criteria, so that I can quickly find suitable items to borrow.

#### Acceptance Criteria

1. THE BorrowBox System SHALL provide search functionality for Items by text query
2. THE BorrowBox System SHALL provide filter functionality by category
3. THE BorrowBox System SHALL provide filter functionality by distance range
4. THE BorrowBox System SHALL provide filter functionality by Credit rate range
5. THE BorrowBox System SHALL provide sorting functionality by distance
6. THE BorrowBox System SHALL provide sorting functionality by rating

### Requirement 7: Item Details and Availability

**User Story:** As a borrower, I want to view detailed information about an item and check its availability, so that I can decide whether to request it.

#### Acceptance Criteria

1. THE BorrowBox System SHALL display Item details including photos, description, rules, Credit rate, and Owner profile
2. THE BorrowBox System SHALL display Item availability calendar with available and booked time slots
3. THE BorrowBox System SHALL allow a Borrower to select desired dates and time slots for borrowing
4. THE BorrowBox System SHALL cache Item details for offline viewing
5. THE BorrowBox System SHALL display Owner rating and reviews on the Item details page

### Requirement 8: Booking Request Initiation

**User Story:** As a borrower, I want to request to borrow an item for specific dates, so that I can arrange to use it when needed.

#### Acceptance Criteria

1. WHEN a Borrower selects dates and taps Request, THE BorrowBox System SHALL create a Booking with Requested status
2. WHEN a Booking is created, THE BorrowBox System SHALL place a hold on the required Credits in the Borrower Wallet
3. WHEN a Booking is created, THE BorrowBox System SHALL send a notification to the Owner
4. THE BorrowBox System SHALL store the requested dates and time slots with the Booking
5. THE BorrowBox System SHALL transition the Booking status from Requested to Pending

### Requirement 9: Booking Request Decision

**User Story:** As an owner, I want to accept or decline booking requests, so that I can control who borrows my items.

#### Acceptance Criteria

1. WHEN an Owner receives a Booking request, THE BorrowBox System SHALL display Accept and Decline options
2. WHEN an Owner accepts a Booking, THE BorrowBox System SHALL update Booking status to Accepted
3. WHEN an Owner declines a Booking, THE BorrowBox System SHALL update Booking status to Declined
4. WHEN an Owner declines a Booking, THE BorrowBox System SHALL require a reason for the decline
5. WHEN a Booking is declined, THE BorrowBox System SHALL release the Credit hold on the Borrower Wallet
6. WHEN a Booking is accepted, THE BorrowBox System SHALL confirm the Credit hold and open Chat functionality

### Requirement 10: Early Booking Cancellation

**User Story:** As a borrower, I want to cancel or edit my booking request shortly after making it, so that I can correct mistakes.

#### Acceptance Criteria

1. WHILE a Booking is less than 5 minutes old, THE BorrowBox System SHALL allow the Borrower to cancel the Booking
2. WHILE a Booking is less than 5 minutes old, THE BorrowBox System SHALL allow the Borrower to edit the Booking dates
3. WHEN a Borrower cancels a Booking within 5 minutes, THE BorrowBox System SHALL update Booking status to Canceled
4. WHEN a Booking is canceled, THE BorrowBox System SHALL release the Credit hold on the Borrower Wallet
5. WHEN a Booking is canceled, THE BorrowBox System SHALL notify the Owner

### Requirement 11: Item Pickup Process

**User Story:** As a borrower and owner, I want to confirm when the item is handed over, so that the lending period timer starts accurately.

#### Acceptance Criteria

1. WHEN an Item is handed over, THE BorrowBox System SHALL allow status update to PickedUp
2. WHEN Booking status changes to PickedUp, THE BorrowBox System SHALL start the lending period timer
3. WHEN Booking status changes to PickedUp, THE BorrowBox System SHALL deduct Credits from the Borrower Wallet
4. WHEN Booking status changes to PickedUp, THE BorrowBox System SHALL display the due date and time to both Users
5. WHEN Booking status changes to PickedUp, THE BorrowBox System SHALL maintain Chat functionality

### Requirement 12: Item Return Process

**User Story:** As a borrower and owner, I want to confirm when the item is returned, so that the lending period ends and final charges are calculated.

#### Acceptance Criteria

1. WHEN an Item is handed back, THE BorrowBox System SHALL allow status update to Returned
2. WHEN Booking status changes to Returned, THE BorrowBox System SHALL stop the lending period timer
3. WHEN Booking status changes to Returned, THE BorrowBox System SHALL calculate final amount including any late fees
4. IF return time exceeds due time, THEN THE BorrowBox System SHALL apply late fee per hour or day
5. WHEN Booking status changes to Returned, THE BorrowBox System SHALL allow Owner to flag issues with the Item

### Requirement 13: Booking Completion and Settlement

**User Story:** As a user, I want the booking to be finalized with payment settlement and reviews, so that the transaction is complete.

#### Acceptance Criteria

1. WHEN a Booking reaches Returned status, THE BorrowBox System SHALL transition to Completed status after settlement
2. WHEN Booking status changes to Completed, THE BorrowBox System SHALL transfer Credits to the Owner Wallet
3. WHEN Booking status changes to Completed, THE BorrowBox System SHALL save a receipt to transaction history
4. WHEN Booking status changes to Completed, THE BorrowBox System SHALL prompt both Users to leave a rating
5. WHEN Booking status changes to Completed, THE BorrowBox System SHALL prompt both Users to leave a review comment

### Requirement 14: Booking Rescheduling

**User Story:** As a borrower or owner, I want to reschedule a booking, so that we can adjust to changing circumstances.

#### Acceptance Criteria

1. WHILE a Booking has Accepted status, THE BorrowBox System SHALL allow the Borrower to request reschedule
2. WHILE a Booking has Accepted status, THE BorrowBox System SHALL allow the Owner to propose reschedule
3. WHEN a reschedule is requested, THE BorrowBox System SHALL notify the other party for approval
4. WHEN both parties agree, THE BorrowBox System SHALL update the Booking dates and time slots
5. THE BorrowBox System SHALL maintain the Accepted status after successful reschedule

### Requirement 15: Wallet Balance Management

**User Story:** As a user, I want to view and manage my credit balance, so that I can track my lending earnings and borrowing expenses.

#### Acceptance Criteria

1. THE BorrowBox System SHALL display the current Credit balance in the User Wallet
2. THE BorrowBox System SHALL display total Credits spent on borrowing
3. THE BorrowBox System SHALL display total Credits earned from lending
4. THE BorrowBox System SHALL display a transaction history with receipts
5. THE BorrowBox System SHALL update Wallet balance in real-time after each transaction

### Requirement 16: Credit Top-Up via Online Payment

**User Story:** As a user, I want to add credits to my wallet using online payment, so that I can borrow items.

#### Acceptance Criteria

1. THE BorrowBox System SHALL provide online payment functionality for Credit top-up
2. THE BorrowBox System SHALL integrate with Stripe payment gateway in test mode
3. WHEN a User completes online payment, THE BorrowBox System SHALL add Credits to the User Wallet
4. WHEN a User completes online payment, THE BorrowBox System SHALL create a receipt in transaction history
5. THE BorrowBox System SHALL display payment status (pending, successful, failed) to the User

### Requirement 17: Credit Top-Up via Cash

**User Story:** As a user, I want to add credits using cash payment, so that I have an alternative to online payment.

#### Acceptance Criteria

1. THE BorrowBox System SHALL provide cash top-up request functionality
2. WHEN a User requests cash top-up, THE BorrowBox System SHALL create a pending top-up record
3. WHEN Finance Staff confirms cash receipt, THE BorrowBox System SHALL add Credits to the User Wallet
4. WHEN cash top-up is confirmed, THE BorrowBox System SHALL create a receipt in transaction history
5. THE BorrowBox System SHALL notify the User when cash top-up is confirmed

### Requirement 18: Per-Booking Chat Communication

**User Story:** As a borrower and owner, I want to message each other about a specific booking, so that we can coordinate pickup and return.

#### Acceptance Criteria

1. WHEN a Booking status is Accepted or later, THE BorrowBox System SHALL enable Chat functionality between Borrower and Owner
2. THE BorrowBox System SHALL display unread message count for each Chat
3. THE BorrowBox System SHALL store message timestamps for each Chat message
4. THE BorrowBox System SHALL associate each Chat with a specific Booking
5. THE BorrowBox System SHALL maintain Chat history until Booking is Completed

### Requirement 19: Push and In-App Notifications

**User Story:** As a user, I want to receive notifications for important events, so that I stay informed about my bookings.

#### Acceptance Criteria

1. WHEN a Booking request is created, THE BorrowBox System SHALL send a notification to the Owner
2. WHEN a Booking is accepted or declined, THE BorrowBox System SHALL send a notification to the Borrower
3. WHEN a new Chat message is received, THE BorrowBox System SHALL send a notification to the recipient
4. WHEN a Booking due time approaches, THE BorrowBox System SHALL send a reminder notification to the Borrower
5. THE BorrowBox System SHALL display in-app notification alerts for all key events

### Requirement 20: Rating and Review System

**User Story:** As a user, I want to rate and review my lending or borrowing experience, so that others can make informed decisions.

#### Acceptance Criteria

1. WHEN a Booking is Completed, THE BorrowBox System SHALL prompt the Borrower to rate the Item and Owner
2. WHEN a Booking is Completed, THE BorrowBox System SHALL prompt the Owner to rate the Borrower
3. THE BorrowBox System SHALL accept ratings on a scale from 1 to 5 stars
4. THE BorrowBox System SHALL accept a short text comment with each rating
5. THE BorrowBox System SHALL calculate and display average rating for each User and Item

### Requirement 21: Admin User and KYC Approval

**User Story:** As an admin, I want to review and approve user accounts and KYC documents, so that only verified users access the marketplace.

#### Acceptance Criteria

1. THE BorrowBox System SHALL display a queue of Users with Pending status to Admin
2. THE BorrowBox System SHALL display submitted CNIC front and back images to Admin
3. THE BorrowBox System SHALL allow Admin to approve a User account
4. THE BorrowBox System SHALL allow Admin to reject a User account with reason
5. THE BorrowBox System SHALL allow Admin to request KYC document resubmission with reason
6. WHEN Admin approves a User, THE BorrowBox System SHALL notify the User

### Requirement 22: Role-Based Access Control

**User Story:** As an admin, I want to assign different roles with specific permissions, so that staff members have appropriate access levels.

#### Acceptance Criteria

1. THE BorrowBox System SHALL define Admin role with full system access
2. THE BorrowBox System SHALL define Moderator role with content and review management permissions
3. THE BorrowBox System SHALL define Support Staff role with ticket and dispute management permissions
4. THE BorrowBox System SHALL define Finance Staff role with wallet adjustment permissions
5. THE BorrowBox System SHALL define ReadOnly role with view-only permissions
6. THE BorrowBox System SHALL enforce role permissions for all administrative actions

### Requirement 23: Item Listing Moderation

**User Story:** As a moderator, I want to review and approve item listings, so that only appropriate items appear in the marketplace.

#### Acceptance Criteria

1. THE BorrowBox System SHALL display a queue of Items with Pending moderation status to Moderator
2. THE BorrowBox System SHALL allow Moderator to approve an Item listing
3. THE BorrowBox System SHALL allow Moderator to reject an Item listing with reason
4. THE BorrowBox System SHALL allow Moderator to request Item listing edit with message to Owner
5. THE BorrowBox System SHALL allow Moderator to flag prohibited or misleading content
6. WHEN Moderator approves an Item, THE BorrowBox System SHALL notify the Owner

### Requirement 24: Booking Oversight and Intervention

**User Story:** As an admin, I want to view and manage booking timelines, so that I can resolve edge cases and disputes.

#### Acceptance Criteria

1. THE BorrowBox System SHALL display complete Booking timeline to Admin
2. THE BorrowBox System SHALL allow Admin to override Booking status with reason
3. WHEN Admin overrides Booking status, THE BorrowBox System SHALL log the action with timestamp and reason
4. THE BorrowBox System SHALL allow Admin to flag a Booking as under dispute
5. THE BorrowBox System SHALL allow Admin to unflag a Booking when dispute is resolved

### Requirement 25: Complaint and Dispute Management

**User Story:** As support staff, I want to manage user complaints and disputes, so that issues are resolved fairly.

#### Acceptance Criteria

1. THE BorrowBox System SHALL allow Users to create a Ticket for complaints or disputes
2. THE BorrowBox System SHALL assign Ticket status (Open, In Review, Waiting on User, Resolved)
3. THE BorrowBox System SHALL allow Support Staff to attach a Booking to a Ticket
4. THE BorrowBox System SHALL allow Support Staff to add notes to a Ticket
5. THE BorrowBox System SHALL allow Support Staff to assign a Ticket to a specific staff role
6. WHEN a Ticket status changes, THE BorrowBox System SHALL notify the User

### Requirement 26: Finance and Payment Controls

**User Story:** As finance staff, I want to view and manage user wallet transactions, so that I can handle payment issues and adjustments.

#### Acceptance Criteria

1. THE BorrowBox System SHALL display User Wallet balance to Finance Staff
2. THE BorrowBox System SHALL display all top-ups, spends, and earnings for a User to Finance Staff
3. THE BorrowBox System SHALL allow Finance Staff to credit a User Wallet with required note and reason
4. THE BorrowBox System SHALL allow Finance Staff to debit a User Wallet with required note and reason
5. THE BorrowBox System SHALL allow Finance Staff to export wallet transactions to CSV format
6. WHEN Finance Staff adjusts a Wallet, THE BorrowBox System SHALL log the action with timestamp and reason

### Requirement 27: Content Reporting and Moderation

**User Story:** As a moderator, I want to review reported items and reviews, so that I can maintain community standards.

#### Acceptance Criteria

1. THE BorrowBox System SHALL allow Users to report an Item or review
2. THE BorrowBox System SHALL display a list of reported Items to Moderator
3. THE BorrowBox System SHALL allow Moderator to hide an Item with reason
4. THE BorrowBox System SHALL allow Moderator to restore a hidden Item
5. THE BorrowBox System SHALL track the number of strikes per User
6. WHEN an Item is hidden, THE BorrowBox System SHALL notify the Owner

### Requirement 28: Administrative Analytics Dashboard

**User Story:** As an admin, I want to view key metrics and analytics, so that I can monitor system health and activity.

#### Acceptance Criteria

1. THE BorrowBox System SHALL display count of pending user signups to Admin
2. THE BorrowBox System SHALL display count of Items awaiting moderation to Admin
3. THE BorrowBox System SHALL display count of active Bookings to Admin
4. THE BorrowBox System SHALL calculate and display dispute rate for the current week to Admin
5. THE BorrowBox System SHALL provide daily, weekly, and monthly log reports in PDF format

### Requirement 29: Offline Resilience and Caching

**User Story:** As a user, I want the app to work gracefully with weak connectivity, so that I can browse items even when offline.

#### Acceptance Criteria

1. WHEN network connectivity is unavailable, THE BorrowBox System SHALL display cached home feed
2. WHEN network connectivity is unavailable, THE BorrowBox System SHALL display cached Item details
3. WHEN a User performs a low-risk action offline, THE BorrowBox System SHALL queue the action for retry on reconnect
4. WHEN network connectivity is unavailable, THE BorrowBox System SHALL display clear error messages
5. WHEN network connectivity is unavailable, THE BorrowBox System SHALL provide retry buttons for failed actions

### Requirement 30: Navigation and User Interface Structure

**User Story:** As a user, I want intuitive navigation throughout the app, so that I can easily access different features.

#### Acceptance Criteria

1. THE BorrowBox System SHALL provide an AppBar with title and action buttons
2. THE BorrowBox System SHALL provide a BottomNavBar for primary navigation sections
3. THE BorrowBox System SHALL provide a Drawer for secondary navigation and settings
4. THE BorrowBox System SHALL maintain consistent visual design across all screens
5. THE BorrowBox System SHALL provide clear back navigation for hierarchical screens
