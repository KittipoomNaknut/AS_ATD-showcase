# AS·ATD — QR attendance with a statistician's eye

**ระบบเช็คชื่อด้วย QR ที่อ่านข้อมูลให้ ไม่ใช่แค่เก็บข้อมูล**

Students scan, the class fills up live, and the term turns into charts that show who needs help before it is too late.

![Landing page: balls falling through a Galton board into a bell curve](images/landing.png)

## In class / ในห้องเรียน

![Live check-in with a rotating QR code and a lecture-hall seat map](images/live.png)

- A QR code that changes every 55 seconds, ready for the projector
- Arrivals appear live on a seat map
- Optional location check and university-email sign-in
- Manual marking for students without a phone

## For students / สำหรับนักศึกษา

| Checked in | Am I on track? |
|---|---|
| <img src="images/success.png" width="300" alt="Check-in success screen"> | <img src="images/student.png" width="300" alt="Student page showing attendance percentage and classes needed to reach 80%"> |

## For teachers / สำหรับอาจารย์

![Class overview with attendance by session](images/overview.png)

![Term report with attendance distribution and session trend](images/reports.png)

- Attendance distribution with the 80% line, trend by session, per-student history
- Tells each student how many classes they need, or can still miss
- Leave requests with approval, special events, Excel export
- Several teachers per class with owner, co-teacher and assistant roles

## Dark mode

![Reports in dark mode](images/reports-dark.png)

## Built with

Next.js · React · Supabase (Postgres with row-level security) · Tailwind CSS. All artwork is drawn in code and every shape encodes a real statistic.

---

All screenshots use made-up demo data.
© 2026 Kittipoom Naknut. All rights reserved. No licence is granted to copy or reuse the images or the design.
