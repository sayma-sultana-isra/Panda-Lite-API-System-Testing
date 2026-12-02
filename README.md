# Panda-Lite API — System Testing

A Software Testing & Quality Assurance (STQA) assignment focused on systematic testing of the **Panda-Lite Food Delivery REST API** using Postman. This project documents the test planning, execution, validation, and defect identification process across the application's core API functionalities.

## Course Information

| Field | Details |
|---|---|
| Course Code | CSE 4495 |
| Course Name | Software Testing & Quality Assurance |
| Faculty | Mobaswirul Islam (MoIsm) |
| Section | A |

## Team Members

| Name | Student ID |
|---|---|
| Md Fazley Rabbi | 0112230944 |
| Sayma Sultana | 0112230948 |

## Project Overview

Panda-Lite is a lightweight food-delivery REST API that supports interactions among customers, restaurants, and delivery riders. Customers can place orders, restaurants can manage menus and process orders, and riders can claim and deliver orders.

The system follows a defined order lifecycle:

`placed → accepted → preparing → ready_for_pickup → picked_up → delivered`

Order cancellation and restaurant/rider ratings are also subject to specific business rules.

The objective of this assignment was to evaluate the API's functional correctness, input validation, authentication, authorization, business logic, and error handling through positive and negative test scenarios.

## Testing Scope

The testing covered the following functional areas:

### 1. Authentication
- User registration and login
- Required-field validation
- Invalid role handling
- Duplicate email validation
- Password length validation
- Authentication and token-related checks

### 2. Restaurant Management
- Restaurant creation and retrieval
- Restaurant information updates
- Ownership and role-based authorization
- Restaurant filtering and sorting
- Missing or invalid resource handling

### 3. Menu Management
- Menu item creation and retrieval
- Menu item updates
- Price and stock validation
- Restaurant ownership verification
- Availability and filtering checks

### 4. Order Management
- Order creation and validation
- Order listing and retrieval
- Role-based order visibility
- Order timeline retrieval
- Available orders for riders
- Filtering and sorting operations

### 5. Order Lifecycle Management
- Order status transitions
- Rider order claiming
- Repeated claim attempts
- Order cancellation and cancellation fees
- Authorization of restaurant owners and assigned riders

### 6. Ratings
- Restaurant and rider ratings
- Rating score and target validation
- Rating eligibility based on order status
- Duplicate rating prevention
- Restaurant rating retrieval and filtering

## Tools & Technologies

- **Postman:** API request execution and organization
- **Postman Tests (JavaScript):** Automated response assertions and validation
- **REST API:** HTTP methods, endpoints, request headers, parameters, and JSON payloads
- **JWT Authentication:** Token-based authorization testing
- **Markdown:** Test documentation and reporting

## Testing Approach & Methodology

The assignment involved designing and executing positive and negative test cases against the available API endpoints.

Key testing activities included:

- Validating HTTP status codes and response structures.
- Checking required fields, data types, and input constraints.
- Testing authentication and role-based access restrictions.
- Verifying resource ownership and authorization rules.
- Evaluating order lifecycle transitions and business constraints.
- Testing invalid IDs, missing resources, and malformed inputs.
- Checking filtering and sorting functionality.
- Inspecting response payloads for unexpected or sensitive data exposure.
- Using automated Postman assertions to validate API responses.
- Recording actual results against expected results and documenting failures.

Each API response includes a `_lab.requestId`, which was used in the report to trace test cases and associate observed defects with supporting evidence.

## Identified Defects

During testing, **15 distinct defects (D1–D15)** were documented and grouped by their root causes.

The major findings included:

| Category | Identified Issues |
|---|---|
| Authorization & Security | Unauthorized restaurant updates, unauthorized order access, sensitive data exposure, and incorrect role permissions |
| Input Validation | Negative price handling, insufficient password validation, and case-sensitive email uniqueness |
| Order Management | Invalid lifecycle transitions, repeated order claims, and incorrect rider authorization |
| Resource Handling | Internal server errors instead of appropriate not-found responses |
| Filtering & Business Logic | Incorrect restaurant filtering, timestamp filtering, and cancellation fee calculation |
| Ratings | Duplicate ratings allowed for the same order and target |
| API Response Consistency | Response structures inconsistent with documented formats |

**Critical security and functional findings** included unauthorized access to order details, exposure of a customer's password hash in an order response, unauthorized order status updates, and the ability to skip required order lifecycle stages.

The complete reproduction steps, expected and actual results, severity levels, and supporting test case IDs are documented in the System Testing Report.

## Team Contributions

### Md Fazley Rabbi
- Tested Authentication and Restaurant Management endpoints.
- Covered Order Lifecycle functionalities, including order timelines, available-order queues, rider claiming, status transitions, and cancellation.
- Tested internal and testing-support endpoints.
- Identified and documented authorization, validation, and business-logic defects.

### Sayma Sultana
- Tested Menu Item Management endpoints.
- Covered Order Creation, Listing, and Retrieval.
- Tested Ratings functionality.
- Identified and documented input-validation, access-control, and data-exposure defects.

Both team members contributed to the overall testing process and defect documentation.

## Repository Contents

This repository contains the two primary deliverables submitted for the assignment:

| File | Description |
|---|---|
| `0112230944_0112230948_SystemTesting.json` | Postman collection containing API requests, test scripts, assertions, and saved response examples. |
| `0112230944_0112230948_SystemTestingReport.md` | Detailed system testing report containing the introduction, test plan, test cases, defect reports, and individual reflections. |

## How to Use the Postman Collection

1. Download or clone this repository.
2. Open Postman.
3. Select **Import** and choose `0112230944_0112230948_SystemTesting.json`.
4. Configure the required collection/environment variables, including the API base URL, STQA key, authentication tokens, and relevant resource IDs.
5. Ensure access to the Panda-Lite API through the designated STQA Gateway.
6. Execute the requests individually or use the Collection Runner.
7. Review the **Test Results** tab to inspect automated assertion outcomes.

**Note:** Valid API access credentials, environment configuration, and resource identifiers are required to execute the requests successfully. The collection also contains saved response examples for reference.

## Learning Outcomes

Through this assignment, we gained practical experience in:

- Designing structured API test plans and test cases.
- Performing positive and negative testing.
- Automating API validations using Postman and JavaScript.
- Understanding authentication, authorization, and role-based access control.
- Testing complex business rules and state transitions.
- Identifying security vulnerabilities and functional defects.
- Writing structured defect reports with reproducible steps and severity classifications.
- Collaborating on a software quality assurance project.

## Academic Context

This repository is maintained as an academic submission for the **Software Testing & Quality Assurance (CSE 4495)** course. It represents our practical work in API system testing, test automation, defect analysis, and technical documentation.

---

**Project:** Panda-Lite API — System Testing  
**Course:** CSE 4495 — Software Testing & Quality Assurance  
**Section:** A
