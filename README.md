# AS·ATD: attendance you can see

**ระบบเช็คชื่อด้วย QR ที่ทำให้ทั้งเทอมมองเห็นได้ในภาพเดียว**

Students scan a code. Every check-in becomes a peg on a board: one peg is one student at one class. By the end of term the board is the statistics, and it shows who needs help while there is still time.

![Landing page: a 3D pegboard of one term turns into a chart and splits at the 80% line](images/landing.webp)

## In class / ในห้องเรียน

![Live check-in: a QR code beside a board that fills with pegs as students arrive](images/live.webp)

- A QR code that keeps changing, ready for the projector
- A peg rises as each student arrives, live
- Optional location check and university sign-in
- Weak signal? The page keeps trying by itself

## For students / สำหรับนักศึกษา

| Checked in | Can I still miss a class? |
|---|---|
| <img src="images/success.webp" width="300" alt="Check-in success screen: You're in, with the student's own peg on the board"> | <img src="images/student.webp" width="300" alt="Student page: next class, then one plain sentence about the 80% minimum"> |

One plain sentence answers the question that matters: how many classes they can still miss, or how many in a row bring them back to 80%.

## For teachers / สำหรับอาจารย์

**Who needs you first.** The overview starts with people, then what is waiting, then how the class is doing.

![Class overview: students to look after first, a leave request to decide, and attendance by class](images/overview.webp)

**The whole term in one picture.** Tall is on time, short is late, flat is excused, a hole is absent. Students below 80% stand on their own board.

![Whole-term board: every student at every class, with those below 80% on a separate board](images/term.webp)

**Numbers a statistician would ask for.** Mean, median, SD and the distribution, with the 80% line.

![Term report with the attendance distribution](images/reports.webp)

- Change a mark straight from the register, by mouse or keyboard
- Leave requests with approval. Excused classes are not counted in the percentage
- Excel in and out, with Thai or English column headers
- Owner, co-teacher and assistant roles

## Light and dark / โหมดมืด

![The same report in dark mode](images/reports-dark.webp)

## Made with care

- **Original art.** The 3D objects are our own, made for this project. In the app, they draw real data.
- **Readable by more people.** Status is never colour alone, the main tasks work by keyboard, and pages adapt to larger text and reduced motion.
- **Built with** Next.js, React, Supabase (Postgres with row-level security), Tailwind CSS and Three.js.

---

All screenshots use made-up demo data. The QR code in the picture links to this page.

© 2026 Kittipoom Naknut. All rights reserved. No licence is granted to copy or reuse the images or the design.
