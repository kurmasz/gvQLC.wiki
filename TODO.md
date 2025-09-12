Testing (for anybody)
* Can view newly added questions
  1. Open a project with existing questions
  1. add a quiz question, then 
  2. views quiz questions and verifies that the recently added question is visible.
* Refresh captures newly added questions 
  1. Open a project with existing questions
  2. View all quiz questions
  3. Add a quiz question
  4. Go back to the view tab, click refresh, and verify that the new question appears.
* Verify that "Copy and Paste code" works on the add quiz question view. 


Testing (For Zack)
* `addQuizQuestion` uses `config()` to get `submissionRoot`. What does / should happen 
  if the config file hasn't been created yet?  Use the default? Refuse to continue?



Features:
* Remove redundant leading whitespace when adding questions. For example, if the selected text is all indented at least 4 spaces,
  then remove those four spaces when setting up the "add question" view.
  * Note:  This will break some existing tests.  Please fix them.
* What does/should happen if a students code is moved within a project. or example, what happens if I move a student's directory into a `Done` folder?