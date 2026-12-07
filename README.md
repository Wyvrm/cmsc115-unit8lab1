
# Lab Reflection: Git Version Control + Debugging (BuggyProgram)

## Student Name
Ryan

## GitHub Repository URL
https://github.com/Wyvrm/cmsc115-unit8lab1

---

# Commit 1: Initial Commit

## What did you include in this commit?
- The starter BuggyProgram.java
- Task1Test, Task2Test, and Task3Test
- The starter README.md

## What was the purpose of this commit?
- To save the original buggy program as a baseline before making any fixes.
- To confirm that the JUnit tests could run and show the failing behavior.

---

# Commit 2: Task 1 (getGrade)

## Which tests in Task1Test were failing before your fix?
- The tests checking scores at or above 90, such as getGrade(95) and getGrade(90).
- The tests checking scores in the 80–89 range, such as getGrade(85) and getGrade(80).
- The test for a score below 80, such as getGrade(79), also showed the labels were assigned incorrectly.

## What was the issue in the code?
- The "Exceeds" and "Meets" results were reversed.
- The conditions used > instead of >=, so boundary scores like 90 and 80 were classified incorrectly.

## What change did you make to fix it?
- Changed the logic to:
  - score >= 90  "Exceeds"
  - score >= 80  "Meets"
  - otherwise  "Does Not Meet"

## How did the tests help guide your fix?
- The tests showed the exact expected strings for boundary scores.
- They made it clear that 90 and 80 needed to be included in the higher category, and that the two labels were swapped.

---

# Commit 3: Task 2 (sumEvenNumbers)

## Which tests in Task2Test were failing before your fix?
- The test with an empty array, which should return 0.
- The tests with arrays containing even numbers, which returned incorrect sums.
- The tests with arrays that caused an ArrayIndexOutOfBoundsException.

## What was the issue in the code?
- sum was initialized to 1 instead of 0.
- The loop condition used i <= values.length, which goes one index past the end of the array.
- Because of the bad starting value, every result was off by one even when no exception occurred.

## What change did you make to fix it?
- Changed int sum = 1; to int sum = 0;.
- Changed the loop condition to i < values.length.

## How did the tests help guide your fix?
- The empty-array test showed the starting value was wrong.
- The out-of-bounds test showed the loop bound was wrong.
- The expected sums confirmed that only even values should be added.

---

# Commit 4: Task 3 (sumRange)

## Which tests in Task3Test were failing before your fix?
- The tests where sumRange(1, 5) and similar ranges were expected to exclude the ending number.
- For example, the test expected 10 for sumRange(1, 5), but the original code returned 15.

## What was the issue in the code?
- The loop used i <= end, so it included the ending value.
- The tests expected the range to stop before end.

## What change did you make to fix it?
- Changed the loop condition from i <= end to i < end.

## How did the tests help guide your fix?
- The failing expected values showed that the upper bound was off by one.
- The tests clarified whether the range should include or exclude end.

---

# Overall Reflection

## Which task was the easiest to fix? Why?
- Task 1 was the easiest because it only involved changing conditional logic and boundary operators. The expected string values were clear from the tests.

## Which task was the most difficult? Why?
- Task 3 was the most difficult because the intended range behavior had to be inferred from the tests. It was not immediately obvious whether end should be included or excluded.

## How did Git help you track your progress through the debugging process?
- Git let me commit each fix separately, so I could see exactly what changed for each task.
- If a change caused a problem, I could compare it with the previous commit or revert it.

## Why is it important to make small, frequent commits when debugging code?
- Small commits make it easier to identify which change fixed or broke a test.
- They keep the history readable and make it safer to undo one specific change without losing unrelated work.

## What did you learn about using JUnit tests to guide debugging?
- JUnit tests provide fast, specific feedback about what is wrong.
- Failing tests help narrow down the bug to a particular method, boundary, or loop condition.
- Passing tests confirm that the fix works and that previous behavior was not broken.

---

# Commit 5: Final Reflection

## What did you complete or update before making this final commit?
- Filled in the student name and GitHub repository URL.
- Completed the reflections for Task 1, Task 2, and Task 3.
- Completed the Overall Reflection section.
- Reviewed the README for completeness.

## Why is it useful to document your work after completing a programming task?
- It records what the bug was and why the fix worked.
- It helps future readers, including yourself, understand the debugging process.
- It makes the repository more professional and easier to review.
