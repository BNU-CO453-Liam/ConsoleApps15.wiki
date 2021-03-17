# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
### Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
3. Calculate and display the mean mark, the minimum mark and the maximum mark
4. Calculate and display a grade profile (the percentage of students obtaining each grade)     
5. A Mobile phone version of the App which can save, open and edit the student and their marks

[This is a key tutorial illustrating how to create an SQL Database from C# classes based on Contoso University](https://docs.microsoft.com/en-gb/aspnet/core/data/ef-mvc/intro?view=aspnetcore-5.0)     

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram (12 Marks)
![Activity Diagram](https://github.com/BNU-CO453-Liam/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-UML-ActivityDiagram1.jpg)
### UML: Class Diagram (16 Marks)
![App03 Class Diagram](https://github.com/BNU-CO453-Liam/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-UML-ClassDiagram.jpg)
## Testing
### Example Screen Shots (36 Marks)
![Console Screen Shots](https://github.com/BNU-CO453-Liam/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-screenshot-input-marks&output-marks.jpg)
![Console Screen Shots](https://github.com/BNU-CO453-Liam/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-screenshot-input-marks&output-stats.jpg)
![Console Screen Shots](https://github.com/BNU-CO453-Liam/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-screenshot-input-marks&output-grade-profile.jpg)
![Console Screen Shots](https://github.com/BNU-CO453-Liam/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-screenshot-invalid-input&output-marks.jpg)
![Web Screen Shots](https://github.com/BNU-CO453-Liam/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-Screenshot-WebApps-Home.jpg)
![Web Screen Shots](https://github.com/BNU-CO453-Liam/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-Screenshot-WebApps-List-marks.jpg)
![Web Screen Shots](https://github.com/BNU-CO453-Liam/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-Screenshot-WebApps-AnalyseGrades.jpg)
### Results of Unit Testing (44 Marks)
![Unit Testing](https://github.com/BNU-CO453-Liam/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03-screenshot-unit-testing.jpg)
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Extension - The name of each student that achieved a particular grade could be added to the grade profile.
2. Extension - An option could be added to select what piece of work or subject a mark is for.
3. Extension - An option could be added to select what class of students the marks are for.
4. Limitation - The output could be limited to only display the marks of a selected student.
5. Improvement - The data could be saved and output statistics compared with the classes of previous years.