# Theory & Concept | ทฤษฎีและหลักการพื้นฐาน

---

## 📐 1. Face Detection: HOG (Histograms of Oriented Gradients)

[EN] Face detection is the process of locating a human face in an image. We use the **HOG** method, which works by extracting the distribution of intensity gradients or edge directions.

![HOG Face Detection Concept](hog_face_detection_concept_1769927914341.png)
*Figure 1: Visualization of directional gradients (HOG descriptors) mapped over a face grid.*

[TH] การตรวจจับใบหน้าคือกระบวนการค้นหาตำแหน่งของใบหน้ามนุษย์ในรูปภาพ เราใช้วิธี **HOG** ซึ่งทำงานโดยการสกัดการกระจายตัวของ Gradient ของความเข้มข้น หรือทิศทางของขอบภาพ

**[EN] How it works:**

- The image is broken down into small connected regions called **cells**.
- For each cell, a histogram of gradient directions is compiled.
- These histograms are combined to form a **descriptor** that represents the shape of the face.

**[TH] ขั้นตอนการทำงาน:**

- รูปภาพถูกแบ่งออกเป็นส่วนย่อยๆ ที่เชื่อมต่อกันเรียกว่า **Cell**
- ในแต่ละ Cell จะมีการรวบรวม Histogram ของทิศทาง Gradient
- Histogram เหล่านี้ถูกนำมารวมกันเป็น **Descriptor** เพื่อแสดงรูปร่างของใบหน้า

---

## 📍 2. Facial Landmarks (68-Point Model)

[EN] After a face is detected, we need to understand its orientation. The system identifies **68 unique points** on the face.

![Facial Landmark Analysis - 68 Points](face_landmarks_68_points_1769927930848.png)
*Figure 2: The 68-point facial landmark mesh used for alignment and normalization.*

[TH] หลังจากตรวจใบหน้าพบแล้ว ระบบจำเป็นต้องเข้าใจทิศทางของใบหน้า โดยจะระบุ **จุดเด่น 68 จุด** ที่เป็นเอกลักษณ์บนใบหน้า

**[EN] Purpose of Landmarks:**

- **Alignment:** Rotate and scale the face so that the eyes and mouth are in standard positions, regardless of how the person is looking at the camera.
- **Normalization:** Ensures consistency before high-level feature extraction.

**[TH] วัตถุประสงค์ของ Landmarks:**

- **Alignment:** การหมุนและปรับขนาดใบหน้าเพื่อให้ตาและปากอยู่ในตำแหน่งมาตรฐาน ไม่ว่าคนจะมองมาที่กล้องในมุมใดก็ตาม
- **Normalization:** เพื่อให้แน่ใจว่าข้อมูลมีความสม่ำเสมอก่อนเข้าสู่ขั้นตอนการแยกคุณลักษณะ (Feature Extraction)

---

## 🔢 3. Facial Embeddings (Deep Metric Learning)

[EN] Instead of comparing pixels, we convert the face into a compact mathematical representation called an **Embedding**.

![Face Embedding Projection](face_embedding_projection_1769927948598.png)
*Figure 3: Representation of face embeddings as points in a multi-dimensional feature space.*

[TH] แทนที่จะเปรียบเทียบจากพิกเซลโดยตรง เราจะแปลงใบหน้าให้กลายเป็นตัวแทนทางคณิตศาสตร์ที่กระชับ เรียกว่า **Embedding**

**[EN] The ResNet-34 Model:**

- We use a pre-trained **ResNet-34** network.
- It maps the aligned face image to a **128-dimensional vector**.
- In this vector space, images of the **same person** are clustered together, while images of **different people** are pushed far apart.

**[TH] โมเดล ResNet-34:**

- เราใช้เครือข่าย **ResNet-34** ที่ผ่านการฝึกฝนมาแล้ว (Pre-trained)
- โดยจะแปลงภาพใบหน้าที่จัดวางแล้วให้เป็น **เวกเตอร์ 128 มิติ**
- ในพื้นที่เวกเตอร์นี้ รูปภาพของ **คนคนเดียวกัน** จะถูกจัดกลุ่มรวมกัน ในขณะที่รูปภาพของ **คนละคน** จะอยู่ห่างกัน

---

## 📏 4. Euclidean Distance: Making a Match

[EN] Identification is based on the mathematical distance between two vectors.

[TH] การระบุตัวตนอ้างอิงจากระยะทางทางคณิตศาสตร์ระหว่างเวกเตอร์สองตัว

**[EN] Comparison Logic:**

- If the **Euclidean Distance** between the live face and a database entry is $\leq 0.6$, they are considered a match.
- A lower **Tolerance** (e.g., 0.4) increases security but might cause the system to fail to recognize you in poor lighting.

**[TH] ตรรกะการเปรียบเทียบ:**

- หาก **ระยะทางยุคลิด (Euclidean Distance)** ระหว่างใบหน้าปัจจุบันและข้อมูลในฐานข้อมูล $\leq 0.6$ จะถือว่าเป็นการจับคู่ที่ถูกต้อง
- การปรับค่า **Tolerance** ให้ต่ำลง (เช่น 0.4) จะเพิ่มความปลอดภัยให้สูงขึ้น แต่อาจทำให้ระบบจดจำไม่ได้ง่ายขึ้นในที่แสงน้อย
