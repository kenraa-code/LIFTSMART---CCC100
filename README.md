LiftSmart: Workout Split Recommender

CCC100 – Computer Programming 1  
Brent Hyle Sabayle, Kent Bryan Balihon  

Overview
LiftSmart is an interactive Processing 4 application that helps beginners choose a weekly workout split based on how many days per week they can train (2–6 days). It automatically assigns workouts across Monday–Sunday, displays the recommended split, and lets users click any day card to inspect sample exercises, set-and-rep ranges, and target muscles.

Features
- Weekly Day Selector: Click `-` or `+` to set training days between `2` and `6` days per week.
- Automatic Split Recommendation:
  - `2–3 Days`: Full Body Minimalist
  - `4 Days`: Upper / Lower
  - `5 Days`: UL x PPL Hybrid
  - `6 Days`: Push / Pull / Legs
- Interactive 7-Day Grid: Color-coded day cards (`Mon–Sun`) that distinguish active workout days from rest days and highlight the selected day.
- Sample Exercises & Target Focus Panel: Displays specific exercises, set/rep ranges (`1–2x5–8` or `2x5–8`), and a `FOCUS` pill showing target muscle groups (or recovery advice for rest days).
- Edge-Case Handling: Prevents selecting fewer than 2 or more than 6 training days (ensuring at least 1 rest day), and displays a helpful status message in the header if the user clicks empty background space.

How to Run
1. Download or clone this repository.
2. Open Processing 4.
3. Go to File > Open... and select the `.pde` file inside the sketch folder.
4. Click the Run button.
5. Use the `-` / `+` buttons to choose your training days per week, then click any day box (`Mon–Sun`) to view exercises.

Screenshot

<img width="854" height="446" alt="image" src="https://github.com/user-attachments/assets/cf7ed0a0-f429-4bcf-b790-6a73ae32831b" />
<img width="854" height="446" alt="image" src="https://github.com/user-attachments/assets/7fe3f6a4-01c7-46d2-a299-7a5408ea2daf" />
<img width="853" height="451" alt="image" src="https://github.com/user-attachments/assets/c75274f2-7340-43e4-a9d7-4e98d822ace3" />
<img width="853" height="447" alt="image" src="https://github.com/user-attachments/assets/4052d0fd-5e10-4386-b0c7-3c68bc0dfb66" />
<img width="854" height="446" alt="image" src="https://github.com/user-attachments/assets/5fe606c8-80f1-40cc-8e5d-7112ba64579e" />

AI-Use Statement
Coding was assisted by AI (for brainstorming the layout, UI structure, and spacing), though not fully dependent on it. All code, splits, exercises, and edge-case behaviors were reviewed, tested, and understood by both team members.
