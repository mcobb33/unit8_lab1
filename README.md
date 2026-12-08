# Lab Reflection: Unit 8 Lab 1 - Git Version Control + Debugging (BuggyProgram)

## Student Name
Matthew Cobb

## GitHub Repository URL
https://github.com/mcobb33/unit8_lab1

---

# Commit 1: Initial Commit

I included the original BuggyProgram.java file, JUnit test files, README.md, and project files.
-
To save the original version of the project before making changes.
-
---
# Commit 2: Task 1 (getGrade)

Both testEdges() and testGrades() were failing.
-
The grade conditions were incorrect, causing some scores to return the wrong performance level.
-
I corrected the conditions so scores of 90 or higher return Exceeds, scores of 80–89 return Meets, and lower scores return Does Not Meet.
-
The tests showed the expected and actual results, helping me identify the incorrect conditions.
-
---

# Commit 3: Task 2 (sumEvenNumbers)

The original method produced incorrect totals and could cause an array index error.

The sum started at 1 instead of 0, and the loop could access an index outside the array.
-

I initialized sum to 0 and changed the loop condition to i < values.length.
-

The tests helped me identify the counting error and verify that the method correctly added even numbers.
-

---

# Commit 4: Task 3 (sumRange)

testSumRangeReverseOrder() was failing.
-

The loop did not work when the starting number was greater than the ending number.
-

I added logic to swap the starting and ending values when they were in reverse order.
-

The tests showed that normal ranges worked but reversed ranges did not, helping me identify the problem.
-

---

# Overall Reflection

Task 2 was the easiest because I only needed to correct the starting sum and loop condition.

Task 3 was the hardest because I had to figure out how to handle numbers entered in reverse order.

-

Git allowed me to save each correction separately and review the changes I made.-

Small commits make it easier to find mistakes and return to an earlier version if something goes wrong.-

I learned that JUnit tests can identify problems and help verify whether my corrections work.-

---

# Commit 5: Final Reflection

I completed my README.md reflections and reviewed the changes made throughout the assignment.-

Documentation helps explain changes, track progress, and makes the code easier to understand later.-