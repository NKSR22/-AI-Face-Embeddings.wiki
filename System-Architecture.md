# System Architecture | สถาปัตยกรรมระบบ

---

## 🏗️ Hardware & Software Flow | ข้อมูลการประมวลผล

[EN] The system follows a decoupled architecture where video capture and face recognition run on separate threads to ensure a smooth user experience (Lag-free GUI).

[TH] ระบบใช้โครงสร้างแบบแยกส่วน (Decoupled Architecture) โดยที่การจับภาพวิดีโอและการจดจำใบหน้าทำงานบนเธรด (Thread) ที่แยกจากกัน เพื่อให้หน้าจอ GUI ทำงานได้อย่างลื่นไหลไม่มีการกระตุก

### 🔄 Logic Workflow | ลำดับการทำงาน

1. **Frame Capture (VideoThread):** Captures raw frames from the webcam at 30 FPS.
    *(จับภาพดิบจากกล้องเว็บแคมที่ความเร็ว 30 FPS)*
2. **Preprocessing:** Resizes the image to 25% of its original size to reduce CPU load during detection.
    *(ปรับขนาดภาพเหลือ 25% เพื่อลดภาระการประมวลผลของ CPU ในขั้นตอนการตรวจจับ)*
3. **HOG Detection:** Locates faces within the frame using Histograms of Oriented Gradients.
    *(ระบุตำแหน่งใบหน้าในเฟรมด้วยเทคนิค HOG)*
4. **Embedding Generation:** Converts the detected face into a 128D mathematical vector (Embedding).
    *(แปลงใบหน้าที่ตรวจพบให้เป็นเวกเตอร์คณิตศาสตร์ขนาด 128 มิติ)*
5. **Matching:** Compares the live embedding with stored embeddings in the `known_faces/` directory using Euclidean Distance.
    *(เปรียบเทียบ vector ปัจจุบันกับข้อมูลที่มีในฐานข้อมูลโดยใช้ระยะทางยุคลิด)*

---

## 🧵 Threading Model | รูปแบบการจัดการเธรด

```mermaid
graph TD
    A[Webcam] --> B[VideoThread]
    B --> C{GUI Update - 30 FPS}
    B -- "Every Frame (if idle)" --> D[RecognitionWorker]
    D --> E[Resizing & RGB Conv]
    E --> F[Detection & Encoding]
    F --> G[Comparison with DB]
    G --> H[Return Results to GUI]
    H --> C
```

[EN] By using `pyqtSignal` and `QThread`, we avoid blocking the main UI thread during the heavy encoding process, which can take 100-200ms depending on hardware.

[TH] การใช้ `pyqtSignal` และ `QThread` ช่วยให้เราสามารถประมวลผลการเข้ารหัสใบหน้าที่หนักหน่วง (ใช้เวลา 100-200ms) ได้โดยไม่ทำให้หน้าจอกราฟิกค้าง
