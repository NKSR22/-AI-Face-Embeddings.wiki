# Theory & Concept | ทฤษฎีและหลักการพื้นฐาน

---

## 📐 1. Face Detection: HOG (Histograms of Oriented Gradients)

[EN] Face detection is the first step. We use HOG, which looks at the distribution of intensity gradients or edge directions. This method is computationally efficient and works well under varying lighting conditions.

[TH] การตรวจจับใบหน้าเป็นขั้นตอนแรก เราใช้เทคนิค HOG ซึ่งพิจารณาการกระจายตัวของความเข้มข้นของ Gradient หรือทิศทางของขอบภาพ วิธีนี้มีประสิทธิภาพในการคำนวณสูงและทำงานได้ดีภายใต้สภาวะแสงที่หลากหลาย

---

## 📍 2. Facial Landmarks

[EN] Once a face is detected, the system identifies **68 specific points** (landmarks) on the face, such as the corners of the eyes, the tip of the nose, and the outline of the lips. These points are used to "align" the face before creating an embedding.

[TH] หลังจากตรวจพบใบหน้า ระบบจะระบุ **จุดเด่น 68 จุด** (Landmarks) บนใบหน้า เช่น มุมตา ปลายจมูก และขอบริมฝีปาก จุดเหล่านี้ใช้ในการ "จัดวาง" (Align) ใบหน้าให้ตรงก่อนนำไปสร้าง Embedding

---

## 🔢 3. Facial Embeddings (128D Vector)

[EN] This is the core of modern face recognition. A Deep Neural Network (ResNet-34) processes the aligned face image and converts it into a **128-dimensional vector** (list of 128 numbers).

- **Property:** Two images of the same person will produce vectors that are mathematically "close" to each other.
- **Dimensionality:** Each number represents a subtle abstract feature learned by the AI.

[TH] นี่คือหัวใจสำคัญของการจดจำใบหน้าสมัยใหม่ โครงข่ายประสาทเทียมเชิงลึก (ResNet-34) จะประมวลผลภาพใบหน้าและแปลงเป็น **เวกเตอร์ 128 มิติ** (รายการตัวเลข 128 ตัว)

- **คุณสมบัติ:** ภาพสองภาพของคนคนเดียวกันจะสร้างเวกเตอร์ที่ "ใกล้เคียง" กันในทางคณิตศาสตร์
- **มิติข้อมูล:** ตัวเลขแต่ละตัวแสดงถึงคุณลักษณะนามธรรมที่ AI เรียนรู้ได้

---

## 📏 4. Euclidean Distance & Matching

[EN] To identify a person, we calculate the **Euclidean Distance** between the current face vector and all vectors stored in our database.

- **Threshold (Tolerance):** If the distance is less than **0.6**, the system considers it a match.
- **Formula:** $d = \sqrt{\sum_{i=1}^{n} (q_i - p_i)^2}$

[TH] ในการระบุตัวตน เราจะคำนวณ **ระยะทางยุคลิด (Euclidean Distance)** ระหว่างเวกเตอร์ใบหน้าปัจจุบันและเวกเตอร์ทั้งหมดที่เก็บไว้ในฐานข้อมูล

- **เกณฑ์การตัดสิน (Tolerance):** หากระยะทางน้อยกว่า **0.6** ระบบจะถือว่าเป็นการจับคู่ที่ถูกต้อง
- **สูตรคำนวณ:** $d = \sqrt{\sum_{i=1}^{n} (q_i - p_i)^2}$
