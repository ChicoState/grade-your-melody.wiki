# Phase III: Usability Evaluation

## Introduction
The main focus of this phase was designing a prototype of the application based on our Figma wireframes and corresponding protocol to lead participants through user tests. We collected data from participants anonymously, using pseudonyms to protect their privacy. These user tests yielded valuable data, allowing us to improve Grade Your Melody.

## Methods
The Grade Your Melody UX team(n=4) used Figma to create a prototype of the applications for our user tests. This prototype allowed users to interact with our wireframes and test application flow. Users were pitted against the prototype on a laptom to identify both strengths and weaknesses in the design.
The team performed summative tests on users(n=5) to gauge their unassisted interaction with the current feature set. Throughout the process, the Grade Your Melody UX Team members moderated user tests and took notes during the test. We opted for a think-aloud protocol, where users actively discussed their thought process, and were encouraged to vocalize any frustrations or confusion. Initially, we collected some background information on users familiarity with competitors, and music in general. This was used as a backstop in our analysis of their interaction with Grade Your Melody to inform future development targets. The test itself was comprised of 5 tasks that provided a comprehensive overview of the features present in the app. 
### Tasks
For all tasks, once the user believed they had completed the task, their results were noted(YES/NO) and they were asked to rate the difficulty of completing the task from 1-5 (1 is Very Difficult and 5 is Very Easy) as well as provide an explanation of why they felt that way. Similarly, they were asked to rate their satisfaction with completing the task from 1-5 (1 is Very Dissatisfied and 5 is Very Satisfied) as well as provide an explanation of why they felt that way. We also took notes throughout the entire process.
- Task 1 prompted users to learn about a concept and get some practice with it. Users were left at the entry point of the application to accomplish this. This was our introductory task, and was open ended enough for users to treat it as a highly exploratory task. The goal was to see if users expectations for the learning and practicing pipeline were met, or if there were areas to improve either the app flow or presentation of information to the user.
- Task 2 put users in a scenario right where task 1 left off. Users had just completed a lesson and want to start applying what they learned. This is to test the navigation flow from the lesson to interactive tools within the app. It was left open ended to see where users would end up if their goal was to apply something they just learned. 
- Task 3 prompted users to create a melody and save it in the app. This task was more directed to test the melody creation tools and identify features users felt they needed to complete the melody in their head as well as the save feature. 
- Task 4 asks users to find their previously saved melody, make some changes, and save it as a new melody. This allowed us to test the save feature of the application as well as the melody editor.
- Task 5 put users in a scenario where they need to update their password and decide to personalize their account. We hoped to stress test our account management tools and identify personalization options that we may have overlooked.

## Findings
Our usability tests (n=6) revealed strong areas of the application and opportunities for improvement. Below is a summary of our quantitative and qualitative data, broken down by task.

**[User Test Data](https://docs.google.com/spreadsheets/d/1o_Ux-nLjxqrkgogScvznoHjhW9BAAkXuBft3--iD_0s/edit?usp=sharing)**

#### Task Success Rate

| Task   | Description                                         | Completion Rate |
| ------ | --------------------------------------------------- | --------------- |
| Task 1 | Learn a concept and practice                        | 100% (6/6)      |
| Task 2 | Navigate to project to apply learning               | 66.7% (4/6)     |
| Task 3 | Create a melody, have it graded and save the melody | 83.3% (5/6)     |
| Task 4 | Find, edit, and re-save a melody                    | 100% (6/6)      |
| Task 5 | Update password and personalize account             | 66.7% (4/6)     |

#### Ease of Use & Satisfaction Ratings (1–5 scale)

| Task   | Ease of Use (Mean, SD) | Satisfaction (Mean, SD) |
| ------ | ---------------------- | ----------------------- |
| Task 1 | 4.83, 0.41             | 4.17, 0.90              |
| Task 2 | 3.83, 1.60             | 4.00, 1.55              |
| Task 3 | 3.83, 1.17             | 4.33 ± 0.52             |
| Task 4 | 5.00 ± 0.00            | 5.00 ± 0.00             |
| Task 5 | 4.83 ± 0.41            | 4.83 ± 0.41             |

Tasks 1, 4, and 5 performed well across the board. Both scoring high completion rates and strong ease-of-use and satisfaction scores. Tasks 2 and 3 were the weakest areas, with the highest variance in ratings and the lowest completion rates. Task 2 had the widest spread of ease-of-use scores (SD = 1.47), showing uncertainty and that the experience of navigating from lessons to actually practicing learned concepts was inconsistent across participants.

#### Common Themes in Comments

Lessons vs. Practice confusion (Tasks 1 & 2): Multiple participants (p01, p02, p04) expressed confusion about the distinction between the Lessons and Practice sections. p02 navigated to the same page for both and was unsure how to "practice" concepts. p04 stated that Lessons and Practice should be combined into one section.

Melody editor needs clearer feedback (Task 3): Participants struggled with the melody creation and save flow. p01 wanted visual feedback highlighting the currently selected tool (comparing it to Photoshop's tool indicators). p04 expected drag-and-drop interaction with the staff tools. p05 found the save melody process confusing and noted a lack of feedback to user input. p06 placed notes but did not submit or grade, suggesting the save/submit flow was not intuitive.

Account management was intuitive (Tasks 4 & 5): Task 4 was the strongest performer, with perfect scores across all participants. Users described the account page as "intuitive," "simple," and "similar to other apps/websites" (p02, p03, p05). The layout of the account management tools aligned with users' existing mental models.

#### User Behavior Patterns & Deviances

Common patterns: Most participants started tasks at the home page, navigating to the pages outlined on the left side of the screen. This was consistent across tasks, where every task tested was easily accessible directly from the home screen. 

Deviancies: Some users found questions confusing and found themselves unsure of the goal. This was a large issue in Task 2, where users were intended to create and "practice" a melody, but assumed the practice menu was the correct goal.

## Conclusions
### Changes to improve the user experience
- In melody editor: Visual feedback highlighting the currently selected tool -- Confusion around if there were multiple tools in the melody editor e.g. Photoshop
- Explicit save function after composing melody, or save indicator
- Combined section for lessons & practice -- practice should be readily available from lessons
- Clicking on the melody title or surrounding box in "Open Project" should open melody in editor
- Add more features in melody editor
### Features users enjoyed
- Simple and intuitive home page allowed users to easily navigate the app
- Pop-up that displays when submitting a melody for grading
- Account page: intuitive design makes it easy for users to make changes to their account (change password, upload new profile picture, etc.)
### What's next?
Conducting several users tests for Grade Your Melody showed us what users liked about the application and also illuminated areas of the application that could be improved. Moving forward, the app could implement a more intuitive navigation system and improve components within the melody editor, adding a variety of tools that allow users to fully musically express themselves.

## Caveats
- User tests were not recorded. There is a possibility some comments or observations were missed during testing.
- Advanced functionality of the prototype not available (staff interaction was minimal, no videos for the lessons page)
- Our usability team consists of amateur students with no experience in running usability tests