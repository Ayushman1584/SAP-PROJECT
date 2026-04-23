# 📦 SAP P2P Cycle Implementation (Retail & FMCG)

## 📘 Project Overview
This project demonstrates the **end-to-end Procure-to-Pay (P2P) cycle** implemented in **SAP S/4HANA (MM + FI modules)** for a retail & FMCG business scenario.

The case study is based on **Vistara Retail Ltd.**, a fictional multi-location retail company operating across India, handling high-volume FMCG procurement.

---

## 🎯 Objectives
- Implement the **complete P2P lifecycle** in SAP MM
- Configure **organizational structure** (Company Code, Plant, Storage Location, etc.)
- Create and manage **Master Data**
- Execute key SAP transactions:
  - ME51N – Purchase Requisition  
  - ME21N – Purchase Order  
  - MIGO – Goods Receipt  
  - MIRO – Invoice Verification  
  - F110 – Automatic Payment  
- Demonstrate **MM-FI Integration**
- Analyze retail-specific procurement challenges

---

## 🏢 Company Scenario
**Vistara Retail Ltd.**
- Industry: Retail & FMCG Distribution  
- Headquarters: New Delhi, India  
- Stores: 85+  
- Vendors: 200+  
- SAP System: SAP S/4HANA 2023  

---

## 🧱 SAP Organizational Structure
- **Company Code:** VSTR  
- **Plants:**  
  - VS01 – Delhi DC  
  - VS02 – Mumbai DC  
  - VS03 – Bengaluru DC  
- **Storage Locations:**  
  - SL01 – Dry Goods  
  - SL02 – Cold Storage  
- **Purchasing Organization:** VSPO  

---

## 🧩 Modules Used
### SAP MM (Materials Management)
- Purchasing (PR & PO)
- Inventory Management (MIGO)
- Invoice Verification (MIRO)

### SAP FI (Financial Accounting)
- Accounts Payable (AP)
- General Ledger (GL)
- Automatic Payment Program (F110)

---

## 🔄 P2P Process Flow

```
Purchase Requisition (ME51N)
        ↓
Purchase Order (ME21N)
        ↓
Goods Receipt (MIGO)
        ↓
Invoice Verification (MIRO)
        ↓
Automatic Payment (F110)
```

---

## ⚙️ Key Transactions

### 1. Purchase Requisition (ME51N)
- Internal request for materials  
- Triggered manually or via MRP  

### 2. Purchase Order (ME21N)
- Legal document sent to vendor  
- Contains pricing, quantity, delivery details  

### 3. Goods Receipt (MIGO)
- Confirms receipt of goods  
- Updates inventory  
- Triggers accounting entry  

### 4. Invoice Verification (MIRO)
- Performs **3-way matching**:
  - PO vs GR vs Invoice  
- Creates vendor liability  

### 5. Payment Run (F110)
- Automates vendor payments  
- Clears open invoices  

---

## 💰 Accounting Flow

| Step | Transaction | Debit | Credit |
|------|------------|-------|--------|
| GR | MIGO | Stock | GR/IR |
| Invoice | MIRO | GR/IR + Tax | Vendor |
| Payment | F110 | Vendor | Bank |

---

## 📊 Key Features
- ✅ Centralized procurement  
- ✅ Real-time inventory tracking  
- ✅ Automated financial postings  
- ✅ 3-way match validation  
- ✅ GST compliance  
- ✅ Scalable architecture  

---

## ⚠️ Challenges & Solutions

| Challenge | Solution |
|----------|---------|
| Price mismatch in invoices | Configured tolerance limits |
| Missing expiry tracking | Mandatory batch classification |
| GR/IR imbalance | Regular reconciliation (MB5S) |
| Duplicate PRs | Centralized workflow |
| Missing bank data | Vendor master validation |

---

## 🚀 Future Enhancements
- SAP IBP for demand-driven procurement  
- GST e-Invoicing integration  
- Vendor collaboration portal (Ariba)  
- Evaluated Receipt Settlement (ERS)  
- SAP Fiori mobile apps  
- AI-powered analytics  

---

## 🧠 Key Learning Outcomes
- Understanding of **end-to-end SAP P2P cycle**
- Practical exposure to **MM-FI integration**
- Knowledge of **real-world retail procurement challenges**
- Hands-on experience with **core SAP transactions**

---

## 📌 Conclusion
This project successfully demonstrates how SAP transforms procurement from a **manual, decentralized system** into a **fully automated, integrated, and scalable process**, especially in high-volume retail environments.

---

## 👤 Author
**Ayushman Mishra**  
Roll No: 2305206  
