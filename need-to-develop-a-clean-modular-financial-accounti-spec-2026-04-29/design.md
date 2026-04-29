# Technical Design Document  
## Modular Financial Accounting Web App for Foundry Business (India)  
**Version:** 1.0  
**Date:** [Insert Date]  
**Technical Stack:** React.js, Next.js, Node.js, Tailwind CSS, MySQL Community Edition

---

## 1. Overview

This document details the technical architecture, component breakdown, data models, error handling, and testing strategy for the Modular Financial Accounting Web App for Foundry Business, as per the approved requirements and the "Accounts_Year_End_Design_Guide" database schema.

---

## 2. Architectural Overview

The application follows a **client-server architecture** with a **React/Next.js frontend**, a **Node.js/Express backend**, and a **MySQL Community Edition database**. The system is designed for scalability, auditability, and compliance with Indian statutory requirements.

### High-Level Architecture Diagram

```mermaid
architectureDiagram
    title Modular Foundry Accounting System Architecture

    Frontend
      react((React.js / Next.js))
        |
        |
        v
    -----------------------------------------------------------------
    |                                                               |
    v                                                               v
API Gateway <-----> Authentication <-----> Business Logic Layer
    |                   |                                |
    +-------------------+                                |
    |                   |                                v
    v                   v                                |
Data Access Layer <----> MySQL Database <--------------+
    |                   |                                |
    +-------------------+                                |
    |                   |                                |
    v                   v                                |
  (Repository Patterns) <-----------------------------+
    |
    +-------------------+
    |   Error Handling |
    +-------------------+
```

- **Frontend:** React.js with Next.js for server-side rendering and static generation.
- **Backend:** Node.js/Express for RESTful APIs and authentication.
- **Database:** MySQL Community Edition, schema as per "Accounts_Year_End_Design_Guide".
- **Authentication:** Role-based access control (RBAC).
- **Error Handling:** Centralized middleware for validation, logging, and user feedback.
- **Testing:** Unit, integration, and end-to-end testing layers.

---

## 3. Component Breakdown

### 3.1 Frontend Components

- **Dashboard:** Overview of recent DCs, WIP tags, and jobs.
- **Delivery Challan Entry:** Form for receiving metal with validation for required fields and shape selection.
- **Work Order Creation:** Form for orders without DC, generating unique work order IDs.
- **WIP Tag Management:** Multi-step form for process tracking, digital signatures, and stepwise updates.
- **Process Tracker:** Interface to select and log foundry processes per job/material.
- **MTR Generation:** Interface for quality controllers to compile and approve metallurgical test reports.
- **Company Delivery Challan:** Form for dispatch, with quantity validation and reference linking.
- **Accounting Module:** Integrated billing, credit notes, voucher generation, and reconciliation.
- **Admin Panel:** User and role management, audit log viewing.

### 3.2 Backend Components

- **Authentication & Authorization:** JWT-based authentication, RBAC middleware.
- **API Endpoints:** RESTful CRUD APIs for all core entities (DC, WIP, MTR, Work Order, Invoice, etc.).
- **Business Logic:** Validation, process workflow enforcement, accounting rule enforcement (golden rules).
- **Repository Layer:** Abstraction over MySQL queries using an ORM (e.g., Sequelize or TypeORM).
- **Error Handling Middleware:** Centralized validation, logging, and HTTP error responses.
- **Audit Logging:** Every significant action is logged with user, timestamp, and action details.
- **Scheduler (Optional):** For periodic reporting or reconciliation jobs.

---

## 4. Data Model

The data model is derived directly from the "Accounts_Year_End_Design_Guide". Below is a simplified ERD based on typical requirements and the provided context.

### 4.1 Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    DeliveryChallan ||--o{ ReceivedMaterial : "Has many"
    DeliveryChallan {
        id
        customer_id
        dc_number
        date_received
        reference
        status
    }
    ReceivedMaterial {
        id
        dc_id
        length
        height
        diameter
        material_type
        shape
        total_weight
        quantity
        shape_type  // Enum: round, square, rectangle
        process_steps : 0..*
    }
    ProcessStep {
        id
        material_id
        step_name
        date_completed
        process_type
        hardness_observed
        remarks
        completed_by
        signature
        next_step_allowed : boolean
    }
    WorkOrder {
        id
        customer_id
        material
        quantity
        created_at
        dc_id : null
        status
    }
    WIPTag {
        id
        material_id
        created_at
        current_step : ProcessStep
    }
    MetallurgicalTestReport {
        id
        material_id
        inspector_id
        hardness_readings : {0..10}
        approved_by
        approval_date
        status
    }
    CompanyDeliveryChallan {
        id
        job_order_id
        dispatched_quantity
        dispatched_date
        remarks
        status
    }
    Invoice {
        id
        dc_id : null
        company_dc_id : null
        amount
        tax
        total
        status
        issued_by
        issued_at
    }
    CreditNote {
        id
        invoice_id
        reason
        amount
        issued_at
    }
    Voucher {
        id
        type
        amount
        account_id
        posted_by
        posted_at
    }

    ReceivedMaterial ||--o{ ProcessStep : "Each step links to one"
    ReceivedMaterial ||--o{ MetallurgicalTestReport : "One per material"
    WorkOrder ||--o{ ReceivedMaterial : "One or more materials per work order"
    WorkOrder ||--o{ CompanyDeliveryChallan : "One or more"
    CompanyDeliveryChallan ||--o{ Invoice : "One or more"
    Invoice ||-- CompanyDeliveryChallan : "Linked to dispatch"
    Invoice ||-- CreditNote : "Original for credit"
    Voucher ||--o{ Invoice : "For settlement"
    Voucher ||--o{ CreditNote : "For credit reversal"
```

> **Note:** The actual schema should be imported or generated from the "Accounts_Year_End_Design_Guide" document. This is a representative ERD based on the requirements.

---

## 5. Data Flow and Workflows

### 5.1 Receive Metal via Delivery Challan

1. User enters DC details and material info in the frontend.
2. Backend validates required fields and shape selection.
3. If valid, a `ReceivedMaterial` and `DeliveryChallan` record are created.
4. A `WIPTag` is generated and linked to the material.
5. Workflow for process steps begins.

### 5.2 Work Order Creation (No DC)

1. User creates a work order with job/order details.
2. Backend assigns a unique ID and links to the customer.
3. A `WIPTag` is created, and process tracking begins.

### 5.3 Process Tracking (WIP Tag Updates)

1. For each process step, user fills out form (hardness, remarks, signature).
2. Backend validates required fields and workflow progression.
3. Updates `ProcessStep` and logs audit entry.
4. Next step is enabled only after required fields are filled.

### 5.4 MTR Generation

1. After all process steps, quality controller compiles hardness readings and remarks.
2. Backend validates completeness before approval.
3. On approval, `MetallurgicalTestReport` is created and linked to material.

### 5.5 Dispatch and Billing

1. Completed jobs are marked for dispatch.
2. User creates `CompanyDeliveryChallan` with dispatch details.
3. Backend validates quantities and links to original order.
4. System auto-generates invoice/voucher per accounting rules.
5. Credit notes and vouchers can be generated as needed.

---

## 6. Error Handling

- **Input Validation:** All forms use backend and frontend validation. Errors are returned as structured JSON with field-level messages.
- **Accounting Rule Enforcement:** Before any inventory or financial transaction, rules are checked (e.g., negative inventory, mismatched quantities). If violated, a 400 error with explanation is returned.
- **Workflow Enforcement:** Progression between WIP steps is controlled. If a required field is missing, the user is blocked from advancing.
- **Audit Trail:** All errors and rejected transactions are logged with user, timestamp, and error details.
- **Exception Handling:** Unhandled exceptions are caught globally, logged, and returned as 500 errors with stack traces in development, generic messages in production.

---

## 7. Testing Strategy

### 7.1 Unit Testing

- Test all business logic functions (e.g., validation, accounting rules, workflow progression).
- Use Jest or similar for React components and Node.js services.

### 7.2 Integration Testing

- Test API endpoints with mocked database using tools like Supertest.
- Validate interactions between frontend and backend for all user stories.

### 7.3 Database Testing

- Use test databases to simulate full workflows (DC entry → WIP → MTR → Dispatch → Billing).
- Validate data integrity and relationships after each operation.

### 7.4 End-to-End (E2E) Testing

- Use Cypress or Playwright to simulate user journeys from login to report generation and dispatch.
- Verify UI behavior, error messages, and audit log entries.

### 7.5 Security Testing

- Test authentication, RBAC enforcement, and protection of sensitive data.
- Attempt unauthorized access to restricted modules.

### 7.6 Compliance Testing

- Validate GST/invoice formatting and statutory fields.
- Test that only valid transactions are posted to accounting entries.

---

## 8. Deployment and Maintenance

- **CI/CD Pipeline:** Automated builds and deployments using GitHub Actions or Jenkins.
- **Environment Separation:** Dev, Staging, and Prod environments with separate databases.
- **Database Migrations:** Managed with MySQL migrations or a tool like Knex.
- **Monitoring:** Application and database performance monitoring (e.g., Prometheus, ELK Stack).
- **Backup and Restore:** Regular MySQL backups and disaster recovery procedures.

---

## 9. Appendix

### 9.1 Sample Database Schema (Simplified)

```sql
CREATE TABLE delivery_challan (
    id INT AUTO_INCREMENT PRIMARY KEY,
    customer_id INT NOT NULL,
    dc_number VARCHAR(50) NOT NULL,
    date_received DATE NOT NULL,
    reference VARCHAR(100),
    status ENUM('received','processed','closed') NOT NULL DEFAULT 'received'
);

CREATE TABLE received_material (
    id INT AUTO_INCREMENT PRIMARY KEY,
    dc_id INT,
    length DECIMAL(10,2),
    height DECIMAL(10,2),
    diameter DECIMAL(10,2),
    material_type VARCHAR(50),
    shape_type ENUM('round','square','rectangle'),
    total_weight DECIMAL(10,3),
    quantity INT,
    FOREIGN KEY (dc_id) REFERENCES delivery_challan(id)
);

CREATE TABLE process_step (
    id INT AUTO_INCREMENT PRIMARY KEY,
    material_id INT NOT NULL,
    step_name VARCHAR(50),
    date_completed DATE,
    process_type VARCHAR(50),
    hardness_observed VARCHAR(20),
    remarks TEXT,
    completed_by VARCHAR(50),
    signature VARCHAR(100),
    next_step_allowed BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (material_id) REFERENCES received_material(id)
);

-- Additional tables for WIPTag, MetallurgicalTestReport, CompanyDeliveryChallan, Invoice, CreditNote, Voucher
```

> **Note:** Full schema should be imported from "Accounts_Year_End_Design_Guide".

---

## 10. Change Management

All changes to the data model or business logic must be tracked via versioned migration scripts and documented in the project repository.

---

## 11. Contact

For questions or clarifications regarding this design document, contact the Product Owner or Technical Lead.

---

**End of Document**