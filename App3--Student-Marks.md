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
![Use Case Diagram](https://github.com/galimir2/CO453_Galimir/blob/master/ConsoleAppProject/App03/UML%20Use%20Case%20Diagram.PNG)
### UML: Class Diagram (16 Marks)
![Class Diagram](https://github.com/galimir2/CO453_Galimir/blob/master/ConsoleAppProject/App03/UML%20Class%20Diagram.PNG)
## Testing
### Example Screen Shots (36 Marks)
![Testing Screenshot](https://github.com/galimir2/CO453_Galimir/blob/master/ConsoleAppProject/App03/Testing.PNG)
### Results of Unit Testing (44 Marks)
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Input marks | 10 | 10 marks input for Galimir | input the marks and moved to the next student | ok |
| 02 | Output all marks | 10 | outputs marks for all students | output marks for all students, Galimir has 10 marks | ok |
| 03 | Calculate mean | 10,20,30,40,50,60,70,80,90,100 | mean should be 55 | 55 | ok |
| 04 | Output lowest mark | 10 | Lowest mark is 10 | Lowest mark is 10 | ok |
| 05 | Output highest mark | 100 | Highest mark is 100 | Highest mark is 100 | ok |
| 06 | Output mean mark | 10,20,30,40,50,60,70,80,90,100 | The mean mark is 55 | The mean mark is 55 | ok |
| 07 | Calculate % for grade F | 3 | 30% | 30% | ok |
| 08 | Calculate % for grade D | 1 | 10% | 10% | ok |
| 09 | Calculate % for grade C | 1 | 10% | 10% | ok |
| 10 | Calculate % for grade B | 1 | 10% | 10% | ok |
| 11 | Calculate % for grade A | 4 | 40% | 10% | ok |
| 12 | Output Heading | Output Heading | Student Marks by Galimir Bozmarov | Student Marks by Galimir Bozmarov | ok |

## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Create a menu for easier use.
2. Do all the functions separately.
3. Make the app show which students have achieved the highest and the lowest grades.
4. The app calculates the mean, lowest and highest grades, and marks for all the students. 
Making it to do it for each student will be better.
5. Implement search function to find the mark of student by searching their name.