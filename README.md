# SmartOrder AI – Intelligent Order-to-Cash Automation

**Digital Innovators | Summer AI Internship 2027**

**Brief 1 – Sri Lakshmi Fabricators**

Developed by Vishwajeet U W

## 1. Overview

SmartOrder AI is an AI-powered automation solution designed to simplify the order-to-cash process for Sri Lakshmi Fabricators.

The system converts natural language customer messages into structured orders, validates product availability, calculates order amounts, sends confirmation emails, manages dispatch, generates invoices and automates payment reminders.

The solution is built using n8n, Google Gemini AI, Google Sheets, Gmail and JavaScript.

## 2. Problem Statement

Small manufacturing businesses often depend on manual processes to manage customer orders, invoices and payments.

This creates several challenges:

- Repetitive manual data entry.
- Incorrect or incomplete order information.
- Errors in product selection and pricing.
- Delays in invoice generation.
- Missed payment follow-ups.
- Difficulty tracking customer orders and outstanding payments.

SmartOrder AI addresses these challenges through AI-powered workflow automation while maintaining human control over important business decisions.

## 3. Live Demo

The application is deployed on n8n Cloud.

| Portal | Purpose | Access |
|---|---|---|
| [Customer Order Form](https://smartorder-ai-fabricators.app.n8n.cloud/form/b7d7f7ec-0408-4f01-8681-a815fe36ca1d) | Submit customer orders using natural language | Public |
| Staff Management Portal | Manage dispatch and payment status | Password protected |

Staff portal access details can be provided privately to authorized evaluators.

Please use fictional order information and your own email address when testing the customer form.

## 4. Core Features

- Natural language customer order submission.
- AI-powered customer and order information extraction.
- Product catalogue validation.
- Automatic order amount calculation.
- Customer order confirmation emails.
- Manual review for incomplete, ambiguous or unavailable product requests.
- Password-protected staff management portal.
- Order dispatch and payment status management.
- Automatic invoice generation and email delivery.
- Payment reminders for overdue pending payments.
- Duplicate reminder prevention using recorded reminder timestamps.
- Centralized order tracking using Google Sheets.

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow design and automation |
| Google Gemini AI | Natural language information extraction |
| Google Sheets | Product catalogue, order records and manual review data |
| Gmail | Customer confirmations, invoices and payment reminders |
| JavaScript | Data validation, calculations and business logic |
| n8n Cloud | Production deployment |
| Docker | Local development and testing |
| GitHub | Version control and project documentation |

## 6. System Architecture

```mermaid
flowchart TD
    A[Customer Order Form] --> B[Order Processing Webhook]
    B --> C[Gemini AI Information Extraction]
    C --> D[Validate Order and Product Catalogue]
    D --> E{Valid Order?}
    E -->|Yes| F[Calculate Order Amount]
    E -->|No| G[Manual Review]
    G --> H[Notify Staff]
    F --> I[Save Order in Google Sheets]
    I --> J[Send Customer Confirmation]
    J --> K[Staff Portal]
    K --> L[Mark Order as Dispatched]
    L --> M[Generate and Send Invoice]
    M --> N[Pending Payment]
    N --> O{Payment Received?}
    O -->|Yes| P[Staff Marks Order as Paid]
    O -->|No| Q[Check Invoice Age]
    Q --> R[Send Reminder After Two Days]
```

## 7. Workflow Architecture

### Workflow 1 – Customer Order Form

Provides a simple customer-facing interface for submitting orders.

- Collects the customer's email address.
- Accepts order details in natural language.
- Sends the information to the production Order Processing webhook through an HTTP POST request.

### Workflow 2 – Order Processing

Processes customer requests using AI and business validation rules.

- Extracts structured order information using Gemini AI.
- Validates required customer and order details.
- Checks the product catalogue.
- Calculates the total amount using catalogue prices.
- Records valid orders in Google Sheets.
- Sends confirmation emails to customers.
- Routes unclear or invalid requests to manual review.

### Workflow 3 – Staff Portal

Provides a password-protected interface for authorized staff.

Staff members can perform two actions:

- **Dispatched:** Updates a confirmed order to dispatched status.
- **Paid:** Records a verified payment for a dispatched order with a pending invoice.

The workflow validates the order ID and current order status before allowing updates.

### Workflow 4 – Dispatch and Invoicing

Automates invoice generation after an order has been dispatched.

- Retrieves order records from Google Sheets.
- Identifies dispatched orders that require invoices.
- Generates invoice details and invoice IDs.
- Sends invoice emails to customers.
- Updates invoice information and payment status.
- Records the invoice delivery timestamp.

### Workflow 5 – Payment Reminders

Automates follow-ups for pending payments.

A payment reminder is eligible when:

- The order has been dispatched.
- Payment status is pending.
- A valid invoice exists.
- The invoice was sent at least two days earlier.
- A reminder has not already been recorded.

After sending the reminder, the workflow records its timestamp to prevent repeated reminders during subsequent normal executions.

## 8. Automation Schedule

| Workflow | Trigger |
|---|---|
| Customer Order Form | Customer form submission |
| Order Processing | HTTP POST webhook |
| Staff Portal | Authorized staff form submission |
| Dispatch and Invoicing | Scheduled every hour |
| Payment Reminders | Scheduled every six hours |

Payment reminders become eligible two days after the invoice is sent and are processed during the next scheduled reminder execution.

## 9. Sample Product Catalogue

The demonstration uses the following sample products and prices.

| Product ID | Product Name | Unit Price |
|---|---|---:|
| P001 | MS Brackets 4 inch | ₹100 |
| P002 | SS Sheets 2mm | ₹500 |
| P003 | MS Sheets 3mm | ₹650 |
| P004 | Steel Plates 5mm | ₹800 |
| P005 | MS Brackets 6 inch | ₹150 |

## 10. Example Order

### Customer Input

> Hi, I am Rajesh from Ganesh Engineering Works. I need 20 MS Brackets 4 inch delivered by 24th December 2026. Please confirm my order.

### Processed Order

| Field | Value |
|---|---|
| Customer | Ganesh Engineering Works |
| Product | MS Brackets 4 inch |
| Quantity | 20 |
| Unit Price | ₹100 |
| Total Amount | ₹2,000 |
| Delivery Date | 24 December 2026 |
| Order Status | Confirmed |

### Order Lifecycle

1. Customer submits an order through the public form.
2. Gemini AI extracts the required information.
3. The system validates the product and calculates the amount.
4. The order is recorded in Google Sheets.
5. The customer receives a confirmation email.
6. Staff marks the order as dispatched.
7. The system automatically generates and sends an invoice.
8. A reminder is sent if payment remains pending after two days.
9. Staff marks the order as paid after verifying payment.

## 11. Manual Review

Not every customer request contains sufficient information to create a confirmed order.

For example:

> I need some steel sheets urgently.

This request does not clearly specify the product type, quantity or delivery date.

Instead of creating an incorrect order, SmartOrder AI forwards the request for manual review and notifies the responsible staff member.

This approach reduces incorrect order creation and maintains human oversight.

## 12. Testing and Validation

The following scenarios were tested during development.

| Test Scenario | Expected Behaviour |
|---|---|
| Valid customer order | Order recorded and confirmation sent |
| Incomplete order | Forwarded for manual review |
| Unavailable product | Forwarded for manual review |
| Manual review notification | Staff receives notification |
| Order dispatch | Order status updated |
| Invoice generation | Invoice generated and emailed |
| Payment status update | Payment recorded as paid |
| Pending payment reminder | Reminder sent when eligible |
| Repeated reminder execution | Previously recorded reminders skipped |
| Cloud customer form | Production workflow triggered |
| Staff portal | Authorized staff can manage orders |

## 13. Business Value

SmartOrder AI helps small manufacturing businesses by:

- Reducing repetitive administrative work.
- Improving order processing consistency.
- Reducing manual pricing errors.
- Automating customer communication.
- Improving visibility into pending payments.
- Reducing delays in invoice generation.
- Maintaining centralized order records.
- Allowing staff to focus on production and customer service.

### Illustrative Time-Saving Estimate

Assuming a business processes 20 orders per day:

| Metric | Estimated Value |
|---|---:|
| Manual processing time per order | 5 minutes |
| Staff handling time with automation | 1 minute |
| Estimated time saved per order | 4 minutes |
| Estimated daily time saved | 80 minutes |
| Estimated monthly time saved (22 working days) | 29.3 hours |
| Estimated reduction in handling time | 80% |

These figures are illustrative estimates based on assumed business volumes and handling times. They are not measured results from an actual manufacturing business.

## 14. Repository Structure

```text
SmartOrder-AI/
├── workflows/
│   ├── customer-order-form.json
│   ├── order-processing.json
│   ├── dispatch-and-invoicing.json
│   ├── payment-reminders.json
│   └── staff-portal.json
├── screenshots/
├── README.md
├── .gitignore
├── pitch.pdf
└── transcript.txt
```

The repository contains the exported automation workflows, documentation and planned submission materials.

## 15. Setup Instructions

### Prerequisites

- n8n Cloud account or local n8n installation.
- Google Gemini API credentials.
- Google Sheets credentials.
- Gmail credentials.
- Product catalogue and order tracking spreadsheet.

### Installation

1. Clone or download this GitHub repository.
2. Open your n8n instance.
3. Import the five JSON files from the workflows directory.
4. Configure Google Gemini AI credentials.
5. Configure Google Sheets and Gmail credentials.
6. Create or connect the required product catalogue, order tracking and manual review sheets.
7. Update the spreadsheet references in the Google Sheets nodes.
8. Configure Basic Authentication for the Staff Portal.
9. Update the HTTP Request node in the Customer Order Form with your own production Order Processing webhook URL.
10. Configure the schedule triggers.
11. Save and publish all workflows.
12. Submit a sample order and verify the complete order lifecycle.

## 16. Security and Data Privacy

- The Staff Portal uses Basic Authentication.
- Order status changes are validated before updating records.
- Product prices are retrieved from the catalogue rather than generated by AI.
- Sensitive credentials are excluded from the public repository.
- Exported workflows require users to configure their own credentials.
- Fictional business data is used for demonstration purposes.
- Unclear customer requests are forwarded for human review.

The current implementation is a demonstration prototype. Additional authentication, access controls, rate limiting and data protection measures would be required for commercial deployment.

## 17. AI Tools Used

### ChatGPT

Used to assist with:

- Requirement analysis.
- Workflow planning.
- JavaScript business logic.
- Troubleshooting and debugging.
- Testing guidance.
- Project documentation.

### Google Gemini AI

Integrated into the application for:

- Understanding natural language customer messages.
- Extracting structured order information.

I configured the workflows, connected the required services, tested the business scenarios and deployed the application on n8n Cloud with AI-assisted development support.

## 18. Current Limitations

- Google Sheets is used instead of a dedicated database.
- Payments are verified and recorded by staff rather than processed through a payment gateway.
- Ambiguous customer requests require manual review.
- Payment reminders are processed at scheduled intervals rather than immediately.
- The live demonstration depends on the availability of the n8n Cloud trial.
- The current system is a prototype intended for demonstrating the proposed business automation solution.

## 19. Future Improvements

- WhatsApp and email-based order submission.
- Dedicated database integration.
- Business analytics and reporting dashboard.
- Payment gateway integration.
- Role-based staff access.
- Automated customer clarification.
- Improved product matching.
- Inventory management integration.
- Audit logs and enhanced security controls.

## 20. Developer

**Vishwajeet U W**

Bachelor of Engineering – Information Science and Engineering

National Institute of Engineering

Developed for the Digital Innovators Summer AI Internship 2027.

---

SmartOrder AI – Simplifying orders, automating operations and improving payment follow-ups.