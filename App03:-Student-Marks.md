## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade. The application will then be able to calculate simple statistics and also calculate and display a student grade profile.

## Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
4. Calculate and display the mean mark, the minimum mark and the maximum mark
5. Calculate and display a grade profile (the percentage of students obtaining each grade)
6. A Mobile phone version of the App which can save, open and edit the student and their marks

| Mark Range | Grade | Classification
| :--: | :--: | --- |
| 70-100 | A | First Class
| 60-69 | B | Upper Second Class
| 50-59 | C | Lower Second Class
| 40-49 | D | Third Class
| 0-39 | F | Fail

## Design
### Use Case Diagram
[![use-case](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UseCaseDiagrams/App03.png)](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UseCaseDiagrams/App03.png)

### UML: Class Diagram
[![uml](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UMLDiagrams/App03/App03UML.png)](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UMLDiagrams/App03/App03UML.png)<br>
[![uml](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UMLDiagrams/CommonUml.png)](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UMLDiagrams/CommonUml.png)
## Testing
### Console screenshots

**From Menu to Student Grades app** <br>
![MenuToStudentGrades](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App03/MenuToStudentGrades.png)

**Add student command** <br>
![AddStudent](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App03/AddStudent.png)

**Add student mark command** <br>
![AddMark](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App03/AddMark.png)

**Mark all students command** <br>
![MarkStudents](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App03/MarkAllStudents.png)

**Print students command** <br>
![PrintStudents](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App03/PrintStudents.png)

**Mean command** <br>
![Mean](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App03/Mean.png)

**Grade profiles command** <br>
![GradeProfiles](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App03/PrintGradeProfiles.png)

**Print result command** <br>
![result](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App03/PrintResult.png)

**Help command** <br>
![help](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App03/Help.png)

### Web screenshots
![Index](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/WebSreenshots/App03/IndexPage.png)
![Index](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/WebSreenshots/App03/AddStudentPage.png)
![Index](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/WebSreenshots/App03/MeanPage.png)
![Index](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/WebSreenshots/App03/GradeProfilesPage.png)
### Unit testing screenshot
![UnitTests](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UnitTestingScreenshots/App03.png)

## Evaluation
1. Implemented Command Design Pattern
2. Users can add students.
3. Custom attribute that keeps the string representation of a given class
4. Get the value of the custom attribute with reflection
5. Database that stores all students