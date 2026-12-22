
# \## Sell Prescription-Only Medicine

# 

# Description: Ensures prescription-only medicine is billed only after the Pharmacist confirms the prescription.

# 

# Feature details: The Cashier can bill prescription-only medicine only when the Pharmacist has confirmed the prescription.

# 

# Expected result: Prescription-only medicine can be billed only after Pharmacist confirmation.


# \## Create a Bill for a Walk-in Customer

# 

# Description: Allows the Cashier to prepare a bill for a customer purchasing medicine in the pharmacy.

# 

# Feature details: The Cashier adds medicines and quantities to a bill. Expired or out-of-stock medicines cannot be added. Stock is reduced after the bill is saved.

# 

# Expected result: The bill shows items, quantities, and total price; expired or out-of-stock medicine cannot be added; stock decreases after saving the bill.


\## Cashier Login



Description: Allows the Cashier to access the billing panel.



Feature details: The Cashier enters login credentials and accesses the Cashier Dashboard after successful authentication.


# \## Search Medicine



# 

# Description: Allows the Cashier to find a medicine quickly by its name.

# 

# Feature details: The Cashier searches by medicine name and the system displays matching results.

# 

# Expected result: Matching medicines appear in the search results.

# Implemented Features

### 5. Receive Payment

**Description:** Allows the cashier to receive payments from customers.

**Feature details:**
- Accept Cash, Card, and Mobile Banking payments.
- Calculate the total payable amount.
- Confirm successful payments.
- Update payment status to Paid.

MALIHA — Prescription and Customer Account Management

1. Pharmacist Features

Feature 1: View Uploaded Prescriptions

User Story:

As a Pharmacist, I want to view uploaded prescriptions so that I can check if the prescription is valid.

Acceptance Criteria:

The pharmacist can view prescriptions uploaded by customers.

The prescription image opens with the corresponding order details.

The pharmacist can review the prescription before processing the order.



Feature 2: Approve a Prescription Order

User Story:

As a Pharmacist, I want to approve a prescription order so that only valid orders are processed.

Acceptance Criteria:

The pharmacist can approve a valid prescription order.

The order status changes to "Approved".

The customer can see the updated order status.



Feature 3: Reject a Prescription Order

User Story:

As a Pharmacist, I want to reject a prescription order with a reason so that invalid orders are stopped.

Acceptance Criteria:

The pharmacist can reject an invalid prescription order.

The pharmacist must provide a rejection reason.

The order status changes to "Rejected".

The customer can see the rejection reason.

The deducted stock is restored.

Any applicable online payment is refunded.



2. Customer Features

Feature 4: Register an Account

User Story:

As a Customer, I want to register an account so that I can use the online pharmacy service.

Acceptance Criteria:

The customer can enter the required registration information.

The system creates a customer account.

The customer can log in using the registered credentials.



Feature 5: Customer Login

User Story:

As a Customer, I want to log in to the system so that I can access my account.

Acceptance Criteria:

The customer can enter their registered login credentials.

The system verifies the credentials.

The customer homepage appears after successful login.

Invalid credentials display an appropriate error message.# Implemented Features




