# AI Usage Log

## Entry 1 - Week 1 Lab
- Tool: Antigravity AI coding assistant
- What I asked: I asked the assistant to check the Week 1 lab PDF and help me complete Parts 5 through 8 in my repository, including writing the `average(grades)` function, tests, and documentation.
- What it gave me: It drafted my `README.md` sections, produced an initial `average(grades)` function (`return sum(grades) / len(grades)`), and created `test_grades.py` with the lab's test cases.
- What was wrong or missing: The initial `average(grades)` function did not handle an empty list, so calling `average([])` crashed with `ZeroDivisionError` instead of returning `0`. My Git `user.name` was also still set to my username (`Aeeztic`) instead of my real name until we fixed it.
- How I checked it: I ran `python -m pytest` before fixing the function and saw `test_empty_list` fail with `ZeroDivisionError`. After updating `grades.py` and adding `test_decimal_grades`, I ran `python -m pytest` again and confirmed all 4 tests passed.
- What I changed: Added an `if not grades: return 0` check to `grades.py`, added a fourth test (`test_decimal_grades`) in `test_grades.py`, and updated `git config --global user.name` to `Aahron Jamez C. Garcia`.
