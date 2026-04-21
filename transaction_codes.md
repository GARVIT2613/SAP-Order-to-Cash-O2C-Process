# SAP Transaction Codes – Order-to-Cash (O2C) 

---

## 📌 Overview

This document provides a **comprehensive list of SAP Transaction Codes (T-Codes)** used in the **Order-to-Cash (O2C) process**, including advanced scenarios such as **returns, credit management, delivery tracking, and financial reporting**.

---

## 👤 1. Master Data Management

| Process                     | T-Code | Description                     |
| --------------------------- | ------ | ------------------------------- |
| Business Partner Creation   | BP     | Create/maintain customer master |
| Customer Creation (Classic) | XD01   | Create customer (legacy)        |
| Change Customer             | XD02   | Modify customer data            |
| Display Customer            | XD03   | View customer details           |
| Material Creation           | MM01   | Create material master          |
| Change Material             | MM02   | Modify material                 |
| Display Material            | MM03   | View material details           |

### 🔹 Advanced Notes:

* BP is used in **S/4HANA (recommended)**
* XD01/XD02 used in **ECC systems**

---

## 📄 2. Pre-Sales Documents

| Process           | T-Code | Description              |
| ----------------- | ------ | ------------------------ |
| Create Inquiry    | VA11   | Capture customer inquiry |
| Change Inquiry    | VA12   | Modify inquiry           |
| Display Inquiry   | VA13   | View inquiry             |
| Create Quotation  | VA21   | Create quotation         |
| Change Quotation  | VA22   | Modify quotation         |
| Display Quotation | VA23   | View quotation           |

### 🔹 Advanced Features:

* Supports **pricing simulation**
* Used for **sales forecasting**

---

## 📦 3. Sales Order Processing

| Process             | T-Code | Description            |
| ------------------- | ------ | ---------------------- |
| Create Sales Order  | VA01   | Create new sales order |
| Change Sales Order  | VA02   | Modify order           |
| Display Sales Order | VA03   | Display order          |
| Sales Order List    | VA05   | List all sales orders  |

### 🔹 System Checks:

* Availability Check (ATP)
* Credit Limit Validation

### 🔹 Advanced Notes:

* Orders may be **blocked due to credit or incomplete data**

---

## 🚚 4. Delivery & Logistics

| Process          | T-Code | Description               |
| ---------------- | ------ | ------------------------- |
| Create Delivery  | VL01N  | Create outbound delivery  |
| Change Delivery  | VL02N  | Modify delivery / PGI     |
| Display Delivery | VL03N  | View delivery             |
| Delivery List    | VL06O  | Outbound delivery monitor |

### 🔹 Advanced Features:

* Partial delivery handling
* Shipment tracking
* Picking & packing integration

---

## 📤 5. Goods Movement (PGI)

| Process                   | T-Code | Description            |
| ------------------------- | ------ | ---------------------- |
| Post Goods Issue          | VL02N  | Execute PGI            |
| Display Material Document | MB03   | View material movement |

### 🔹 System Impact:

* Inventory reduced
* Accounting entry generated

---

## 🧾 6. Billing & Invoicing

| Process               | T-Code | Description               |
| --------------------- | ------ | ------------------------- |
| Create Invoice        | VF01   | Generate billing document |
| Change Invoice        | VF02   | Modify invoice            |
| Display Invoice       | VF03   | View invoice              |
| Billing Document List | VF05   | List invoices             |

### 🔹 Advanced Features:

* Billing split
* Credit memo processing
* Invoice correction

---

## 💰 7. Financial Accounting (FI)

| Process             | T-Code | Description                 |
| ------------------- | ------ | --------------------------- |
| Incoming Payment    | F-28   | Record customer payment     |
| Customer Line Items | FBL5N  | View open/cleared items     |
| Display Document    | FB03   | Display accounting document |

### 🔹 Advanced Features:

* Partial payment handling
* Residual clearing
* Real-time receivables tracking

---

## 🔄 8. Returns & Refunds

| Process             | T-Code | Description             |
| ------------------- | ------ | ----------------------- |
| Create Return Order | VA01   | Create return request   |
| Return Delivery     | VL01N  | Process return shipment |
| Credit Memo         | VF01   | Generate refund         |

### 🔹 Advanced Features:

* Refund processing
* Replacement order handling

---

## 📊 9. Reporting & Monitoring

| Process            | T-Code | Description                 |
| ------------------ | ------ | --------------------------- |
| Sales Order Report | VA05   | List of sales orders        |
| Delivery Monitor   | VL06O  | Track deliveries            |
| Billing Report     | VF05   | Invoice tracking            |
| Customer Balance   | FD10N  | Customer financial overview |

### 🔹 Advanced Features:

* Real-time monitoring
* End-to-end document tracking

---

## 🔍 10. Document Flow & Tracking

| Process               | T-Code | Description              |
| --------------------- | ------ | ------------------------ |
| Display Document Flow | VA03   | View full document chain |

### 🔹 Includes:

* Inquiry → Quotation → Order
* Delivery → Billing → Payment

---

## 🔐 11. Credit Management

| Process             | T-Code      | Description                |
| ------------------- | ----------- | -------------------------- |
| Display Credit Data | FD32        | Customer credit management |
| Credit Exposure     | UKM_MY_DCDS | Credit overview (S/4HANA)  |

### 🔹 Advanced Features:

* Credit limit checks
* Risk management
* Order blocking

---

## ⚙️ 12. Configuration & Setup (SPRO)

| Process               | T-Code | Description             |
| --------------------- | ------ | ----------------------- |
| SAP Configuration     | SPRO   | Full configuration path |
| Account Determination | VKOA   | Revenue account mapping |

---

## 📌 Quick Reference Summary

| Category    | Key T-Code |
| ----------- | ---------- |
| Customer    | BP         |
| Material    | MM01       |
| Sales Order | VA01       |
| Delivery    | VL01N      |
| PGI         | VL02N      |
| Billing     | VF01       |
| Payment     | F-28       |

---

## 🔥 Advanced Highlights

* End-to-end O2C coverage
* Includes SD + FI + MM integration
* Supports real-world scenarios
* Covers both ECC and S/4HANA

---

## ✅ Conclusion

This advanced transaction code reference provides a **complete toolkit for executing and managing the SAP Order-to-Cash process**, covering all stages from **customer creation to financial settlement**, including advanced business scenarios and system integrations.
