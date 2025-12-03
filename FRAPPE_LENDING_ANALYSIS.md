# Frappe Lending - Open Source LOS Analysis

## Overview

**Frappe Lending** is a comprehensive open-source Loan Management System (LMS) built on top of ERPNext and the Frappe Framework. It's designed to streamline and automate the entire loan lifecycle from loan origination to closure.

**Repository**: https://github.com/frappe/lending
**License**: GNU General Public License (v3)
**Publisher**: Frappe Technologies Pvt. Ltd.
**Framework**: Python-based with Frappe Framework
**Dependencies**: Requires ERPNext

---

## Architecture

### Core Framework Stack

1. **Frappe Framework**: Full-stack web application framework (Python + JavaScript)
   - Database abstraction layer
   - User authentication
   - REST API
   - Document-based ORM

2. **ERPNext**: Business management software for operations, finance, inventory, etc.

3. **Lending App**: Custom Frappe application extending ERPNext

### Module Structure

```
lending/
├── loan_management/       # Core loan operations module
├── loan_origination/     # Loan application and origination
├── config/               # App configuration
├── fixtures/             # Default data fixtures
├── overrides/            # ERPNext doctype overrides
├── patches/              # Database migration patches
├── public/               # Frontend assets (JS, CSS)
├── templates/            # UI templates
├── tests/                # Test suites
└── translations/         # Localization files
```

---

## Key Features

### 1. Loan Products & Management
- Flexible loan product configuration with customizable terms
- Support for multiple loan types:
  - Term loans
  - Line of Credit (LOC)
  - Secured/Unsecured loans
- Interest rate configuration
- Repayment schedule types:
  - Monthly as per repayment start date
  - Pro-rated calendar months
  - Monthly as per cycle date
  - Line of Credit

### 2. Loan Origination System
**Key Doctypes:**
- `Loan Application` (ACC-LOAP-.YYYY.-.#####)
- `Loan Application Document`
- `Loan Origination Settings`

**Application Features:**
- Applicant Types: Employee or Customer
- Auto-creation of Customer, Contact, and Address records
- Duplicate customer detection via phone/email
- Document attachment support
- Workflow integration (Loan Application Workflow)
- Status tracking: Open → Approved → Rejected

**Application Fields:**
- Contact information (email, phone)
- Address details (line 1, line 2, city, state, country, ZIP)
- Loan details (product, amount, rate, reason)
- Security/collateral information (for secured loans)
- Repayment information (method, periods, amount)

### 3. Loan Management
**65+ Doctypes** covering complete loan lifecycle:

**Core Loan Operations:**
- `Loan` - Main loan document
- `Loan Product` - Loan product configuration
- `Loan Disbursement` - Disbursement tracking
- `Loan Repayment` - Repayment processing
- `Loan Demand` - Payment demand generation
- `Loan Interest Accrual` - Interest calculation
- `Loan Adjustment` - Manual adjustments
- `Loan Refund` - Refund processing
- `Loan Write Off` - Write-off handling

**Security & Collateral:**
- `Loan Security` - Security master
- `Loan Security Type` - Security categorization
- `Loan Security Price` - Security valuation
- `Loan Security Assignment` - Collateral assignment
- `Loan Security Release` - Collateral release
- `Loan Security Deposit` - Deposit tracking
- `Loan Security Shortfall` - Shortfall monitoring
- `Pledge` / `Proposed Pledge` / `Unpledge` - Pledge management

**Advanced Features:**
- `Loan Restructure` - Loan restructuring
- `Loan Transfer` - Loan transfer between entities
- `Loan Classification` - Asset classification (NPA tracking)
- `Loan Partner` - Co-lending partner management
- `Loan Freeze` - Account freeze functionality

**Processing & Automation:**
- `Process Loan Interest Accrual` - Automated interest accrual
- `Process Loan Demand` - Automated demand generation
- `Process Loan Classification` - Asset classification processing
- `Process Loan Security Shortfall` - Shortfall processing
- `Process Loan Restructure Limit` - Restructure limit calculation

### 4. Financial Accounting Integration
**Comprehensive Account Configuration:**

**Loan Accounts:**
- Disbursement Account
- Repayment Account (Payment Account)
- Loan Account
- Security Deposit Account
- Suspense Collection Account
- Customer Refund Account
- Subsidy Adjustment Account

**Interest Accounts:**
- Interest Income Account
- Interest Accrued Account
- Interest Receivable Account
- Interest Waiver Account
- Suspense Interest Income
- Broken Period Interest Recovery Account

**Additional Interest Accounts:**
- Additional Interest Income
- Additional Interest Accrued
- Additional Interest Receivable
- Additional Interest Suspense
- Additional Interest Waiver

**Penalty Accounts:**
- Penalty Income Account
- Penalty Accrued Account
- Penalty Receivable Account
- Penalty Waiver Account
- Penalty Suspense Account

**Write-off Accounts:**
- Write Off Account
- Write Off Recovery Account

**Features:**
- Automated GL entry creation
- Real-time financial reporting
- Audit trail maintenance for critical transactions
- Bank reconciliation support
- Accounting dimension support

### 5. Risk & Compliance
- NPA (Non-Performing Asset) tracking
- Days Past Due (DPD) calculation
- Loan classification (Standard, Sub-Standard, Written Off)
- IRAC (Income Recognition and Asset Classification) provisioning
- Sanctioned amount limit enforcement
- Manual NPA marking/unmarking
- Watch period management
- FLDG (First Loss Default Guarantee) trigger tracking

### 6. Repayment Management
**Repayment Methods:**
- Repay Fixed Amount per Period
- Repay Over Number of Periods

**Repayment Features:**
- Repayment schedule generation
- Bulk repayment processing
- Excess amount tracking
- Grace period support
- Penalty interest calculation
- Collection offset sequencing for different asset types
- Broken Period Interest (BPI) recovery methods:
  - Upfront Deduction
  - Amortized Over Tenure
  - Add to First EMI

### 7. Charges & Fees
- Configurable loan charges
- Disbursement charges
- Processing fees
- Prepayment charges
- Adhoc charges
- Charge sharing with partners (co-lending)

### 8. Co-Lending & Partnerships
- Loan partner management
- Co-lending model support
- Loan transfer functionality
- Partner-specific charge sharing
- Multi-partner support per loan product

### 9. Workflow & Automation
**Scheduled Tasks:**
- Daily interest accrual (daily_long)
- Daily loan demand processing (daily_long)
- Security shortfall monitoring (daily_long)
- Loan classification processing (daily_long)
- Auto-close LOC loans (daily_long)
- Monthly restructure limit calculation (monthly_long)

**Document Events:**
- Company validation for loan-related tables
- Sales Invoice integration for demand generation
- Custom field dimension updates

**Workflow States:**
- Loan Application Workflow with configurable states
- Status transitions: Draft → Sanctioned → Partially Disbursed → Disbursed → Active → Closed/Written Off/Settled

### 10. Additional Features
- Multi-company support
- Role-based permissions:
  - Loan Manager
  - Loan LOS User
  - Employee (self-service)
- Moratorium support (EMI or Principal)
- Loan limit management (for LOC)
- Settlement tracking
- Customer creation from loan application
- Dashboard charts and reports
- Global search integration
- Export/import capabilities

---

## Technical Implementation

### Data Model (Key Doctypes)

#### Loan Application
- **Naming**: ACC-LOAP-.YYYY.-.#####
- **Submittable**: Yes
- **Key Fields**: applicant, loan_product, loan_amount, status, repayment_method
- **Validations**:
  - Loan amount vs maximum limit
  - Sanctioned amount limit check
  - Security pledge validation
  - Duplicate customer detection

#### Loan Product
- **Naming**: By fieldname (product_code)
- **Key Configuration**:
  - Rate of interest (yearly %)
  - Maximum loan amount
  - Penalty interest rate
  - Grace period in days
  - Repayment schedule type
  - Days past due threshold for NPA
  - BPI recovery method
  - Account mappings (15+ accounts)
  - Loan charges configuration
  - Co-lending partners

#### Loan
- **Status Flow**: Draft → Sanctioned → Partially Disbursed → Disbursed → Active → Loan Closure Requested → Closed/Written Off/Settled
- **Key Features**:
  - Dynamic status management
  - Automatic calculation of totals
  - Security shortfall tracking
  - NPA marking
  - Account freeze functionality
  - Settlement tracking

### Business Logic Highlights

**Loan Application Processing** (`loan_application.py`):
```python
1. Validate loan amount against limits
2. Set pledge amounts and post-haircut values
3. Calculate repayment schedules
4. Check sanctioned amount limits
5. Create customer records for new applicants
6. Handle duplicate customer detection
7. Create loan security assignments
```

**Interest Calculation:**
- Monthly interest rate: `rate_of_interest / (12 * 100)`
- Supports compound interest calculations
- Broken period interest handling
- Additional interest support

**Repayment Calculation:**
- EMI calculation using amortization formula
- Support for fixed amount or fixed period methods
- Total payable amount and interest calculation
- Balance tracking with rounding

**Security/Collateral:**
- Haircut application on security values
- Post-haircut amount calculation
- Security price validation
- Pledge quantity management
- Maximum loan amount based on securities

---

## Integration Points

### ERPNext Integration
- **Company**: Multi-company support with company-specific loan tables
- **Customer**: Auto-creation and linking
- **Contact**: Contact management
- **Address**: Address management
- **Sales Invoice**: Demand generation and waiver tracking
- **Journal Entry**: Manual adjustment entries
- **Bank Reconciliation**: Payment reconciliation support

### Accounting Integration
- Automated GL entry creation for all transactions
- Support for accounting dimensions
- Cost center tracking
- Bank clearance entries
- Repost functionality for corrections

---

## Roles & Permissions

### Default Roles
- **Loan Manager**: Full access to all loan operations
- **Loan LOS User**: Loan application and origination access
- **Employee**: Self-service loan applications
- **System Manager**: Configuration access

### Permission Levels
- Standard CRUD permissions
- Submit/Cancel workflows
- Status-based restrictions
- Field-level permissions (permlevel)

---

## Scheduled Jobs

### Daily Long Tasks
1. Interest accrual processing
2. Demand generation
3. Security shortfall detection
4. Loan classification updates
5. Auto-close LOC loans

### Monthly Long Tasks
1. Restructure limit recalculation

---

## API & Whitelisted Methods

### Key Whitelisted Functions
- `create_loan()` - Create loan from application
- `create_loan_security_assignment()` - Assign securities
- `get_proposed_pledge()` - Calculate pledge values
- `check_duplicate_customers()` - Duplicate detection

---

## Configuration Files

### hooks.py
- App metadata and configuration
- Document event hooks
- Scheduled task definitions
- Accounting dimension configuration
- Bank reconciliation setup
- Audit trail doctypes
- Global search integration

### Fixtures
- Default roles (Loan %)
- Workflow configurations
- Workflow states
- Workflow action masters

---

## Code Quality & Standards

### Development Practices
- Type annotations (export_python_type_annotations = True)
- Auto-generated type hints for all doctypes
- Pre-commit hooks configured
- Flake8 linting
- Commitlint for commit messages
- Code coverage tracking (codecov)
- CI/CD with GitHub Actions

### Testing
- Comprehensive test suite (`test_loan.py` - 102,499 bytes)
- Before tests setup hook
- Unit tests for all major functions

---

## Strengths

1. **Comprehensive Feature Set**: Covers entire loan lifecycle
2. **Strong Accounting Integration**: Deep integration with ERPNext accounting
3. **Flexibility**: Highly configurable loan products and workflows
4. **Compliance Ready**: NPA tracking, IRAC provisioning, audit trails
5. **Multi-tenancy**: Multi-company support out of the box
6. **Extensibility**: Built on Frappe framework, easy to customize
7. **Open Source**: GPL v3 license, community-driven
8. **Active Development**: Regular updates and improvements
9. **Automation**: Extensive scheduled tasks for routine operations
10. **Co-lending Support**: Built-in partnership and co-lending features

---

## Potential Areas for Enhancement

1. **Advanced Analytics**: More dashboards and reporting capabilities
2. **Credit Scoring**: Integrated credit evaluation system
3. **Document Management**: Enhanced document processing (OCR, auto-extraction)
4. **Mobile Application**: Native mobile app for field operations
5. **APIs**: More RESTful APIs for third-party integrations
6. **Loan Comparison**: Side-by-side product comparison tools
7. **Customer Portal**: Enhanced self-service portal
8. **Communication**: Built-in SMS/email campaign management
9. **Collection Management**: Advanced collection workflows
10. **Risk Modeling**: Predictive analytics for default risk

---

## Use Cases

### Suitable For:
- Financial institutions (Banks, NBFCs)
- Microfinance institutions
- Credit unions
- Fintech startups
- Corporate lending departments
- Peer-to-peer lending platforms
- Equipment financing companies
- Vehicle financing companies
- Personal loan providers

### Loan Types Supported:
- Personal loans
- Business loans
- Home loans
- Vehicle loans
- Education loans
- Equipment financing
- Working capital loans
- Line of credit facilities
- Secured/unsecured loans

---

## Getting Started

### Installation Requirements
1. Frappe Framework
2. ERPNext
3. Python environment
4. Database (MariaDB/PostgreSQL)

### Installation
```bash
# Install using bench
bench get-app lending https://github.com/frappe/lending
bench --site [site-name] install-app lending
```

### Configuration Steps
1. Create Company
2. Configure Loan Products
3. Set up Chart of Accounts
4. Configure Loan Partners (if applicable)
5. Set up Workflows
6. Configure User Roles
7. Create Loan Categories (optional)
8. Configure Loan Demand Offset Orders

---

## Documentation & Support

- **Documentation**: https://docs.frappe.io/lending/introduction
- **Website**: https://frappe.io/lending
- **GitHub**: https://github.com/frappe/lending
- **Issues**: GitHub Issue tracker
- **Community**: Frappe Community Forums

---

## Conclusion

Frappe Lending is a robust, enterprise-grade open-source Loan Origination and Management System. Its comprehensive feature set, strong accounting integration, and flexibility make it suitable for a wide range of lending institutions. The system's architecture follows best practices with clear separation of concerns, extensive automation, and strong compliance capabilities.

The codebase is well-structured, follows Python best practices, includes comprehensive testing, and benefits from the mature Frappe Framework ecosystem. Organizations looking for an open-source LOS/LMS solution with strong customization capabilities should seriously consider Frappe Lending.

---

**Analysis Date**: December 3, 2025
**Repository Status**: Active development
**Latest Commit Analyzed**: Repository cloned on Dec 3, 2025
