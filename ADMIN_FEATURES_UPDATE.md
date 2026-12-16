# Admin Features Update

## Bulk student profile deletion
- Open Admin Dashboard > Students.
- Use the checkbox in the table header to select all students in the currently selected section, or select individual rows.
- Use **Delete Selected** and confirm.
- Deletion removes the selected `users/{uid}` Firestore profile documents only. It does not delete Firebase Authentication accounts. Removing Auth accounts requires a trusted backend using the Firebase Admin SDK; do not expose Admin SDK credentials in browser code.

## TCS NQT-style mock exam preset
- Open Admin Dashboard > Exams > Create Exam.
- Choose **TCS NQT-style Mock Test** under Exam Pattern.
- The preset fills an MCQ exam title, suggested topic groups in the description, 180 minutes and 100 marks. These are editable practice defaults, not a representation of an official TCS NQT paper.
- Save the exam, then add/import MCQs for Numerical Ability, Verbal Ability, Reasoning Ability, Advanced Quantitative and Advanced Reasoning as appropriate. Configure the actual schedule separately using the existing Schedules action.
