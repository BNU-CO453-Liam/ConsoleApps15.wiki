# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.
## Features Stage 1
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
The input and output should accept numbers that include the decimal point, and this app can use the fact that 1.0 miles is exactly 5280 feet.
## Features Stage 2
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input miles and convert it to feet.
3. Input feet and convert it to miles
4. Input miles and convert it to metres
This app can use the fact that 1.0 miles contains 1609.34 metres
## Features Stage 3
The Application should:
1. Output a heading with the name of the application and the name of the programmer.
2. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
3. Prompt the user to select which unit to convert to (Miles, feet or Metres)
4. Convert the from distance entered into the to distance using the selected units.
5. Output the distance in the to distance units.
## Design: UML Activity Diagram
### Stage 1
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/AD_MilesToFeet.jpg)
### Stage 3
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
## Design: UML Class Diagram (10 Marks)

![App01 Class Diagram](https://github.com/BNU-CO453-Liam/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-UML-Diagram.jpg)

## Testing: Screen Shots (16 Marks)
![Screen Shot](https://github.com/BNU-CO453-Liam/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-Test.jpg)
![Screen Shot](https://github.com/BNU-CO453-Liam/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-console2.jpg)
![Screen Shot](https://github.com/BNU-CO453-Liam/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-console3.jpg)
![Screen Shot](https://github.com/BNU-CO453-Liam/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-console4.jpg)
![Screen Shot](https://github.com/BNU-CO453-Liam/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-console5.jpg)
![Screen Shot](https://github.com/BNU-CO453-Liam/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01-console6.jpg)





## Unit Testing (24 Marks)
![Unit Testing](https://github.com/BNU-CO453-Liam/ConsoleApps15/blob/master/ConsoleAppProject/Images/app01-unit-test.jpg)

## Testing: Black Box (30 Marks)
## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 1.0 | 5280 | 5280 | ok |
| 02 | Miles to Feet | miles = 2.0 | 10560 | 10560 | ok |
| 03 | Feet to Miles | feet = 5280 | 1.0 | 1 | could display float |
| 04 | Feet to Miles | feet = 10560 | 2.0 | 2 | could display float |
| 05 | Miles to Metres | miles = 1.0 | 1609.34 | 1609.34 |ok |
| 06 | Miles to Metres | miles = 2.0 | 3218.69 | 3218.68 | ok |
| 07 | Metres to Miles | metres = 1609.34 | 1.0 | 1 | could display float |
| 08 | Meters to Miles | metres = 3218.69 | 2.0 | 2 | could display float |
| 09 | Metres to Feet | metres = 1.0 | 3.28084 | 3.28084 | ok |
| 10 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168 | ok |
| 11 | Feet to Metres | feet = 3.28084 | 1.0 | 1 | could display as float |
| 12 | Feet to Metres | feet = 6.56168 | 2.0 | 2 | could display as float |

## Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message | ok | ok |
| 02 | Invalid unit | choice = 55 | Error Message | ok | ok |
| 03 | Invalid number | choice = "miles" | Error Message | "Invalid distance" | existing error handling seems to solve the issue anyway |
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Limitation - If a user has selected a unit to convert from, then that unit could be made unavailable to select for a unit to convert to.
2. Improvement - Extra units could be added to convert such as kilometres, yards, centimetres etc.
3. Extension - A method could be added that asks the user if they want to convert a different pair of units after.
4. Improvement - Portions of the console could be cleared after unit selections to improve the presentation and readability.
5. Extension - A method could be created to log conversion history to a file.
