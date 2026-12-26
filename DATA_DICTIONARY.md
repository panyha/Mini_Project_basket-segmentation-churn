<div align="center">

# 📖 Data Dictionary

### พจนานุกรมข้อมูล: Retail Customer Analytics Dataset

**ช่วงข้อมูล** 1 กันยายน 2024 – 31 สิงหาคม 2026 (24 เดือน) · **วันอ้างอิง** 31 สิงหาคม 2026 · **สกุลเงิน** บาท (THB)

[ภาพรวม](#-ภาพรวมตารางข้อมูล) •
[คำอธิบายคอลัมน์](#-คำอธิบายคอลัมน์) •
[นิยาม Churn](#-นิยามการเลิกซื้อ-churn) •
[คุณภาพข้อมูล](#-ประเด็นคุณภาพข้อมูล)

</div>

---

## 🗂 ภาพรวมตารางข้อมูล

| ตาราง | จำนวนแถว | จำนวนคอลัมน์ | Primary Key | 1 แถวหมายถึง |
| :--- | ---: | ---: | :--- | :--- |
| [`customers.csv`](#1-customerscsv) | 3,015 | 11 | `customer_id` | ลูกค้า 1 ราย |
| [`products.csv`](#2-productscsv) | 89 | 4 | `product_id` | สินค้า 1 รายการ |
| [`transactions.csv`](#3-transactionscsv) | 66,999 | 12 | `transaction_id` | ใบเสร็จ 1 ใบ |
| [`transaction_items.csv`](#4-transaction_itemscsv) | 375,088 | 7 | `transaction_id` + `line_no` | สินค้า 1 บรรทัดในใบเสร็จ |
| [`support_tickets.csv`](#5-support_ticketscsv) | 1,636 | 7 | `ticket_id` | การติดต่อ 1 ครั้ง |
| [`churn_labels.csv`](#6-churn_labelscsv) | 3,000 | 8 | `customer_id` | ลูกค้า 1 ราย |

> 📎 จำนวนแถวเป็นค่าก่อนลบแถวซ้ำ โดย `customers.csv` และ `transactions.csv` มีแถวซ้ำ จึงต้องลบก่อนใช้คอลัมน์ข้างต้นเป็น Primary Key

```mermaid
erDiagram
    CUSTOMERS ||--o{ TRANSACTIONS : "customer_id"
    TRANSACTIONS ||--|{ TRANSACTION_ITEMS : "transaction_id"
    PRODUCTS ||--o{ TRANSACTION_ITEMS : "product_id"
    CUSTOMERS ||--o{ SUPPORT_TICKETS : "customer_id"
    CUSTOMERS ||--|| CHURN_LABELS : "customer_id"
```

---

## 📋 คำอธิบายคอลัมน์

**สัญลักษณ์:** 🔑 Primary Key · 🔗 Foreign Key · 🎯 ตัวแปรเป้าหมาย · ⛔ ห้ามใช้เป็นตัวแปรนำเข้าของแบบจำลอง Churn

### 1. `customers.csv`

ข้อมูลลักษณะทางประชากรและสมาชิกของลูกค้า

| คอลัมน์ | ชนิด | คำอธิบาย | ค่าที่พบ |
| :--- | :--- | :--- | :--- |
| 🔑 `customer_id` | string | รหัสลูกค้า | `C10001` – `C13000` |
| `signup_date` | date | วันที่สมัครสมาชิก (อาจอยู่ก่อนช่วงข้อมูล) | 2024-08-02 – 2026-06-22 |
| `gender` | string | เพศ (รูปแบบการบันทึกไม่สม่ำเสมอ) | `Male` `male` `M` `m` `Female` `female` `F` `f` |
| `age` | float | อายุ ณ วันอ้างอิง (ปี) | ค่าปกติ 18–69 และค่าผิดปกติ 122–173 |
| `region` | string | ภูมิภาค | Bangkok, Central, North, Northeast, East, South |
| `city_tier` | int | ระดับเมือง | 1 = มหานคร, 2 = เมืองในต่างจังหวัด, 3 = ชนบท |
| `income_bracket` | string | ช่วงรายได้ (บาทต่อเดือน) | `<20k`, `20-40k`, `40-70k`, `70-120k`, `>120k` |
| `membership_tier` | string | ระดับสมาชิก | Bronze, Silver, Gold, Platinum |
| `preferred_channel` | string | ช่องทางการซื้อที่ลูกค้าระบุว่าชอบ | In-Store, Online Web, Mobile App |
| `marketing_optin` | int | การยินยอมรับข่าวสารการตลาด | 1 = ยินยอม, 0 = ไม่ยินยอม |
| `has_mobile_app` | int | การติดตั้งแอปพลิเคชัน | 1 = ติดตั้ง, 0 = ไม่ได้ติดตั้ง |

### 2. `products.csv`

ข้อมูลอ้างอิงของสินค้า

| คอลัมน์ | ชนิด | คำอธิบาย | ค่าที่พบ |
| :--- | :--- | :--- | :--- |
| 🔑 `product_id` | string | รหัสสินค้า | `P1000` – `P1088` |
| `product_name` | string | ชื่อสินค้า | 89 ชื่อ |
| `category` | string | หมวดหมู่สินค้า | 14 หมวดหมู่ |
| `unit_price` | int | ราคาตั้ง (บาท) ส่วนราคาที่ขายจริงอยู่ใน `transaction_items` | 20 – 1,890 |

<details>
<summary><b>📦 หมวดหมู่สินค้าทั้ง 14 หมวดหมู่</b></summary>

<br/>

| หมวดหมู่ | จำนวนสินค้า | หมวดหมู่ | จำนวนสินค้า |
| :--- | ---: | :--- | ---: |
| Pantry | 11 | Beverages | 5 |
| Fresh Food | 10 | Baby | 5 |
| Personal Care | 10 | Pet | 5 |
| Coffee & Tea | 7 | Health | 5 |
| Household | 7 | Electronics | 5 |
| Dairy | 6 | Bakery | 4 |
| Snacks | 6 | Alcohol | 3 |

</details>

### 3. `transactions.csv`

ข้อมูลส่วนหัวของใบเสร็จ

| คอลัมน์ | ชนิด | คำอธิบาย | ค่าที่พบ |
| :--- | :--- | :--- | :--- |
| 🔑 `transaction_id` | string | รหัสธุรกรรม | `T2xxxxx` = การซื้อ, `T9xxxxx` = การคืนสินค้า |
| 🔗 `customer_id` | string | รหัสลูกค้า อ้างอิง `customers` | 3,000 ราย |
| `transaction_date` | date | วันที่ทำธุรกรรม (`YYYY-MM-DD`) | 2024-09-01 – 2026-08-31 |
| `channel` | string | ช่องทางที่ใช้ซื้อจริง | In-Store, Online Web, Mobile App |
| `store_id` | string | รหัสสาขา | `ST001` – `ST025` หรือ `ONLINE` |
| `payment_method` | string | วิธีชำระเงิน | Cash, Credit Card, Mobile Banking, e-Wallet |
| `n_items` | int | จำนวนรายการสินค้าในใบเสร็จ | 1 – 16 |
| `total_units` | int | จำนวนชิ้นรวม (ติดลบเมื่อเป็นการคืนสินค้า) | −6 – 38 |
| `gross_amount` | float | ยอดก่อนหักส่วนลด (บาท) | −5,613.92 – 15,138.29 |
| `discount_amount` | float | ส่วนลดรวม (บาท) | 0 – 2,331.48 |
| `net_amount` | float | ยอดสุทธิ = `gross_amount` − `discount_amount` | −5,613.92 – 15,138.29 |
| `is_return` | int | สถานะการคืนสินค้า | 1 = คืนสินค้า, 0 = ซื้อ |

### 4. `transaction_items.csv`

รายการสินค้าในแต่ละใบเสร็จ

| คอลัมน์ | ชนิด | คำอธิบาย | ค่าที่พบ |
| :--- | :--- | :--- | :--- |
| 🔑 🔗 `transaction_id` | string | รหัสธุรกรรม อ้างอิง `transactions` | 66,732 ใบเสร็จ |
| 🔑 `line_no` | int | ลำดับบรรทัดในใบเสร็จ | 1 – 16 |
| 🔗 `product_id` | string | รหัสสินค้า อ้างอิง `products` | 89 รายการ |
| `quantity` | int | จำนวนชิ้น (ติดลบเมื่อเป็นการคืนสินค้า) | −6 – 216 |
| `unit_price` | float | ราคาต่อหน่วยที่คิดจริง (บาท) อาจต่างจากราคาตั้ง | 14.05 – 2,905.81 |
| `discount_amount` | float | ส่วนลดของรายการนั้น (บาท) | 0 – 2,331.48 |
| `line_amount` | float | ยอดของรายการ = `unit_price` × `quantity` − `discount_amount` | −5,613.92 – 57,557.52 |

> 📎 **ข้อสังเกตจากการตรวจสอบไฟล์**
> * แถวที่ `quantity` สูงผิดปกติ 25 แถว ทำให้ยอดรวมของรายการไม่ตรงกับ `total_units` และ `net_amount` ใน `transactions.csv` ยอดขายที่คำนวณจาก 2 ตารางนี้จึงต่างกัน
> * แถวการคืนสินค้า 115 จาก 782 แถว มี `line_amount` ไม่ตรงกับสูตรข้างต้น

### 5. `support_tickets.csv`

ประวัติการติดต่อฝ่ายบริการลูกค้า จากลูกค้า 1,210 ราย

| คอลัมน์ | ชนิด | คำอธิบาย | ค่าที่พบ |
| :--- | :--- | :--- | :--- |
| 🔑 `ticket_id` | string | รหัสการติดต่อ | `K50001` – `K51636` |
| 🔗 `customer_id` | string | รหัสลูกค้า อ้างอิง `customers` | 1,210 ราย |
| `ticket_date` | date | วันที่ติดต่อ | 2024-09-08 – 2026-08-29 |
| `issue_type` | string | ประเภทปัญหา | Delivery Delay, Damaged Item, Wrong Item, Refund Request, Payment Issue, App/Website Problem, Membership Points |
| `contact_channel` | string | ช่องทางการติดต่อ | Call Center, Chat, Email, Social |
| `is_resolved` | int | สถานะการแก้ไขปัญหา | 1 = แก้ไขแล้ว, 0 = ยังไม่แก้ไข |
| `satisfaction_score` | int | คะแนนความพึงพอใจ | 1 – 5 |

### 6. `churn_labels.csv`

ป้ายกำกับการเลิกซื้อ คำนวณจากธุรกรรมการซื้อเท่านั้น (ไม่รวมการคืนสินค้า)

| คอลัมน์ | ชนิด | คำอธิบาย | ค่าที่พบ |
| :--- | :--- | :--- | :--- |
| 🔑 🔗 `customer_id` | string | รหัสลูกค้า อ้างอิง `customers` | 3,000 ราย |
| `reference_date` | date | วันอ้างอิง | 2026-08-31 ทุกแถว |
| `first_purchase_date` | date | วันที่ซื้อครั้งแรก | 2024-09-01 – 2026-07-26 |
| ⛔ `last_purchase_date` | date | วันที่ซื้อครั้งล่าสุด | 2025-02-08 – 2026-08-31 |
| ⛔ `recency_days` | int | `reference_date` − `last_purchase_date` (วัน) | 0 – 569 |
| `tenure_days` | int | `reference_date` − `first_purchase_date` (วัน) | 36 – 729 |
| ⛔ `total_transactions` | int | จำนวนครั้งที่ซื้อตลอดช่วงข้อมูล | 2 – 118 |
| 🎯 `churn` | int | สถานะการเลิกซื้อ | 1 = เลิกซื้อ (743 ราย), 0 = ยังซื้ออยู่ (2,257 ราย) |

---

## 🎯 นิยามการเลิกซื้อ (Churn)

```text
churn = 1  ⟺  recency_days > 90
           ⟺  ไม่มีการซื้อระหว่าง 2026-06-02 ถึง 2026-08-31
```

ลูกค้าที่เลิกซื้อคิดเป็น**ร้อยละ 24.8** (743 จาก 3,000 ราย) ข้อมูลจึงไม่สมดุลระหว่างคลาส และควรรายงาน ROC-AUC, PR-AUC และ Recall ประกอบ ไม่ใช้ Accuracy เพียงค่าเดียว

> ⚠️ **ข้อควรระวังเรื่อง Data Leakage:** ป้ายกำกับนิยามจากข้อมูล 90 วันสุดท้าย ตัวแปรที่คำนวณจากข้อมูลตั้งแต่วันที่ 2 มิถุนายน 2026 เป็นต้นไปจึงทำให้คำตอบรั่วไหล ต้องแบ่งข้อมูลเป็น 2 ช่วงดังนี้

| ช่วงข้อมูล | วันที่ | การใช้งาน |
| :--- | :--- | :--- |
| **Feature Window** | 2024-09-01 – 2026-06-01 | สร้างตัวแปรนำเข้าทั้งหมด |
| **Outcome Window** | 2026-06-02 – 2026-08-31 | ใช้นิยาม `churn` เท่านั้น |

หากต้องการใช้ Recency เป็นตัวแปรนำเข้า ให้คำนวณใหม่โดยนับถึงวันที่ 1 มิถุนายน 2026

---

## 🧹 ประเด็นคุณภาพข้อมูล

| ประเด็น | ตารางและคอลัมน์ | จำนวนที่พบ | แนวทางจัดการ |
| :--- | :--- | ---: | :--- |
| แถวซ้ำ | `customers` | 15 แถว | ลบแถวซ้ำ |
| แถวซ้ำ | `transactions` | 267 แถว | ลบแถวซ้ำ |
| ค่าว่าง | `customers.age` | 124 แถว | แทนค่าหรือแยกเป็นกลุ่มไม่ระบุ |
| ค่าว่าง | `customers.region` | 68 แถว | แทนค่าหรือแยกเป็นกลุ่มไม่ระบุ |
| ค่าว่าง | `customers.income_bracket` | 184 แถว | แทนค่าหรือแยกเป็นกลุ่มไม่ระบุ |
| รูปแบบไม่สม่ำเสมอ | `customers.gender` | 8 รูปแบบ | ปรับเป็น 2 ค่ามาตรฐาน |
| ค่าที่เป็นไปไม่ได้ | `customers.age` | 8 ราย | กำหนดเป็นค่าว่างหรือคัดออก |
| การคืนสินค้า | `transactions.is_return` | 784 แถว | คัดออกก่อนวิเคราะห์ RFM, Churn และ Market Basket |
| ปริมาณสูงผิดปกติ | `transaction_items.quantity` | 25 แถว (32–216 ชิ้น) | ตรวจสอบก่อนใช้คำนวณปริมาณหรือยอดขาย |

<sub>จำนวนทั้งหมดนับจากไฟล์ CSV โดยตรงก่อนลบแถวซ้ำ · รหัสลูกค้า รหัสธุรกรรม และรหัสสินค้าที่ใช้เชื่อมตารางตรงกันครบทุกแถว</sub>
