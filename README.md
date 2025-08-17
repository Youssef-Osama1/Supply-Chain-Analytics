# 📦 Supply Chain Analytics Dashboard  

## 📌 Project Overview  
This project focuses on analyzing a company's **Supply Chain** to uncover key challenges affecting sales, inventory, and shipping performance.  
The goal is to provide actionable insights and recommendations that enhance **operational efficiency**, reduce inefficiencies, and support **data-driven decision-making**.  

The dashboard was designed for:  
- **Sales Manager** → to track revenue, profit, and customer demand.  
- **Inventory Manager** → to monitor stock levels, costs, and warehouse efficiency.  
- **Shipping Manager** → to evaluate delivery performance, delays, and logistics issues.  

---

## 🗂 Dataset  
The analysis is based on a real-world dataset containing **orders, shipments, inventory, and fulfillment data**.  

**Main Tables Used:**  
- **Orders & Shipments** → details of orders, customers, shipment dates, delivery times.  
- **Inventory** → monthly stock levels, cost per unit, and inventory value per product.  
- **Fulfillment** → warehouse fulfillment days.  
- **Product** → product details (category, department).  
- **Date** → calendar table for time-based analysis.  

---

## 🛠 Data Preparation  
- Removed irrelevant columns (e.g., Order Time, Order Item ID).  
- Fixed data types and cleaned country names.  
- Removed invalid records (negative or unrealistic shipping times).  
- Created new features:  
  - **Net Sales** = Gross Sales – (Discount × Gross Sales)  
  - **Shipping Time** = Shipment Date – Order Date  
  - **Late Shipment Rate** = Late Orders ÷ Total Orders  
  - **Inventory Value** = Inventory Cost per Unit × Warehouse Inventory  

---

## 📊 Dashboard Sections  
- **Overview**  
- **Sales & Profit Performance**  
- **Inventory Analysis**  
- **Shipping & Delivery Performance**  
- **Profit Decomposition**  

---

## 🔍 Key Insights  
- Stable growth until **Q4 2017**, then a sharp sales drop due to supply chain disruption.  
- 70%+ of orders come from **Fan Shop, Apparel, and Golf** → heavy dependency.  
- **On-Time Delivery only 56.8%**, with high delays in Standard Shipping.  
- Inventory concentrated in few categories (Cleats, Women’s Apparel) → overstock risk.  
- Profit Margin high (70.9%), but discounts cut into profitability.  

---

## ✅ Recommendations  
- Use **demand forecasting** to balance inventory and prevent overstock/stockouts.  
- Improve **shipping reliability** (focus on Standard Mode) and expand logistics partners.  
- Diversify **product portfolio** and reduce dependency on 3 departments.  
- Strengthen **supplier network** and add warehouses outside the US.  
- Run **seasonal promotions** to cover weak months (Jan, Mar, Sep).  