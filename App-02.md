# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and display their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
6. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
4. Allows users a choice of imperial units or metric units        
**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres
5. Calculates and displays their BMI value in imperial or metric.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.
9. Outputs error message when an invalid number is entered
10. Outputs an error message when an invalid choice is entered

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
11. A Mobile Phone App version of the calculator or
12. Adding adjustments for BAME, and Children

## Design
### UML Activity Diagram
*The student should add an activity diagram here summarising the program activities*
![](https://user-images.githubusercontent.com/114746600/222913891-091b420e-d16d-4a19-b048-68d081e5e05e.png)

### UML Class Diagram
*The student should add a full class diagram here*
## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace this example console screen shot*    


![](https://user-images.githubusercontent.com/114746600/222958839-dd66e0ac-4d16-493d-86ec-a9a3f32abc56.png)
    

### Web Screen Shots 
*Please replace or remove these web example screen shots*    

   
![](https://raw.githubusercontent.com/BNU-CO453/MohammadConsoleAppSolution/ea2a0c4763711b5dda8d87ea546adfcddba3637b/Screenshot%202023-03-04%20at%2014.25.21.png)

![](https://user-images.githubusercontent.com/114746600/222914647-d8988fca-b6d5-400c-b24c-3bb1bc234267.png)
 

![](https://user-images.githubusercontent.com/114746600/222914652-5a6f7964-815b-479a-83a9-41111f0ad8cf.png)
    
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 | 17 | Correct! |
| 02 | Normal Weight  | height = 1.625, weight = 47.1 | BMI = 18 | 18  | Correct! |
| 03 | Overweight | height = 1.625, weight = 45.5 | BMI = 17 | 17 | Correct! |
| 04 | obese  | height = 1.625, weight = 47.1 | BMI = 18 |18  |Correct! |
|05 |underweight | height = 1.68, weight = 45 | BMI = 16 |16| Correct! |
|06|Normal|height = 1.75, weight = 65|BMI = 21.22|21.22|Correct!|
|07|Obses |height = 1.80, weight = 100|BMI = 30.86|30.86|Correct!|
|08|Normal |height = 1.65, weight = 57|BMI = 20.93|20.93|Correct!|
|09|Normal|height = 1.70, weight = 68|BMI = 23.53||23.53|Correct!|
|10|Normal |height = 1.85, weight = 80|BMI = 23.37|23.37|Correct!|
|11|Obses |height = 1.60, weight = 85|BMI = 33.2|33.2|Correct!|
|12|Underweight|height = 1.55, weight = 40|BMI = 16.62|16.62|Correct!|



*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Limitation: Less available input methods 
The BMI calculator that is currently available can only handle metric and imperial values, which limits its applicability to users who prefer alternative measuring systems. This might be improved by the programme adding support for additional units like kilos, pounds, and stones.
2. Extension: History of BMI Graph 
By including a function that charts the user's BMI history through time, the application could be made better. Users would be able to see their development and make better judgements regarding their fitness and health objectives thanks to this
3. Single-user interface as a drawback 
One user may only calculate their BMI at a time using the present programme. Adding support for multiple user accounts would be an upgrade, enabling each user to save their BMI results and monitor their development over time.
4. Limitation: Age range is constrained 
The BMI calculator app presently only serves adults, which limits its applicability to people under the age of 18. Expanding the application's age range to cover kids and teenagers would be a change that would provide families with more alternatives for tracking their family members' health.
5. Extension: Recommendations for health  Based on a user's BMI score, the programme could expand its usefulness by offering health advice. For instance, the programme can offer a target weight range, make dietary suggestions, or recommend exercises to help the user meet their BMI objectives.