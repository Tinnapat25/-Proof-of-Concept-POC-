# การคัดเลือกและกรองข้อมูล (Data Preparation & Modeling)

โครงการนี้มีวัตถุประสงค์เพื่อวิเคราะห์และคาดการณ์ “บทความวิจัยที่มีผลกระทบสูง” (High-Impact Paper) ในสาขาวิทยาการคอมพิวเตอร์ของประเทศไทย โดยใช้ข้อมูลจากหลายแหล่ง ได้แก่ **arXiv**, **OpenAlex**, และ **Crossref**

---

## 🧩 ขั้นตอนที่ 1: คัดเลือกและกรองข้อมูล

ดำเนินการในไฟล์ `prepare_load_clean.ipynb`

### การเตรียมข้อมูล
- ใช้ชุดข้อมูลจาก **arXiv Dataset** (เผยแพร่บน Kaggle)
- กรองบทความในช่วงปี **2014–2024**
- เลือกเฉพาะหมวดหมู่ **Computer Science (รหัส cs.)**
- บันทึกไฟล์ข้อมูลที่ผ่านการกรองไว้สำหรับใช้ในขั้นตอนต่อไป

### การเตรียมรายชื่อผู้เขียน
- ใช้ข้อมูลที่ผ่านการกรองหมวดหมู่และปี เพื่อเตรียม **รายชื่อผู้เขียน (Authors)** สำหรับการประมวลผลขั้นต่อไป

### การค้นหาผู้เขียนจากชื่อมหาวิทยาลัย
- ดึงข้อมูลนักวิจัยที่มีสังกัดในมหาวิทยาลัยชั้นนำของประเทศไทย ได้แก่  
  - จุฬาลงกรณ์มหาวิทยาลัย (Chulalongkorn University)  
  - มหิดล (Mahidol University)  
  - เชียงใหม่ (Chiang Mai University)  
  - สงขลานครินทร์ (Prince of Songkla University)  
  - พระจอมเกล้าธนบุรี (King Mongkut’s University of Technology Thonburi)
- ใช้ **OpenAlex API** เพื่อค้นหา ID ของแต่ละมหาวิทยาลัยและดึงข้อมูลนักวิจัยที่มี affiliation
- บันทึกข้อมูลเป็น `.pkl` สำหรับใช้ในขั้นตอนต่อไป

### การรวมข้อมูลและการเพิ่มข้อมูลอ้างอิง
- รวมข้อมูลผู้เขียนจาก **arXiv** และ **OpenAlex**  
- ดึงข้อมูลอ้างอิง (References) จาก **Crossref REST API**  
- เพิ่มคอลัมน์ “การอ้างอิง” ลงในชุดข้อมูลหลัก  
- ใช้ไฟล์ `df_unique.pkl` ซึ่งเป็นข้อมูลที่ผ่านการประมวลผลก่อนหน้าเพื่ออ้างอิงความถูกต้อง

---

## 📊 ขั้นตอนที่ 2: การวิเคราะห์เชิงสำรวจเปรียบเทียบ (Comparative EDA)

ดำเนินการทั้งหมดในไฟล์ `Data_Visualization.ipynb`

### ประเด็นการวิเคราะห์หลัก
1. **Visualization: ปริมาณผลงาน**  
   เปรียบเทียบจำนวนผลงานตีพิมพ์ของแต่ละมหาวิทยาลัยรายปี เพื่อศึกษาความเปลี่ยนแปลงของแนวโน้มงานวิจัย  
2. **Visualization: สาขาที่โดดเด่น**  
   แสดงหมวดหมู่ผลงานที่โดดเด่นของแต่ละมหาวิทยาลัย  
3. **Visualization: เครือข่ายความร่วมมือ (Co-authorship Network)**  
   วิเคราะห์โครงสร้างการร่วมงานของนักวิจัยทั้งภายในและระหว่างสถาบัน

---

## 🎯 ขั้นตอนที่ 3: นิยาม “ผลกระทบ” และการเตรียมข้อมูล

กำหนดตัวแปรเป้าหมาย (Target Variable) ว่า  
**“บทความที่มีผลกระทบสูง (High-Impact Paper)”** หมายถึง  
บทความในสาขาวิทยาการคอมพิวเตอร์ที่อยู่ในกลุ่ม **ร้อยละ 20 แรก (Top 20%)** ของจำนวนการอ้างอิงทั้งหมด  
ซึ่งสะท้อนถึงความสำคัญและอิทธิพลทางวิชาการภายในสาขาเดียวกัน

---

## 🤖 ขั้นตอนที่ 4: การสร้างแบบจำลองพื้นฐาน (Baseline Model)

ดำเนินการในไฟล์ `Baseline_and_LightGBM.ipynb`

### Feature ที่ใช้
```python
features = [
    'TitleLength', 'AbstractLength', 'NumAuthors',
    'cat_cs.CV', 'cat_cs.LG', 'cat_cs.AI', 'cat_cs.CL',
    'cat_cs.CR', 'cat_cs.SY',
    'PSU', 'CU', 'MU', 'KMUTT', 'CMU', 'year'
]
```

### แบบจำลองพื้นฐาน
- ใช้ **Logistic Regression**
- ตัวแปรหมวดหมู่และสถาบันถูกแปลงเป็น **Dummy Variables**
- ผลการทดสอบ:
  - **Accuracy:** 0.69  
  - **AUC (ROC):** 0.69  
  - **F1-score:** 0.79 (class 0), 0.45 (class 1)

### Visualization
- Feature Importance  
- Distribution of Citations  
- Abstract Length vs Citations  
- Confusion Matrix  
- ROC Curve  
- Precision–Recall Curve

---

## 🚀 ขั้นตอนที่ 5: การเพิ่มประสิทธิภาพด้วยข้อมูลข้อความ (Textual Features)

ดำเนินการในไฟล์ `Baseline_and_LightGBM.ipynb`

### Feature Engineering
- สกัดคุณลักษณะจาก “ชื่อเรื่อง (Title)” และ “บทคัดย่อ (Abstract)”  
  ด้วยเทคนิค **TF-IDF (Term Frequency–Inverse Document Frequency)**  
- ผสานคุณลักษณะเชิงข้อความ (Textual Features) เข้ากับคุณลักษณะเชิงตัวเลข (Numerical Features)

### การสร้างแบบจำลอง
- ใช้ **LightGBM** ซึ่งจัดการข้อมูลเชิงผสมได้มีประสิทธิภาพสูง  
- ผลการทดสอบ:
  - **Accuracy:** 0.962  
  - **AUC (ROC):** 0.984  
  - **Precision (class 1):** 0.724  
  - **Recall (class 1):** 0.988  

### Visualization
- Distribution of Citations  
- Abstract Length vs Citations  
- Confusion Matrix  
- ROC Curve  
- Precision–Recall Curve  
- Feature Importance  
- Probability Distribution

### เหตุผลที่เลือกใช้ LightGBM + TF-IDF
โมเดลนี้สามารถเรียนรู้ความสัมพันธ์ซับซ้อนระหว่างตัวแปรได้ดีกว่า Logistic Regression (ซึ่งเป็นโมเดลเชิงเส้น)  
และสามารถประมวลผลข้อมูลข้อความเชิงลึกผ่าน TF-IDF ทำให้ค่าความแม่นยำ (AUC) และ F1-score สูงขึ้นอย่างมีนัยสำคัญ

---

## 📁 ไฟล์ที่เกี่ยวข้อง
- `prepare_load_clean.ipynb` — เตรียมและกรองข้อมูล  
- `Data_Visualization.ipynb` — การวิเคราะห์เชิงสำรวจ  
- `Baseline_and_LightGBM.ipynb` — สร้างและปรับปรุงโมเดล  
- `df_unique.pkl`, `df_predict_ready_year.csv` — ชุดข้อมูลสำหรับการทดลอง

---

## 🧑‍💻 ผู้จัดทำ
ติณณภัทร์ ปุณณพัฒน์หิรัญ
0645096263
