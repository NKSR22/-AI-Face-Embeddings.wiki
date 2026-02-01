# Lab Manual | คู่มือการทดลอง (LAB)

---

## 🧪 Laboratory 1: Environment Setup & Simple Identification

**[EN] Objective:** Learn how to set up the software environment and perform a simple face registration.
**[TH] วัตถุประสงค์:** เรียนรู้วิธีการตั้งค่าสภาพแวดล้อมซอฟต์แวร์และการลงทะเบียนใบหน้าเบื้องต้น

1. **Task 1:** Install all dependencies from `requirements.txt`. Ensure `dlib` is installed correctly.
2. **Task 2:** Run `gui.py` and register your name with a live capture.
3. **Task 3:** Verification—close the software, restart it, and see if it still recognizes you.

---

## 🧪 Laboratory 2: Multi-person Recognition & Performance

**[EN] Objective:** Understand the impact of multiple users on system performance.
**[TH] วัตถุประสงค์:** ทำความเข้าใจผลกระทบของการมีผู้ใช้หลายคนต่อประสิทธิภาพของระบบ

1. **Task 1:** Register 3 different people into the system.
2. **Task 2:** Have all 3 people stand in front of the camera at once.
3. **Task 3:** Observe the status bar in the GUI. Does the "Scanning..." or "Detected..." text update smoothly? Open Task Manager (Windows) and check CPU usage percent.

---

## 🧪 Laboratory 3: Stress Test (Lighting & Rotation)

**[EN] Objective:** Discover the limitations of HOG and Face Embeddings.
**[TH] วัตถุประสงค์:** ค้นหาข้อจำกัดของเทคนิค HOG และ Face Embeddings

1. **Variable A (Lighting):** Test the recognition under very low light. At what point does it fail?
2. **Variable B (Rotation):** Rotate your head significantly (look up, down, side). How many degrees can you rotate before the landmark detection fails?
3. **Variable C (Tolerance):** Edit `main.py` and change `self.tolerance` from `0.6` to `0.4`. Does it make the system more or less "strict"? Explain your findings.

---

## 🏁 Assignment Submission | ผลการทดลอง

[EN] Students must submit a short screen recording demonstrating successful identification and a README summary of their Lab 3 findings.
[TH] นักศึกษาต้องส่งคลิปวิดีโอบันทึกหน้าจอที่แสดงการระบุตัวตนที่สำเร็จ และสรุปผลการทดลอง Lab 3 ในรูปแบบไฟล์ README
