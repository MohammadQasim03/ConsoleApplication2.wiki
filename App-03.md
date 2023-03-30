# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
## Basic Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
## Advanced Features
4. Calculate and display the mean mark, the minimum mark and the maximum mark
5. Calculate and display a grade profile (the percentage of students obtaining each grade)     
## Outstanding Features
6. A Mobile phone version of the App which can save, open and edit the student and their marks
7. Add code to display the student grades as a pie chart.

[Adding Student Marks in a Web Page](https://www.youtube.com/watch?v=c5IdbdZGIbg&ab_channel=DerekPeacock)     

[Adding a Google Chart to the Web Version](https://github.com/BNU-CO453/ConsoleApps15/wiki/Adding-Google-Charts)

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram

![](https://user-images.githubusercontent.com/114746600/225787210-944b5a83-4905-47c1-94d8-93902bed857e.png)

### UML: Class Diagram 



![](https://user-images.githubusercontent.com/114746600/225797445-c3ed182c-35e3-498c-913c-3a3eb716f744.png)

## Testing & Blackbox Testing 
### Invalid & Input and Output Black Box
| Test No | Test Description  | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Test valid input  | "85" | 85 Grade A Upper Class| 85 Grade A Upper Class |Correct! |
| 02 | Test invalid input - non-numeric | "abc | Error Message & repeat |  Invalid try Again!   | Correct! |
| 03 | Test invalid input - out of range (less than 0) | -5" | Error Message & & repeat | Invalid try again!  |Correct! |
|04 |Test valid input - leading/trailing whitespaces |" 90 "|90 Grade A Upper Class|90 Grade A Upper Class |Correct|
|05 |Test valid input - decimal|"65.5"|65 Grade B Upper Class|65 Grade B Upper Class| Correct!
|06 |Test output marks|2 from Display Menu |All in Put Data will Display|Luke Grade=22 Student Grade = F Student Class = Referred |Correct!|
|07 |Test with valid input |Mark scored 33 |All in Put Data will Display |Evan  Grade=33 Student Grade = F Student Class = Referred| Correct!|
|08 |Test with valid input |Qasim scored 11 |All in Put Data will Display |Qasim Grade= 11 Student Grade = F Student Class = Referred| Correct!|
|09 |Test with invalid input |-10 | Invalid Input error Message |Invalid Input error Message|Correct!|
|10 |Test with invalid input |-1|Invalid Input error Message |Invalid Input error Message|Correct!|



### Console Screen Shot

 ### First Option Method InputMarks

![](https://user-images.githubusercontent.com/114746600/225782973-c72dab8e-a68d-488b-a250-335f2b699bcb.png)

###  Second Option Method OutputMarks

![](https://user-images.githubusercontent.com/114746600/225783237-c7edbc6f-facf-41e3-912e-c7d4420d7418.png)

### Third Option Method Output Stats Marks

![](https://user-images.githubusercontent.com/114746600/225783844-24f3b0bd-fef1-4126-9539-571312ceef0d.png)

### Fourth Option Method Output Grade Profile & Percentage Calculated.

![](https://user-images.githubusercontent.com/114746600/225784423-67a5706d-4bbb-49b6-aa7a-2e7495213762.png)

### Results of Unit Testing
![](https://user-images.githubusercontent.com/114746600/225777198-55ab2a25-853e-44f3-909a-a4c2b995a6bf.png)

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement:- improvement Smartphone application A mobile version of the student mark application might be added, giving teachers and students access to course details, grades, and assignments wherever they are.
2. limitation:- Restricted Grading System: The application's present version only permits the use of a simple grading system. A more thorough grading system that can accept various grading techniques and scales, such as weighted grading, curve grading, and pass/fail to grade, should be included in later iterations.
3. Improvement:- Gamification: Including a point-based or reward system in the programme can encourage students to use it more frequently and work to raise their grades.
4. limitation:- Limited Accessibility: If the course is only accessible on a small number of platforms or devices, the number of students who can use it effectively may be limited.
5.  Extension:-Advanced data analysis: The programme could be expanded to provide more in-depth analysis of the information gathered, such as predictive analytics or individualised advice for improvement.