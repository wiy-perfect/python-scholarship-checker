# Python Scholarship Eligibility Checker

A command-line Python program that decides whether a student qualifies for a scholarship. It collects the student's details, checks them against four rules and prints a clear result for each one.

## Eligibility rules

| Rule | Requirement |
|---|---|
| Age | 18 or older |
| Academic score | Average of 3 scores is 75 or higher |
| Attendance | 80% or higher |
| Discipline | No disciplinary issues |

A student is **ELIGIBLE** only if all four rules are met.

## How it works

1. Asks for the student's name and age.
2. Collects three scores (0–100) in a loop and works out the average.
3. Asks for attendance and disciplinary history.
4. Checks each rule with boolean expressions and prints a per-rule report and the final result.

**Python concepts:** input handling, lists and loops, `sum()`/`len()` averages, boolean logic, conditional expressions, f-strings.

## Run it

You need Python 3. No extra packages are required.

```bash
git clone https://github.com/wiy-perfect/python-scholarship-checker.git
cd python-scholarship-checker
python student_scholarship_eligibility_checker.py
```

## Screenshots

![Sample run 1](Screenshot%202026-08-03%20220858.png)
![Sample run 2](Screenshot%202026-08-03%20220938.png)
![Sample run 3](Screenshot%202026-08-03%20225056.png)

## Related

- [scholarship-checker-debug](https://github.com/GyasiAmosKwadwo/scholarship-checker-debug): a debugging exercise on this project, done with a collaborator.
- [Python-for-Problem-solving](https://github.com/wiy-perfect/Python-for-Problem-solving): my other course projects.
