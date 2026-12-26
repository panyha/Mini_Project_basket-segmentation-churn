<div align="center">

# 🛒 Retail Customer Analytics

### การวิเคราะห์พฤติกรรมลูกค้าค้าปลีกด้วย Machine Learning ตามกระบวนการ CRISP-DM

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.6-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.2-150458?style=for-the-badge&logo=pandas&logoColor=white)

[ภาพรวม](#-ภาพรวมโครงการ) •
[ผลลัพธ์](#-ผลลัพธ์สำคัญ) •
[ชุดข้อมูล](#-ชุดข้อมูล) •
[วิธีใช้งาน](#-วิธีใช้งาน) •
[ข้อจำกัด](#%EF%B8%8F-ข้อจำกัด)

</div>

---

## 📌 ภาพรวมโครงการ

โครงการนี้วิเคราะห์ธุรกรรมของธุรกิจค้าปลีกแบบ Omni-channel ในช่วง 24 เดือน (1 กันยายน 2024 – 31 สิงหาคม 2026) เพื่อตอบคำถามทางธุรกิจ 3 ประเด็น

| | ประเด็นธุรกิจ | คำถาม | เทคนิคที่ใช้ |
| :---: | :--- | :--- | :--- |
| 🧺 | **Increase Basket Size** | สินค้าใดมักถูกซื้อร่วมกัน | FP-Growth และ Association Rules |
| 👥 | **Customer Segmentation** | ลูกค้าแบ่งได้กี่กลุ่ม และแต่ละกลุ่มเป็นอย่างไร | RFM และ K-Means |
| 🔔 | **Customer Retention** | ลูกค้ารายใดมีแนวโน้มหยุดซื้อ | Random Forest |

ทั้ง 3 ประเด็นดำเนินการตามกระบวนการ CRISP-DM ครบทั้ง 6 ขั้นตอน

```mermaid
flowchart LR
    A[Business<br/>Understanding] --> B[Data<br/>Understanding]
    B --> C[Data<br/>Preparation]
    C --> D[Modeling]
    D --> E[Evaluation]
    E --> F[Deployment]
    E -.ทบทวนและปรับปรุง.-> A
```

---

## 📊 ผลลัพธ์สำคัญ

### 🧺 1. Market Basket Analysis

วิเคราะห์ใบเสร็จ 65,950 ใบ และสินค้า 89 รายการ ได้กฎความสัมพันธ์ **94 กฎ** ที่ `min_support = 0.02` และ `lift ≥ 2.0` โดยกลุ่มสินค้าอาหารเช้าเป็นกลุ่มที่นำมาประเมินโอกาสขายพ่วง

| เมื่อซื้อ | มีแนวโน้มซื้อ | Confidence | Lift | ใบเสร็จที่ยังซื้อไม่ครบชุด |
| :--- | :--- | ---: | ---: | ---: |
| Strawberry Jam | Butter + Sandwich Bread | 65.5% | 9.49 | 1,552 |
| Butter + Sandwich Bread | Strawberry Jam | 64.6% | 9.49 | 1,608 |
| Sandwich Bread + Strawberry Jam | Butter | 92.8% | 6.33 | 227 |
| Butter | Sandwich Bread + Strawberry Jam | 30.4% | 6.33 | **6,738** |

> 💡 **ข้อเสนอแนะ:** เสนอขนมปังและแยมแก่ลูกค้าที่ซื้อเนย ซึ่งเป็นกฎที่เหลือโอกาสขายพ่วงมากที่สุดใน 4 กฎนี้

### 👥 2. Customer Segmentation

แบ่งลูกค้า 3,000 รายออกเป็น **4 กลุ่ม**

```mermaid
pie showData
    title จำนวนลูกค้าในแต่ละกลุ่ม (ราย)
    "At-Risk High Value" : 852
    "Casual Shoppers" : 772
    "Bargain Hunters" : 708
    "Champions" : 668
```

| กลุ่ม | Recency (วัน) | Frequency (ครั้ง) | Monetary (บาท) | AOV (บาท) | แนวทางการตลาด |
| :--- | ---: | ---: | ---: | ---: | :--- |
| 🏆 **Champions** | 7.9 | 53.9 | 121,540 | 2,047 | สิทธิพิเศษ VIP และ Early Access |
| 🏷️ **Bargain Hunters** | 74.8 | 8.9 | 5,047 | 577 | Bundle Deals และคูปองแบบมียอดขั้นต่ำ |
| 🛍️ **Casual Shoppers** | 60.5 | 6.8 | 5,486 | 871 | แนะนำสินค้าเฉพาะบุคคล |
| ⚠️ **At-Risk High Value** | 92.5 | 21.6 | 27,468 | 1,280 | แคมเปญ Win-Back เร่งด่วน |

<sub>ตัวเลขในตารางเป็นค่าเฉลี่ยของกลุ่ม · Silhouette Score = 0.261 · ค่าเฉลี่ย ARI = 0.837</sub>

### 🔔 3. Churn Prediction

ลูกค้าที่เลิกซื้อมีสัดส่วนร้อยละ 24.8 ผลการประเมินบนชุดทดสอบ 600 รายเป็นดังนี้

| ROC-AUC | Recall (Churn) | Precision (Churn) | Accuracy |
| :---: | :---: | :---: | :---: |
| **0.852** | **70%** | **55%** | **78%** |

ตัวแปรที่มีความสำคัญต่อการทำนายมากที่สุดคือ `Frequency` รองลงมาคือ `Monetary`, `Discount_Ratio` และ `AOV`

> ⚠️ ผลในประเด็นนี้เป็นผลเบื้องต้น เนื่องจากตัวแปรยังคำนวณจากข้อมูลที่คาบเกี่ยวช่วงเวลาที่ใช้นิยามการเลิกซื้อ ดูรายละเอียดที่หัวข้อ[ข้อจำกัด](#%EF%B8%8F-ข้อจำกัด)

---

## 🗂 ชุดข้อมูล

| ไฟล์ | จำนวนแถว | รายละเอียด | ใช้ในการวิเคราะห์ |
| :--- | ---: | :--- | :---: |
| `transactions.csv` | 66,999 | ข้อมูลหัวใบเสร็จ | ✅ |
| `transaction_items.csv` | 375,088 | รายการสินค้าในใบเสร็จ | ✅ |
| `products.csv` | 89 | รายละเอียดสินค้า 14 หมวดหมู่ | ✅ |
| `customers.csv` | 3,015 | ข้อมูลลูกค้า 3,000 ราย (มีแถวซ้ำ 15 แถว) | ✅ |
| `churn_labels.csv` | 3,000 | ป้ายกำกับการเลิกซื้อ | ✅ |
| `support_tickets.csv` | 1,636 | ประวัติการติดต่อฝ่ายบริการลูกค้า | — |

```mermaid
erDiagram
    CUSTOMERS ||--o{ TRANSACTIONS : "customer_id"
    TRANSACTIONS ||--|{ TRANSACTION_ITEMS : "transaction_id"
    PRODUCTS ||--o{ TRANSACTION_ITEMS : "product_id"
    CUSTOMERS ||--o{ SUPPORT_TICKETS : "customer_id"
    CUSTOMERS ||--|| CHURN_LABELS : "customer_id"
```

**นิยามการเลิกซื้อ:** `churn = 1` เมื่อลูกค้าไม่มีการซื้อเกิน 90 วันนับถึงวันอ้างอิง 31 สิงหาคม 2026 หรือไม่มีการซื้อระหว่างวันที่ 2 มิถุนายน – 31 สิงหาคม 2026

<details>
<summary><b>🧹 ประเด็นคุณภาพข้อมูลและการจัดการ</b></summary>

<br/>

| ประเด็น | จำนวน | การจัดการ |
| :--- | ---: | :--- |
| ธุรกรรมซ้ำ | 267 แถว | ลบก่อนสร้างตัวแปร RFM |
| รายการคืนสินค้า | 784 แถว | คัดออกจากการวิเคราะห์ทั้ง 3 ประเด็น |
| อายุเกิน 100 ปี | 8 ราย | ตรวจพบ แต่ไม่ได้ใช้ตัวแปรอายุในแบบจำลอง |
| ไม่มีข้อมูลรายได้ | 184 แถว | ตรวจพบ แต่ไม่ได้ใช้ตัวแปรรายได้ในแบบจำลอง |
| รูปแบบข้อมูลเพศไม่สม่ำเสมอ | 8 รูปแบบ | ตรวจพบ แต่ไม่ได้ใช้ตัวแปรเพศในแบบจำลอง |
| ปริมาณการซื้อสูงผิดปกติ | 828 รายการ (> P99) | ตรวจพบ แต่ยังไม่ได้ปรับแก้ |

ดูคำอธิบายคอลัมน์ทั้งหมดได้ที่ [`DATA_DICTIONARY.md`](DATA_DICTIONARY.md)

</details>

---

## 🚀 วิธีใช้งาน

### โครงสร้างไฟล์

วางโน้ตบุ๊กและไฟล์ CSV ไว้ในโฟลเดอร์เดียวกัน

```text
.
├── README.md
├── DATA_DICTIONARY.md
├── Mini_Project_67070048_formal.ipynb
├── transactions.csv
├── transaction_items.csv
├── products.csv
├── customers.csv
├── churn_labels.csv
└── support_tickets.csv
```

### รันบนเครื่อง

```bash
pip install pandas==2.2.2 numpy==2.0.2 scikit-learn==1.6.1 scipy==1.16.3 \
            statsmodels==0.15.0 mlxtend==0.23.4 networkx==3.7 \
            matplotlib==3.10.0 seaborn==0.13.2 notebook

jupyter notebook Mini_Project_67070048_formal.ipynb
```

จากนั้นเลือก **Run All** เพื่อรันจากบนลงล่าง เนื่องจากแต่ละประเด็นใช้ตัวแปรร่วมกัน

### รันบน Google Colab

1. อัปโหลดโน้ตบุ๊กไปยัง Google Colab
2. อัปโหลดไฟล์ CSV ทั้งหมดไปที่แท็บ **Files**
3. เลือก **Runtime → Run all**

> 📎 หากใช้ไลบรารีต่างเวอร์ชัน ผลลัพธ์บางส่วนอาจต่างจากที่รายงานเล็กน้อย

---

## ⚠️ ข้อจำกัด

* **Churn Prediction:** ตัวแปรคำนวณจากข้อมูลถึงวันที่ 31 สิงหาคม 2026 ซึ่งคาบเกี่ยวกับช่วงที่ใช้นิยามการเลิกซื้อ แม้ตัด `Recency` ออกแล้ว ตัวแปรอื่นยังอาจมีข้อมูลรั่วไหล (Data Leakage) ควรสร้างตัวแปรใหม่จากข้อมูลถึงวันที่ 1 มิถุนายน 2026 เท่านั้น
* **Customer Segmentation:** ค่า Silhouette Score ที่ 0.261 แสดงว่ากลุ่มยังทับซ้อนกันบางส่วน และการทดสอบความเสถียร 1 ใน 5 ครั้งให้ผลต่างจากเดิมมาก (ARI = 0.359)
* **Market Basket Analysis:** ยังไม่ได้ทดสอบความเสถียรของกฎตามฤดูกาล ช่องทางการขาย และช่วงเวลา
* **การเลือกแบบจำลอง:** ยังไม่ได้เปรียบเทียบผลของ K-Means และ Random Forest กับอัลกอริทึมอื่น

---

<div align="center">


