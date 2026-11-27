Sahil
An AI-powered platform connecting customers with service providers
Sahil helps customers describe a problem, understand what kind of service they need, discover relevant providers, compare options, and communicate with providers inside the app --- while keeping every important decision in the customer's hands.
Project status: Product and technical blueprint.
The architecture and technologies below are proposals for implementation, not a claim that these systems have already been built.
Table of Contents
Product Screenshots
Vision and Goals
The Problem Sahil Solves
User Roles
Customer Journey
Service Provider Journey
The AI Agent
Agent Permissions and Approval Rules
Proposed Technical Architecture
End-to-End System Flow
Backend Services
Initial Data Model
Proposed API Endpoints
Search and Ranking
Messaging and Offers
Security, Privacy, and Trust
Provider Dashboard
Notifications
Analytics and KPIs
Suggested Repository Structure
MVP Development Roadmap
Risks and Challenges
Future Possibilities
Product Screenshots
The following section is reserved for the UI concepts designed for Sahil. Add the generated screenshot files to assets/screenshots/ using the filenames below, and GitHub will render them directly in this README.
Customer — Home Screen
�
Customer — AI Conversation
�
Service Provider — Dashboard
�
Onboarding — Choose Your Role
�
Authentication — Sign In
�
Screenshot assets: The image paths above are placeholders. Put the corresponding PNG files in assets/screenshots/ before publishing the README, otherwise GitHub will show broken image links.
1. Vision and Goals
Sahil is not just a directory of phone numbers or a search engine for technicians and companies. It is an AI-powered service intermediary that helps handle the repetitive work involved in finding and contacting a provider:
Understand the customer's problem from text and uploaded images.
Identify the required service category and any missing details.
Find suitable service providers.
Rank the available options and explain why they were recommended.
Present the options and wait for the customer's choice.
Contact the selected providers through in-app conversations.
Present replies and offers clearly.
Help the customer compare options while leaving the final decision to them.
Core principle: AI handles research, organization, and assistance. The customer remains in control.
2. The Problem Sahil Solves
When people need a service, they often search Google Maps and social media, open multiple profiles, compare ratings, call several providers, explain the same problem repeatedly, and wait for replies.
Sahil brings this journey into one place and makes it simpler, more organized, and more transparent.
3. User Roles
Customer
Creates an account and signs in.
Describes a problem and uploads images.
Reviews Sahil's analysis and search results.
Selects the providers they want to contact.
Follows conversations and offers.
Decides whether to accept or reject an offer.
Rates the service after completion.
Service Provider
Creates a business profile.
Adds services, specialties, and service areas.
Provides contact details, working hours, and prices or price ranges.
Receives customer requests.
Reviews the problem details and images the customer has agreed to share.
Replies to requests and submits offers.
Manages conversations and request statuses.
Updates business profile information.
An account could eventually support both roles, with clearly separated permissions.
4. Customer Journey
First screen: Describe the problem
A simple chat-style interface includes:
A text field for describing the problem.
An image attachment button.
A send button.
Three short instructions:
Describe your problem in detail.
Add photos of the problem.
Send your request.
After submission
The backend creates a service request.
The description and images are stored securely.
The request is passed to the AI analysis layer.
The agent analyzes the problem and identifies the required specialty.
If important information is missing, the agent asks the customer a clarifying question.
The system searches for relevant providers.
Results are displayed with available information, source, and verification status.
The customer chooses one or more providers to contact.
After provider selection
The system creates an in-app conversation.
The agent prepares a message summarizing the problem.
The customer can review the message.
The message is sent only after the customer's approval.
Provider replies appear in the conversation.
Sahil displays offer details as submitted by the provider.
The customer decides what to do next.
5. Service Provider Journey
The provider dashboard includes:
New requests.
Requests under review.
Active conversations.
Submitted offers.
Accepted or closed requests.
Business profile.
Services and specialties.
Service areas.
Ratings and performance statistics.
Providers should only see the customer information necessary to respond to the request, and only the information the customer has agreed to share.
6. The AI Agent
The agent coordinates the workflow. It is more than a chatbot window.
Core responsibilities
A. Understand the request - Analyze the customer's text. - Interpret images when using a vision-capable model. - Identify the service category: air conditioning, plumbing, electrical work, transport, cleaning, and more. - Extract relevant details such as location and constraints. - Identify missing information and ask follow-up questions when needed.
B. Search - Search registered Sahil providers first. - Use permitted external sources when necessary. - Remove duplicate results. - Keep the source and retrieval date for each piece of information. - Never treat a provider appearing in search results as proof that the provider is trustworthy or available.
C. Rank - Match the provider's specialty to the problem. - Consider service-area coverage. - Consider ratings and review counts. - Consider profile completeness and data freshness. - Consider historical response speed when sufficient data exists. - Explain why each provider was recommended without inventing ratings or prices.
D. Prepare communication - Create a clear summary of the problem. - Draft an initial message to the provider. - Show the draft to the customer. - Send it only after explicit approval.
E. Follow up - Wait for provider replies through the platform. - Notify the customer when a reply arrives. - Show which requests are still waiting for a response. - Clearly report non-responses or rejections. - Never fabricate replies or offers.
Proposed agent tools
The agent can use a limited set of tools through a permission layer:
Tool                                Purpose
analyze_request                   Analyze the problem description and images
ask_clarifying_question           Request missing information
search_providers                  Find service providers
rank_providers                    Rank results using defined criteria
get_provider_profile              Retrieve a provider profile
draft_message                     Prepare a message for review
request_user_approval             Ask the customer to approve an action
send_approved_message             Send a message that has already been approved
get_conversation_status           Retrieve conversation status
summarize_offer                   Summarize an offer submitted by a provider
notify_customer                   Send a customer notification
Important: Do not give the model unrestricted direct access to the database or messaging system. Every tool must validate the user's identity, permissions, and approval state.
7. Agent Permissions and Approval Rules
These are fundamental product rules:
The agent must not send an external message without the customer's approval of that message or action.
Before sending, the customer must be able to see the message content and recipient.
The agent must not accept or reject an offer on the customer's behalf.
The agent must not change a provider's price or terms.
The agent must not claim that a provider is verified or available without appropriate evidence.
The interface must distinguish provider-confirmed information from inferred or unverified information.
Important actions must be recorded in an audit log.
Customer images and personal information must not be shared with a provider the customer has not selected.
If a tool or data source fails, the agent must report the failure rather than invent a result.
Every task should have limits for retries, execution time, and cost.
8. Proposed Technical Architecture
This is an initial architecture suitable for getting started. It can change as the product and team evolve.
Layer                   Suggested technology    Responsibility
Mobile app              Flutter or React Native Customer and provider interfaces
Backend API             Python + FastAPI        Application logic and API
Database                PostgreSQL              Users, requests, conversations, and offers
Semantic search         pgvector                Semantic provider matching
AI orchestration        Python                  Agent workflows and tool execution
Queue / cache           Redis                   Background jobs and caching
Real-time messaging     WebSockets              Live conversation updates
Image storage           S3-compatible storage   Secure file and image storage
Authentication          OAuth 2.0 / OpenID      Google and other Connect                 identity providers
Notifications           FCM / APNs              Push notifications
Deployment              Docker + cloud platform Running and deploying services
Simplified architecture diagram
Customer App                Provider App
     |                           |
     +-----------+---------------+
                 |
              API Layer
                 |
       Authentication & RBAC
                 |
       Application Services
       /        |          \
 Requests   Messaging    Provider Profiles
    |           |              |
    +-----------+--------------+
                 |
          AI Orchestrator
          /      |       \
     Analysis  Search   Messaging Tools
        |        |          |
        |    Provider DB    |
        |    External APIs  |
        +--------+-----------+
                 |
       PostgreSQL / Redis
                 |
       Object Storage / Logs
                 |
       Notifications & Analytics
Start with a modular monolith: one backend application divided into clear modules, rather than many microservices from day one. Services can be separated later when there is a real need.
9. End-to-End System Flow
Example: An air conditioner is not cooling
The customer writes: "The air conditioner is running, but it is not cooling."
The customer uploads two photos of the unit or control panel.
The backend creates a request with the submitted status.
The agent analyzes the request and identifies the air_conditioning category.
If necessary, it asks the customer for more details.
The system searches for providers that cover the customer's area.
Results are ranked and displayed with available ratings and information.
The customer selects a provider.
The customer reviews and approves the proposed message.
The system sends the message in the in-app conversation.
The provider replies with an offer or a request for more information.
Sahil presents the reply to the customer.
The customer decides whether to accept, reject, or continue the discussion.
Suggested request statuses
draft
  -> submitted
  -> analyzing
  -> awaiting_clarification
  -> searching
  -> results_ready
  -> provider_selected
  -> awaiting_customer_approval
  -> message_sent
  -> awaiting_provider
  -> offer_received
  -> awaiting_customer_decision
  -> accepted / rejected / closed
The system should also support failure, cancellation, and timeout states, while preserving a history of every status transition.
10. Backend Services
Auth Service
Sign-in and sign-out.
OAuth account linking.
Session and token management.
User roles and permissions.
User & Profile Service
Account information.
Account role.
Language and notification preferences.
Profile management.
Provider Service
Business profile.
Services and specialties.
Service areas.
Working hours.
Prices or price ranges.
Verification status.
Request Service
Request creation.
Attachment uploads and request linking.
Request status updates.
Change history.
Search Service
Text search and filtering.
Semantic search when useful.
Duplicate removal.
Result ranking.
AI Service
Request analysis.
Structured data extraction.
Suggested clarification questions.
Provider reply summaries.
Draft messages and offer summaries for review.
Conversation Service
Conversation creation.
Message storage.
Access permissions.
Delivery and read states.
Real-time updates.
Offer Service
Price offers.
Service scope, duration, and terms.
Revision history.
Customer decisions.
Notification Service
Request, message, and offer notifications.
Notification preferences.
Duplicate notification prevention.
Audit & Analytics
Sensitive-action logs.
Performance measurement.
Error monitoring.
Usage and quality reports.
11. Initial Data Model
This is a conceptual starting point, not a finalized database schema.
users
Field           Suggested type
id              UUID name            VARCHAR email           VARCHAR auth_provider   VARCHAR role            ENUM created_at      TIMESTAMP
provider_profiles
Field                 Suggested type
id                    UUID user_id               UUID business_name         VARCHAR description           TEXT verification_status   ENUM service_area          JSONB created_at            TIMESTAMP
services
Field         Suggested type
id            UUID provider_id   UUID category      VARCHAR title         VARCHAR description   TEXT price_min     DECIMAL price_max     DECIMAL is_active     BOOLEAN
service_requests
Field         Suggested type
id            UUID customer_id   UUID description   TEXT category      VARCHAR location      JSONB status        VARCHAR created_at    TIMESTAMP
request_attachments
Field         Suggested type
id            UUID request_id    UUID storage_key   VARCHAR mime_type     VARCHAR created_at    TIMESTAMP
conversations
Field         Suggested type
id            UUID request_id    UUID customer_id   UUID provider_id   UUID status        VARCHAR created_at    TIMESTAMP
messages
Field             Suggested type
id                UUID conversation_id   UUID sender_id         UUID message_type      VARCHAR content           TEXT created_at        TIMESTAMP
offers
Field             Suggested type
id                UUID conversation_id   UUID provider_id       UUID price             DECIMAL currency          VARCHAR description       TEXT status            VARCHAR created_at        TIMESTAMP
consent_events
Records customer approvals for agent actions, such as sending a message or sharing an attachment.
audit_logs
Records sensitive actions: who performed them, what happened, when it happened, and the outcome.
12. Proposed API Endpoints
Initial examples that can be refined during implementation:
Method   Endpoint                           Purpose
POST     /auth/oauth/callback             Complete sign-in GET      /me                              Get current user POST     /requests                        Create a request POST     /requests/{id}/attachments       Add an attachment POST     /requests/{id}/analyze           Start request analysis GET      /requests/{id}                   Get request details GET      /requests/{id}/providers         Get suggested providers POST     /requests/{id}/select-provider   Select a provider POST     /conversations                   Create a conversation GET      /conversations/{id}/messages     Get messages POST     /conversations/{id}/messages     Send a message POST     /messages/{id}/approve           Approve a proposed message POST     /offers                          Submit an offer POST     /offers/{id}/decision            Record customer decision GET      /provider/requests               Get provider requests PATCH    /provider/profile                Update provider profile
Every endpoint must enforce authentication, authorization, input validation, and rate limits.
13. Search and Ranking
Search should combine exact matching with semantic understanding.
Suggested ranking signals
Specialty match.
Service-area coverage.
Provider rating and review count.
Profile data freshness.
Service information completeness.
Historical response speed, when enough data is available.
Match between the service and the problem details.
Data integrity rules
Never display a rating that does not exist.
Do not confuse "identity verified" with "service quality guaranteed."
Do not present an estimate as a confirmed offer.
Show information sources and last-updated dates when possible.
Explain why each provider was recommended.
14. Messaging and Offers
In-app messaging is the primary communication channel in Sahil.
Message types
Text.
Image or attachment.
System message.
Request summary.
Structured price offer.
Request-status notification.
Structured offer
A price should not be stored only as free-form text. An offer should include:
Price and currency.
Description of included work.
Exclusions.
Visit fee, if any.
Estimated timeline.
Offer expiration date.
Terms and warranty, if applicable.
Providers should be able to revise an offer while preserving previous versions and clearly showing the customer what changed.
15. Security, Privacy, and Trust
Use HTTPS for all network communication.
Encrypt secrets and API keys; never put them in the mobile app or Git repository.
Store passwords securely if local password authentication is supported.
Use secure OAuth/OIDC flows.
Check access permissions for every request, conversation, and attachment.
Use secure, time-limited links for private images.
Validate file types and sizes before storage.
Apply rate limits to prevent abuse.
Record approvals and sensitive actions.
Define clear data retention and deletion policies.
Share customer data only for the purpose the customer approved.
Provide a way to report providers or inappropriate content.
Provider verification
Verification may include phone or email confirmation and, where appropriate, business documentation. The app must clearly explain the level of verification and must not present it as an absolute guarantee of service quality.
16. Provider Dashboard
Core sections:
New Requests: Requests the provider has not reviewed.
Conversations: Communication with customers.
Offers: Submitted offers and their statuses.
Business Profile: Name, description, services, and images.
Service Areas: Locations the provider can cover.
Analytics: Request, response, offer, and acceptance metrics.
17. Notifications
Events that may trigger a notification:
A new request arrives for a provider.
A provider replies to a customer.
A new price offer arrives.
The customer approves a proposed message.
More information is requested.
A request changes status.
Users should be able to control notification types. Non-urgent notifications can be grouped to reduce noise.
18. Analytics and KPIs
Customer experience
Time from request submission to search results.
Percentage of requests that lead to a conversation.
Percentage of requests that receive a reply.
Offer acceptance rate.
Customer satisfaction rating.
Provider performance
Average response time.
Number of requests received.
Number of offers submitted.
Offer acceptance rate.
Profile completion rate.
AI quality
Service-category classification accuracy.
Provider ranking quality.
Usefulness of clarification questions.
Percentage of drafted messages edited before approval.
Tool and data-source failure rate.
Collect only the data needed for these purposes, and do not use sensitive data without an appropriate legal basis and consent where required.
19. Suggested Repository Structure
sahil/
├── README.md
├── assets/
│   └── screenshots/
│       ├── customer-home.png
│       ├── customer-chat.png
│       ├── provider-dashboard.png
│       ├── role-selection.png
│       └── sign-in.png
├── docs/
│   ├── architecture.md
│   ├── api-specification.md
│   ├── database-schema.md
│   ├── ai-agent.md
│   ├── privacy-and-security.md
│   └── product-roadmap.md
├── apps/
│   ├── mobile/
│   └── provider-dashboard/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── api/
│   │   ├── core/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── repositories/
│   │   ├── agents/
│   │   ├── workers/
│   │   └── integrations/
│   ├── tests/
│   ├── requirements.txt
│   └── Dockerfile
├── infrastructure/
│   ├── docker/
│   └── deployment/
├── .env.example
└── .gitignore
This is a suggested organization and can be simplified for the first version.
20. MVP Development Roadmap
Do not build everything at once. Start with a small release that proves the customer and provider journey works.
Phase 1: Foundation
Set up the backend.
Configure PostgreSQL.
Implement authentication.
Add customer and provider roles.
Create and edit provider profiles.
Phase 2: Requests
Create service requests.
Upload images.
Store descriptions and locations.
Implement basic request statuses.
Phase 3: Search
Search registered Sahil providers.
Categorize services.
Rank results.
Show reasons for recommendations.
Phase 4: Messaging
In-app conversations.
Send and receive messages.
Reply notifications.
Structured price offers.
Phase 5: AI Agent
Analyze problem descriptions.
Ask clarifying questions.
Recommend providers.
Draft messages for review.
Send messages only after customer approval.
Summarize provider replies.
Phase 6: Quality and Launch
Test permissions and security.
Add error monitoring.
Run usability tests with a small group.
Improve search and onboarding.
Launch in one limited area and one service category.
Recommendation: Start with one city and one or two service categories. A reliable provider network in a small area is more valuable than broad search results with poor quality.
21. Risks and Challenges
Challenge                           Mitigation
Outdated provider information       Request periodic updates and show last-updated dates
Provider does not reply             Show a clear waiting state, apply a timeout, then suggest alternatives
AI inaccuracies                     Show sources, ask clarifying questions, and never fabricate data
Messages sent without approval      Enforce an approval gate in the backend
Unreliable providers                Use verification levels, reporting, and review processes
Platform abuse                      Apply usage limits, monitoring, and reporting tools
AI operating costs                  Set budgets and use models according to task complexity
Restricted external sources         Respect terms of service and official API requirements
22. Future Possibilities
Support more categories: maintenance, transport, cleaning, education, and professional services.
Support multiple languages and dialects.
More advanced image understanding.
Structured comparison of price offers.
Appointment suggestions for both parties.
Booking and service-completion tracking.
Trustworthy reviews after a completed service.
Advanced business-management tools for providers.
Expansion to more cities and countries.
An admin dashboard for reports and provider-quality review.
Summary
Sahil aims to make finding a service easier. The customer describes a problem once, and the AI agent helps understand it, discover suitable options, contact selected providers, and follow their offers --- while the customer retains control over approvals and final decisions.
The core value is not simply putting AI inside an app. It is connecting AI to structured provider data, reliable search, in-app messaging, clear permissions, and a complete experience for both sides.
Sahil --- Describe the problem. Explore the options. Choose with confidence.