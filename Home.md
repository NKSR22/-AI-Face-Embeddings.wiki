# Welcome to AI Face Embeddings Portal

# ยินดีต้อนรับสู่ระบบเรียนรู้ AI Face Embeddings

---

## 📖 Introduction | บทนำ

[EN] This portal is designed for students enrolled in the **Introduction to AI** course. It provides a technical pathway to understanding how modern AI systems "see" and "remember" human faces through the use of deep metric learning and 128D embeddings.

[TH] พอร์ทัลนี้ออกแบบมาสำหรับนักศึกษาในรายวิชา **ปัญญาประดิษฐ์เบื้องต้น** โดยเป็นแนวทางการเรียนรู้ทางเทคนิคเพื่อทำความเข้าใจว่าระบบ AI สมัยใหม่ "มองเห็น" และ "จดจำ" ใบหน้ามนุษย์ได้อย่างไร ผ่านการใช้ Deep Metric Learning และ Embeddings ขนาด 128 มิติ

---

## 🛤️ Learning Path | ลำดับการเรียนรู้

[EN] To get the most out of this project, we recommend following this sequence:
[TH] เพื่อประสิทธิภาพสูงสุดในการเรียนรู้ แนะนำให้ปฏิบัติตามลำดับดังนี้:

1. **[System Architecture](System-Architecture):** Understand the pipeline from hardware to software.
    *(ทำความเข้าใจโครงสร้างระบบจากฮาร์ดแวร์สู่ซอฟต์แวร์)*
2. **[Theory & Concept](Theory-Concept):** Learn about YuNet, SFace, and Cosine Similarity.
    *(เรียนรู้เกี่ยวกับ YuNet, SFace และการวัดค่าความคล้ายคลึงแบบโคไซน์)*
3. **[Hardware Integration](Hardware-Integration):** Connect ESP32 and Solenoid Lock via WiFi.
    *(การเชื่อมต่อ ESP32 และกลอนประตูไฟฟ้าผ่าน WiFi)*
4. **[Lab Manual](Lab-Manual):** Practical exercises to test your system and verify results.
    *(ฝึกปฏิบัติเพื่อทดสอบระบบและตรวจสอบผลลัพธ์)*

---

## 🛠️ For Advanced Users | สำหรับผู้ใช้งานขั้นสูง

[EN] If you are looking to modify the core logic, please refer to the `FaceRecognitionSystem` class in `main.py`. You can adjust the `tolerance` value to see how it affects the balance between security (False Rejection) and convenience (False Acceptance).

[TH] หากคุณต้องการแก้ไขตรรกะหลักของระบบ โปรดอ้างอิงคลาส `FaceRecognitionSystem` ในไฟล์ `main.py` คุณสามารถปรับค่า `tolerance` เพื่อดูผลกระทบระหว่างความปลอดภัย (ปฏิเสธผิด) และความสะดวกในการใช้งาน (ยอมรับผิด)
