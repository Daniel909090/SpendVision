# SpendVision

\<p align="center">
&#x20; \<img src="images/SpendVision_app_logo_ext.png" width="250">
\</p>

## Overview

SpendVision is an Android-based personal finance application designed to convert receipt images into structured financial data and transform that data into actionable financial insight.

The platform combines OCR processing, data parsing, local persistence, automated categorisation, analytics, JSON-based data exchange, and external AI workflow integration.

It is designed to reduce manual financial tracking and provide users with a more structured view of their spending behaviour, recurring commitments, and long-term financial obligations.

---

## Business Purpose

SpendVision addresses a common problem in personal and small-business financial management: financial data is often fragmented, manually entered, and difficult to analyse consistently.

The application enables users to scan or upload receipts and automatically extract key information such as:

- merchant name
- transaction date
- product details
- quantities
- prices
- total transaction value

The resulting data is structured, stored, categorised, and made available for further analysis.

SpendVision also supports the tracking of longer-term commitments including:

- mortgages
- subscriptions
- loans
- vehicle finance agreements

This provides a single workflow for both day-to-day spending and ongoing financial commitments.

---
## Current Implementation Status

SpendVision is currently being used as a **pilot implementation within a business environment**.

The pilot is being used to evaluate the solution under practical operating conditions, including:

- receipt capture accuracy
- OCR reliability
- parsing quality
- categorisation consistency
- financial data storage
- reporting usefulness
- workflow integration
- overall operational value

The pilot provides an opportunity to validate the complete end-to-end workflow in a real business context before wider adoption.


---

## Core Workflow

```text
Receipt Image
        ↓
Google ML Kit OCR
        ↓
ReceiptParserService
        ↓
Data Validation & Categorisation
        ↓
SQLite Database
        ↓
Analytics / JSON Export
        ↓
OpenClaw Financial Advisor
        ↓
Financial Insights & Recommendations
```

The architecture separates data capture, parsing, persistence, analytics, and external intelligence into distinct processing stages.

---

## Key Capabilities

- Android receipt scanning
- OCR-based text extraction
- Structured receipt parsing
- Automatic product categorisation
- Food sub-category analysis
- Local SQLite persistence
- Historical spending analysis
- Long-term commitment tracking
- Historical price monitoring
- JSON export
- External workflow integration
- AI-assisted financial analysis
- Automated reporting and recommendations

---

## Data Processing

SpendVision uses Google ML Kit OCR to extract text from receipt images.

The `ReceiptParserService` processes the OCR output and converts unstructured receipt text into structured application data.

Typical extracted fields include:

- merchant
- date
- product name
- quantity
- unit price
- total price

The processed data is then categorised and stored in the local database for later analysis.

---

## Categorisation

Transactions and products are grouped into spending categories such as:

- groceries
- transport
- utilities
- clothing
- entertainment
- household expenses

Food-related purchases can also be classified into more detailed groups, including:

- fruit
- vegetables
- snacks
- drinks
- other food categories

This allows the application to produce more detailed spending analysis and category-based reporting.

---

## Data Persistence

SpendVision uses SQLite for local structured data storage.

The database supports:

- receipt history
- product records
- category data
- transaction values
- price history
- financial commitments
- analytics data

This design allows the application to analyse spending patterns across time rather than treating each receipt as an isolated transaction.

---

## Financial Commitment Tracking

The application also supports longer-term financial obligations.

Users can track:

- original commitment value
- outstanding balance
- repayment schedule
- recurring payment amount
- expected completion date

This extends SpendVision beyond receipt management into broader financial planning and monitoring.

---

## OpenClaw Integration

SpendVision integrates with an OpenClaw Financial Advisor workflow.

Structured financial data is exported from the Android application in JSON format and passed to the external workflow for further analysis.

The workflow can evaluate:

- category spending
- recurring expenses
- high-cost areas
- unusual transactions
- historical price changes
- financial commitments
- opportunities for cost reduction

---



## Software Engineering Areas Demonstrated

SpendVision demonstrates practical software engineering across:

- Android application development
- OCR integration
- service-layer design
- structured data extraction
- relational data modelling
- SQLite persistence
- JSON serialisation
- external workflow integration
- application state management
- analytics pipelines
- modular architecture
- multi-stage data processing
- exception and data-flow handling

---

## Architecture

```text
Android UI
   |
   +-- Receipt Capture
   |
   +-- OCR Layer
   |
   +-- Receipt Parsing Service
   |
   +-- Categorisation Logic
   |
   +-- SQLite Persistence
   |
   +-- Analytics Layer
   |
   +-- JSON Export
   |
   +-- OpenClaw Integration
```

The architecture separates user interaction, data acquisition, processing, persistence, analytics, and external integration.

This improves maintainability and makes each stage easier to test, debug, and extend independently.

---

## Engineering Challenges

The project addresses several practical engineering challenges, including:

- converting inconsistent OCR output into reliable structured data
- handling varied receipt formats
- validating extracted values
- mapping products into meaningful categories
- maintaining historical transaction data
- tracking recurring and long-term commitments
- exchanging structured data between systems
- keeping analytics aligned with persisted data
- coordinating multiple processing stages within the application

---

## Business Value

SpendVision is intended to improve financial visibility by reducing manual data entry and converting raw transaction data into structured information that can be reviewed and analysed.

The system supports:

- faster expense capture
- improved spending visibility
- easier identification of recurring costs
- better monitoring of long-term commitments
- automated financial summaries
- more informed budgeting decisions

---


## Goal

The goal of SpendVision is to provide a structured and automated financial-data workflow that transforms everyday transaction information into useful financial intelligence.

The project combines receipt capture, OCR, data validation, categorisation, persistence, analytics, and automated reporting within a single application architecture.

Its current pilot implementation is intended to demonstrate the practical value of the system and assess its suitability for broader operational use.
