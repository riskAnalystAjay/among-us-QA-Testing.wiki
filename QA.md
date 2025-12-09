Welcome to the Game QA Tester Wiki

🎮 Project Overview

This project contains test cases, bug reports, and automation scripts used for testing gameplay features, UI, and performance.


---

📂 Wiki Sections

Test Plan

Test Cases

Bug Reports

Automation

Test Summary

Changelogs

FAQ



---

📝 Test Plan

Scope: Gameplay testing, UI, performance

Out of Scope: Multiplayer servers

Environment: Windows, Android

Tools: JIRA, Unity, Trello, OBS Recorder

Timeline: 2 weeks



---

✔ Test Cases

Example:

Test ID	Feature	Steps	Expected Result

TC-01	Main Menu	Launch → Click Start	Game loads level 1
TC-02	Audio	Mute → Unmute	Sound toggles correctly



---

🐞 Bug Reports

Example:

Bug ID: BUG-07
Title: Character falls through map
Severity: High
Steps: Jump near cliff edge → Walk
Expected: Player stays on surface
Actual: Player falls into void


---

🤖 Automation

Unity Test Runner

C# scripts for smoke tests

API test examples



---

📊 Test Summary

Total Test Cases: 45

Passed: 39

Failed: 6

Bugs Logged: 8 (5 fixed, 3 open)

Overall Quality: Stable but needs fixes



---

📚 FAQ

1. How to run automated tests?
Open Unity → Window → Test Runner → Run All

2. Where to find bug videos?
Inside /evidence/videos folder
![Screenshot 2025-12-09 013516](https://github.com/user-attachments/assets/2fa0a7fb-eb79-4159-8387-7c4774a13ad2)
