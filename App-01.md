This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example, it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
5. Input a distance in feet and convert it to miles     
6. Input a distance in miles and convert it to metres     

The input and output should accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

 7. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
 8. Prompt the user to select which unit to convert to (Miles, feet or Metres)
 9. Convert the from distance entered into the to distance using the selected units.
10. Output the distance in the to distance units.     
11. Output an error message when an invalid distance is entered
12. Output an error message when an invalid unit choice is entered

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

13. A Mobile Phone App version of the distance converter or
14. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Activity Diagram
*The student should replace this diagram with their own activity or use a case diagram using a different colour other than blue.*
![](https://raw.githubusercontent.com/BNU-CO453/MohammadConsoleAppSolution/ea2a0c4763711b5dda8d87ea546adfcddba3637b/Diagram%202.png)

The student should add a Class diagram of their completed App01 here*

![](https://user-images.githubusercontent.com/114746600/222963878-7633315e-3b4d-49cd-ad9c-c6a365f36700.png)


## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data
*The student must replace this screen shot with a similar one containing their name.*


![](https://user-images.githubusercontent.com/114746600/222916410-57b753ec-e932-4175-a287-34e7b4a0f1bd.png)

### Screen Shot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.
### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.
### Screen Shot 4

![](https://user-images.githubusercontent.com/114746600/222963356-ceac12c5-a4e4-43b1-ab20-135e115e2d89.png)


## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![Unit Testing](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/UnitTests-App01.jpg)

*This screenshot needs replacing by the students' own unit testing*

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2.0 | 10560 | 10560 | correct!|
| 02 | Feet to Miles | feet = 10560 | 2.0 | 2.0 | correct!|
| 03 | Miles to Metres | metres = 2.0 | 3218.69 | 3218.6 |Correct! |
| 04 | Metres to Miles | metres = 3218.69 | 2.0 | 2.0000062137273664 Mile  | correct |
| 05 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168 | Correct! |
| 06 | Feet to Metres | feet = 6.56168 | 2.0 | 2,0 | Correct! |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat| Invalid try again! |Correct! |
| 02 | Invalid distance | miles = -50 | Error Message & repeat | Invalid try again !    | Correct! |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat | Invalid try again!  |Correct! |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Limited Unit Options: The distance calculator app might only offer a few different units that can be converted. This might make it less useful for those who need to convert uncommon units or units used just in particular fields or areas.
2. More Units: The software might be enhanced to support extra units, like astronomical units or light years, for measuring distance.
3. Possibilities for Customization: The app might let users alter the user interface, the number of units displayed, or their preferences to better fit their requirements.
4. Restrictions due to language: If the app only supports one language, it could be challenging for users who aren't native speakers to use or understand the programme.
5. In order to reach a larger audience, the software might be made available in a variety of languages.