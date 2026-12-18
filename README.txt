SHISUI | PROJECT SPARKL
TASK 3 – SUBTASK 3: SHOW LEARNING LEVELS AND ASSESSMENTS.

Files
- SparkL_Task3_Subtask3_Learning_Levels_Assessments.html: standalone browser prototype (HTML, CSS and JavaScript embedded).
- data/students.json: Task 2-derived simulated student dataset.

Implemented
- Same four simulated student UIDs and centre mapping carried forward from Task 2 / Task 3.
- Student and academic-year selection, respecting each student's existing academic-year records.
- Kannada, English and Mathematics sections.
- Separate Starting, Periodic and Ending assessment checkpoints.
- Date, recorded learning level, optional skill-grade output and demonstrated-skill-evidence fields.
- Clear Not entered state for missing source values.
- Local browser persistence by student UID and academic year.

Data integrity
The supplied dataset has blank assessment dates, learning levels, skill-grade outputs and evidence. No sample learning levels or grade formula have been invented. The UI allows educator-recorded values to be entered but leaves unavailable source values as Not entered.

Run
Open the HTML file in a browser. No installation or server is required.

Limitations
- Browser localStorage is local to the browser/device and is not a shared database.
- Official SparkL level names/rubric were not supplied; enter only verified terms.
- Full live browser testing remains to be completed by the user.
