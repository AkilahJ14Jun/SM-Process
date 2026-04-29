# Requirements Document (EARS Format)  
**Product:** Modular Financial Accounting Web App for Foundry Business (India)  
**Version:** 1.0  
**Date:** [Insert Date]  
**Technical Stack:** React.js, Next.js, Node.js, Tailwind CSS, MySQL Community Edition  
**Reference Document:** Accounts_Year_End_Design_Guide (Database Design)

---

## 1. User Stories

### User Story 1: Receive Metal for Job Order via Delivery Challan (DC)
**As a foundry operator,**  
I want to record the receipt of metal for a job order using a Delivery Challan (DC),  
so that all relevant material and order details are captured for traceability and accounting.

**Acceptance Criteria (EARS):**
- **WHERE** a Delivery Challan is received from a customer,  
  **THEN** the system allows entry of metal details including length, height, diameter, material type, required hardness range, total weight, and quantity received.
- **IF** the DC is provided,  
  **THEN** the system auto-generates a unique receipt record linked to the DC.
- **WHILE** entering data,  
  **THEN** validation is performed for required fields and numeric values.
- **WHERE** the shape is specified (round, square, rectangle),  
  **THEN** a pictorial selection is available and must be marked.

---

### User Story 2: Create Work Order for Orders Without Delivery Challan
**As a foundry operator,**  
I want to create a work order when a job order is received without a Delivery Challan,  
so that the order can be tracked internally.

**Acceptance Criteria (EARS):**
- **IF** a job order is received without a DC,  
  **THEN** the system prompts to create a work order with mandatory details (customer, material, quantity, etc.).
- **WHEN** a work order is created,  
  **THEN** it is assigned a unique identifier and linked to subsequent process tracking.
- **WHERE** the work order is selected,  
  **THEN** associated materials and processes can be tracked against it.

---

### User Story 3: Prepare Work In Progress (WIP) Tag
**As a foundry process manager,**  
I want to generate and update a WIP tag for each received material,  
so that every processing step is tracked and auditable.

**Acceptance Criteria (EARS):**
- **WHEN** material is received (via DC or work order),  
  **THEN** a WIP tag is automatically generated with fields for serial number, date, customer DC, part details, process steps, visual inspection, hardness requirements, and remarks.
- **WHERE** a process step is completed,  
  **THEN** the WIP tag is updated with date, process, hardness observed, remarks, and a digital signature.
- **IF** a field on the WIP tag is left blank at a required stage,  
  **THEN** the system prevents progression to the next step until it is filled.
- **WHILE** the material moves through multiple processes,  
  **THEN** each update is timestamped and linked to the corresponding process.

---

### User Story 4: Track and Manage Multiple Foundry Processes
**As a process supervisor,**  
I want to track each process (e.g., case hardening, through hardening) applied to a job,  
so that process compliance and quality can be verified.

**Acceptance Criteria (EARS):**
- **WHERE** a specific process is selected for a job,  
  **THEN** the system displays the corresponding process form with relevant fields.
- **WHEN** a process is completed,  
  **THEN** the completion is recorded on the WIP tag and process form, with hardness and inspection details.
- **IF** a process is not applicable for a given material type,  
  **THEN** the system restricts selection of that process.
- **WHEN** viewing a job's history,  
  **THEN** all process steps, dates, and responsible personnel are visible.

---

### User Story 5: Generate Metallurgical Test Report (MTR)
**As a quality controller,**  
I want to prepare and issue a Metallurgical Test Report for completed job orders,  
so that compliance and quality records are maintained.

**Acceptance Criteria (EARS):**
- **WHEN** a job order is marked as complete,  
  **THEN** the system prompts to generate an MTR with all required fields (customer, part details, DC reference, process history, hardness observed, inspector/approver).
- **WHERE** multiple sample hardness readings are available (up to 10),  
  **THEN** all are included in the report.
- **IF** required fields in the MTR are missing,  
  **THEN** the report cannot be finalized until they are provided.
- **WHEN** the MTR is approved,  
  **THEN** it is stored and linked to the corresponding job and DC.

---

### User Story 6: Prepare and Issue Company Delivery Challan for Dispatch
**As a dispatch officer,**  
I want to create a company DC for dispatching completed orders,  
so that the delivery is properly documented and linked to the original order.

**Acceptance Criteria (EARS):**
- **WHEN** a job order is completed and approved,  
  **THEN** a company DC can be generated referencing the original customer DC or work order.
- **WHERE** the dispatch details are entered (description, quantity, work done),  
  **THEN** the system auto-fills reference to the original order and validates quantities.
- **IF** the dispatched quantity does not match the completed quantity,  
  **THEN** the system flags a discrepancy for resolution.
- **WHEN** the company DC is issued,  
  **THEN** it is linked to the job and stored for audit.

---

### User Story 7: Integrated Billing and Inventory Management
**As an accounts manager,**  
I want the system to automatically update inventory and generate accounting entries for all material movements and completed jobs,  
so that financial records are always accurate and up to date.

**Acceptance Criteria (EARS):**
- **WHEN** material is received or dispatched,  
  **THEN** inventory levels are updated accordingly following the golden rules of accounting.
- **WHERE** a sale or job completion occurs,  
  **THEN** a billing entry is created and linked to the relevant job or DC.
- **IF** a transaction violates accounting rules (e.g., negative inventory),  
  **THEN** the system prevents the transaction and raises an error.
- **WHEN** preparing vouchers, invoices, or credit notes,  
  **THEN** all relevant transaction details are pre-filled and can be reviewed/edited as needed.

---

### User Story 8: Generate Tax Invoices, Credit Notes, and Account Vouchers
**As an accounts executive,**  
I want to generate tax-compliant invoices, credit notes, and vouchers directly from completed jobs or dispatches,  
so that all financial documents are accurate and traceable.

**Acceptance Criteria (EARS):**
- **WHEN** a job is dispatched or billed,  
  **THEN** the system allows generation of a tax invoice with all mandatory fields (customer, description, quantity, rate, tax, total).
- **IF** a return or credit is required,  
  **THEN** a credit note can be generated referencing the original invoice.
- **WHERE** vouchers are prepared,  
  **THEN** they are posted to the correct accounts according to the golden rules.
- **WHEN** the system is used to settle bills,  
  **THEN** all related transactions are reconciled and marked as settled.

---

## 2. Non-Functional Requirements

- **Data Integrity:** All accounting entries must follow the three golden rules of accounting.
- **Audit Trail:** Every update to WIP tags, process forms, and reports must be timestamped and user-signed.
- **Security:** Access to sensitive accounting and quality records is role-based.
- **Compliance:** The system must support GST (India) and other statutory requirements for invoices and reports.
- **Database Design:** The backend database must strictly adhere to the schema and relationships outlined in the "Accounts_Year_End_Design_Guide" document.

---

## 3. Out of Scope

- Support for non-foundry industries or processes.
- Integration with external ERP or CRM systems (unless specified).
- Advanced AI-based process optimization.

---

## 4. Glossary

- **DC:** Delivery Challan
- **WIP Tag:** Work In Progress Tag
- **MTR:** Metallurgical Test Report
- **Golden Rules of Accounting:** Standard accounting principles for handling debits and credits.

---

## 5. Dependencies

- Database schema must be implemented as per "Accounts_Year_End_Design_Guide".
- All process forms and reports must map directly to the database entities and relationships.

---

**Prepared by:** [Your Name]  
**Reviewed by:** [Reviewer Name]  
**Approved by:** [Approver Name]