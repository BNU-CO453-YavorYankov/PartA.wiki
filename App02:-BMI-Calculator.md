# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:

1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Features
1. Output a heading and a introduction explaining the application
2. Allow the use a choice of imperial (weight in stones and pounds, height in feet and inches) or metric units (weight in Kg, and height in metres)
3. Prompts the use to enter their weight and height.
4.Calculates and displays their BMI value.
 * BMI = (weight in kg) / (height in metres)2
 * BMI = (weight in pounds) x 703 / (height in inches)2
5. Outputs the WHO (World Health Organisation) weight status as illustrated below
6. Displays a message explaining to BAME groups their extra risks.
7. A Mobile Phone App version of the calculator

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| --- | --- |
| Underweight |	< 18.50
| Normal | 18.5 - 24.9
| Overweight | 25.0 - 29.9
| Obese Class I | 30.0 - 34.9
| Obese Class II | 35.0 - 39.9
| Obese Class III | >= 40.0

## Design
### UML Activity Diagram
![activity diagram](https://github.com/BNU-CO453/ConsoleApps15/raw/master/ConsoleAppProject/Images/App02_ActivityDiagram.jpg)

### UML Class Diagram
[![uml diagram](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UMLDiagrams/App02/Screenshot_1.png)](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UMLDiagrams/App02/Screenshot_1.png)
## Testing
### Console Screenshots
![screenshot](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App02/Screenshot_1.png)
![screenshot](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App02/Screenshot_2.png)
![screenshot](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/TestingScreenshots/App02/Screenshot_3.png)
### Web Screenshots
![screenshot](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/WebSreenshots/App02/Screenshot_1.png)<br>
![screenshot](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/WebSreenshots/App02/Screenshot_2.png)
<br>
![screenshot](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/WebSreenshots/App02/Screenshot_3.png)
<br>
![screenshot](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/WebSreenshots/App02/Screenshot_4.png)
<br>
![screenshot](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/WebSreenshots/App02/Screenshot_5.png)
<br>
### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/raw/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
| :---: | --- | --- | --- | --- | --- |
| 01 | Invalid units type | 3 | Error Message | Invalid choice |
| 02 | Invalid input | wrong | Error Message | Invalid input |
| 03 | Negative height | -2 | Error Message | Height cannot be less than zero! |

### Unit Tests
![unit testing](https://github.com/BNU-CO453-YavorYankov/PartA/blob/master/UnitTestingScreenshots/App02_new.png)

## Evaluation
1. Allow the user to send their weight status and BMI results to the GP.
2. Recommendations for a healthy lifestyle.
3. If the BMI is not in the normal weight group, provide advice on how to bring it to normal.
4. List of any diet plans if the weight status is above normal
5. Stories section of people who have had overweight or underweight and bring their weight status to normal. 