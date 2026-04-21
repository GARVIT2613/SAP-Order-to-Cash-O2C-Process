# SAP Configuration Guide – Order-to-Cash (O2C) 

---

## 📌 Overview

This document provides a **detailed SAP configuration (SPRO-level)** required to implement the **Order-to-Cash (O2C) process** with advanced features such as **credit management, pricing, delivery handling, and returns processing**.

---

## 🔧 Step 1: Define Sales Document Types

### Path:

SPRO → Sales and Distribution → Sales → Sales Documents → Sales Document Header

### Configuration:

* Inquiry → IN
* Quotation → QT
* Sales Order → OR
* Return Order → RE

### Key Settings:

* Number Range Assignment
* Document Pricing Procedure
* Delivery Relevance

### Advanced Feature:

✔ Configure **document flow linkage** between Inquiry → Quotation → Order

---

## 🔧 Step 2: Item Category Configuration

### Path:

SPRO → SD → Sales → Sales Documents → Item Categories

### Configuration:

* Define Item Category (TAN – Standard Item)
* Control:

  * Billing relevance
  * Delivery relevance
  * Pricing applicability

### Advanced Feature:

✔ Configure different item categories for:

* Returns
* Free goods
* Text items

---

## 🔧 Step 3: Schedule Line Category

### Path:

SPRO → SD → Sales → Schedule Lines

### Configuration:

* Define schedule line category (CP)
* Link with movement type (601 – PGI)

### Advanced Feature:

✔ Enable **availability check (ATP)**
✔ Configure transfer of requirements to MRP

---

## 🔧 Step 4: Pricing Configuration

### Path:

SPRO → SD → Basic Functions → Pricing → Pricing Control

### Configuration:

* Define Condition Types:

  * PR00 (Base Price)
  * K004 (Material Discount)
* Define Pricing Procedure
* Assign Pricing Procedure to Sales Area

### Advanced Feature:

✔ Maintain **access sequences**
✔ Enable **customer-specific pricing**
✔ Configure **dynamic discounts**

---

## 🔧 Step 5: Availability Check (ATP)

### Path:

SPRO → SD → Basic Functions → Availability Check

### Configuration:

* Define Checking Group
* Assign to Material Master
* Configure Checking Rule

### Advanced Feature:

✔ Real-time stock validation
✔ Prevent over-selling

---

## 🔧 Step 6: Delivery Configuration

### Path:

SPRO → Logistics Execution → Shipping

### Configuration:

* Define Shipping Points
* Assign Shipping Point to Plant
* Define Delivery Type (LF)

### Advanced Feature:

✔ Enable **partial delivery settings**
✔ Configure **route determination**

---

## 🔧 Step 7: Picking & Packing Configuration

### Path:

SPRO → Logistics Execution → Warehouse Management

### Configuration:

* Define Picking Location
* Assign Storage Location

### Advanced Feature:

✔ Handling Unit Management
✔ Batch Management (if required)

---

## 🔧 Step 8: Post Goods Issue (PGI) Setup

### Path:

SPRO → Logistics Execution → Shipping → Goods Issue

### Configuration:

* Link Delivery with Movement Type (601)

### System Impact:

* Inventory reduced (MM)
* Cost of Goods Sold updated (FI)

---

## 🔧 Step 9: Billing Configuration

### Path:

SPRO → SD → Billing → Billing Documents

### Configuration:

* Define Billing Type (F2 – Invoice)
* Define Credit Memo Type
* Assign Billing Relevance

### Advanced Feature:

✔ Billing split criteria
✔ Invoice list processing

---

## 🔧 Step 10: Credit Management

### Path:

SPRO → Financial Supply Chain → Credit Management

### Configuration:

* Define Credit Control Area
* Assign to Company Code
* Maintain Customer Credit Limits

### Advanced Feature:

✔ Automatic credit check during VA01
✔ Order blocking for credit limit exceed

---

## 🔧 Step 11: Returns Configuration

### Path:

SPRO → SD → Sales → Sales Documents → Returns

### Configuration:

* Define Return Order Type (RE)
* Configure Return Delivery
* Define Credit Memo Process

### Advanced Feature:

✔ Refund automation
✔ Replacement order linkage

---

## 🔧 Step 12: Account Determination (VKOA)

### Path:

SPRO → SD → Basic Functions → Account Assignment → Revenue Account Determination

### Configuration:

* Link:

  * Chart of Accounts
  * Sales Organization
  * Customer Account Group
  * Material Account Assignment Group

### Advanced Feature:

✔ Automatic revenue posting to FI
✔ Integration with G/L Accounts

---

## 🔧 Step 13: Integration with FI

### Configuration:

* Billing → FI Posting
* PGI → Cost Posting

### Financial Impact:

* Revenue Recognition
* Accounts Receivable Updated

---

## ⚠️ Important Configuration Notes

* Pricing procedure must be correctly assigned
* Credit management must be activated
* Material master must have correct views
* Delivery & billing integration must be validated

---

## 📊 Final System Capability

After configuration, the system supports:

✔ Complete O2C cycle
✔ Real-time inventory tracking
✔ Automated billing & financial posting
✔ Credit risk management
✔ Returns and refund processing

---

## 🔥 Advanced Highlights

* ATP-based availability check
* Credit limit enforcement
* Pricing automation
* Delivery optimization
* Seamless SD–MM–FI integration

---

## ✅ Conclusion

This configuration setup enables a **fully functional, enterprise-level Order-to-Cash process in SAP**, supporting both standard operations and advanced real-world business scenarios. It ensures **automation, accuracy, and scalability across the sales lifecycle**.
