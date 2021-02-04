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
| :-----: | ------------- | ------------ | --------------- | ------------- | -------- |
| 01 | Miles to Feet | miles = 1.0 | 5280 | 5280 | ok
### Invalid Data
<hr>

## Evaluation