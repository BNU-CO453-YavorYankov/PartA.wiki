## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## Features Stage 1
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet The input and output should accept numbers that include the decimal point, and this app can use the fact that 1.0 miles is exactly 5280 feet.

## Features Stage 2
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input miles and convert it to feet.
3. Input feet and convert it to miles
4. Input miles and convert it to metres This app can use the fact that 1.0 miles contains 1609.34 metres

## Features Stage 3
The application should:

1. Output a heading with the name of the application and the name of the programmer.
2. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
3. Prompt the user to select which unit to convert to (Miles, feet or Metres)
4. Convert the from distance entered into the to distance using the selected units.
5. Output the distance in the to distance units.

## Design: UML Activity Diagram
![Stage 1](https://github.com/BNU-CO453/ConsoleApps15/raw/master/ConsoleAppProject/Images/AD_MilesToFeet.jpg)
![Stage 3](https://github.com/BNU-CO453/ConsoleApps15/raw/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)

## Design: UML Class Diagram
![UML class diagram](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UMLDiagrams/App01/UML.png)


## Testing: Screen Shots
### Feet to metres
![feet to metres](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App01/feet_to_metres.png)
![feet to metres](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App01/feet_to_metres_2.png)
### Feet to miles
![feet to miles](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App01/feet_to_miles.png)
![feet to miles](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App01/feet_to_miles_2.png)
### Metres to feet
![metres to feet](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App01/metres_to_feet.png)
![metres to feet](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App01/metres_to_feet_2.png)
### Metres to miles
![metres to miles](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App01/metres_to_miles.png)
![metres to miles](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App01/metres_to_miles_2.png)
### Miles to feet
![miles to feet](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App01/mile_to_feet.png)
![miles to feet](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App01/mile_to_feet_2.png)
### Miles to metres
![miles to metres](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App01/mile_to_metres.png)
![miles to metres](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App01/mile_to_metres_2.png)
### Invalid distance, unit and number
![invalid distance, unit and number](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App01/invalid_distance_unit_number.png)
## Unit Testing

![unit testing](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UnitTestingScreenshots/App01.png)

## Testing: Black Box

### Valid Data
<hr>

| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
| :---: | --- | --- | --- | --- | --- |
| 01 | Feet to Metres | feet = 3.28084 | 1.0 | 1.00 | ok
| 02 | Feet to Metres | feet = 6.56168 | 2.0 | 2.00 | ok
| 03 | Feet to Miles  | feet = 5280    | 1.0 | 1.00 | ok
| 04 | Feet to Miles  | feet = 10560   | 2.0 | 2.00 | ok
| 05 | Metres to Feet | metres = 1.0   | 3.28084 | 3.28 | ok
| 06 | Metres to Feet | metres = 2.0   | 6.56168 | 6.56 | ok
| 07 | Metres to Miles | metres = 1609.34 | 1.0 | 1.00 | ok
| 08 | Metres to Miles | metres = 3218.69 | 2.0 | 2.00 | ok
| 09 | Miles to Feet | miles = 1.0 | 5280  | 5280.00  | ok
| 10 | Miles to Feet | miles = 2.0 | 10560 | 10560.00 | ok
| 11 | Miles to Metres | miles = 1.0 | 1609.35 | 1609.35 | ok
| 12 | Miles to Metres | miles = 2.0 | 3218.69 | 3218.69 | ok

### Invalid Data
<hr>

| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
| :---: | --- | --- | --- | --- | --- |
| 01 | Invalid distance | miles = 1.0m     | Error Message | Invalid input!  | 
| 02 | Invalid unit     | choice = 55      | Error Message | Invalid choice! | 
| 03 | Invalid number   | choice = "miles" | Error Message | Invalid input!  | 

## Evaluation

1. The app will throw an exception or print out an error message if the user chooses the same unit as the convert from. 
2. After each conversion the app will ask the user if he would like to convert one more time.
3. Keep the user history with all conversions.
4. Add more units to the app.
5. Simple GUI:
    - On the app start a menu will appear with options convert, history and exit. 
    - The user will navigate through the options with arrow keys on its keyboard.