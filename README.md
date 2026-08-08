# 🍃 Lab 06: Custom ViewResolver in Spring Boot + Thymeleaf

โปรเจกต์นี้เป็นส่วนหนึ่งของวิชา **CP353002 Principles of Software Design**
จุดประสงค์ของแล็ปนี้คือการศึกษาและลงมือปฏิบัติการกำหนดค่า (Configure) `ViewResolver` ใน Spring Boot โดยใช้ Thymeleaf เป็น Template Engine เพื่อเปลี่ยนไดเรกทอรีเริ่มต้นของไฟล์ HTML ให้ไปชี้ที่โฟลเดอร์อื่นแทน เพื่อแสดงให้เห็นถึงหลักการ **Separation of Concerns** และ **Dependency Inversion**

👤 **จัดทำโดย:** ปรนันท์ บุสดีวงค์ 
🎓 **รหัสนักศึกษา:** 673380276-3

---

## 📌 สิ่งที่ได้เรียนรู้จากโปรเจกต์นี้
- สถาปัตยกรรม MVC (Model-View-Controller) ใน Spring Boot
- การสร้าง Custom Configuration ให้กับ Spring `ViewResolver` 
- การส่งค่าจาก Controller (Model) ไปแสดงผลบนหน้าเว็บ HTML ด้วย Thymeleaf (`th:text`)
- การปรับเปลี่ยนการตั้งค่า `application.properties` (เช่น การเปลี่ยน Port)

## 📁 โครงสร้างของโปรเจกต์ (Project Structure)
หลังจากแก้ไขตามโจทย์ภาคปฏิบัติครบถ้วน โปรเจกต์มีโครงสร้างดังนี้:

```text
spring-thymeleaf-demo/
 ├── pom.xml
 ├── .gitignore
 └── src/main/
      ├── java/com/example/demo/
      │    ├── DemoApplication.java
      │    ├── config/ThymeleafConfig.java       <- ไฟล์ตั้งค่า Custom ViewResolver
      │    └── controller/HomeController.java    <- คอนโทรลเลอร์รับ Request
      └── resources/
           ├── application.properties            <- ตั้งค่า port เป็น 9090
           └── my-templates/                     <- โฟลเดอร์เก็บไฟล์ HTML (Custom)
                ├── home.html
                └── about.html
