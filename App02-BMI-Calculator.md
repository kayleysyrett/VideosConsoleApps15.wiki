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
1. Allow the use a choice of imperial (weight in stones and pounds, height in feet and inches) or metric units (weight in Kg, and height in metres)
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below
5. Displays a message explaining to BAME groups their extra risks.
6. A Mobile Phone App version of the calculator

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |
## Design
### UML Activity Diagram
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02_ActivityDiagram.jpg)
### UML Class Diagram (10 Marks)

https://github.com/kayleysyrett/VideosConsoleApps15/blob/master/ConsoleAppProject/Images/App02%20Class%20Diagram.JPG

## Testing
### Console Screen Shots (12 Marks)
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Uploaded testing - KS*
https://github.com/kayleysyrett/VideosConsoleApps15/blob/master/ConsoleAppProject/Images/App02%20Testing.JPG
  
### Web Screen Shots (12 Marks)

*Uploaded testing KS*
https://github.com/kayleysyrett/VideosConsoleApps15/blob/master/ConsoleAppProject/Images/App02%20Testing2.JPG

*Please replace these examples*    

<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Input.jpg" width="400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Menu.jpg" width=400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Output.jpg" width=400" />     
    
### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)
### Black Box **OR** Unit Tests (48 Marks)
*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests* 

Black Box Testing - KS
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Metric Underweight   | 45kg 193cm       | 12 | 12 | ok |
| 02 | Metric Underweight   | 45kg 157cm       | 18 | 18 | ok |
| 03 | Metric Healthy       | 47kg 160cm       | 18 | 18 | ok |
| 04 | Metric Healthy       | 90kg 193cm       | 24 | 24 | ok |
| 05 | Metric Overweight    | 59kg 152cm       | 25 | 25 | ok |
| 06 | Metric Overweight    | 84kg 167cm       | 29 | 30 |  / |
| 07 | Metric Obese         | 70kg 152cm       | 30 | 30 | ok |
| 08 | Metric Obese         | 81kg 154cm       | 34 | 34 | ok |
| 09 | Metric Obese 2       | 84kg 154cm       | 35 | 35 | ok |
| 10 | Metric Obese 2       | 95kg 154cm       | 39 | 39 | ok |
| 11 | Metric Obese 3       | 93kg 152cm       | 40 | 40 | ok |
| 12 | Metric Obese 3       | 97kg 152cm       | 42 | 42 | ok |
| 13 | Imperial Underweight | 100lbs 6ft 4inch | 12 | 12 | ok |
| 14 | Imperial Underweight | 100lbs 5ft 2inch | 18 | 18 | ok |
| 15 | Imperial Healthy     | 105lbs 5ft 3inch | 18 | 18 | ok |
| 16 | Imperial Healthy     | 145lbs 5ft 4inch | 24 | 24 | ok |
| 17 | Imperial Overweight  | 130lbs 5ft 0inch | 25 | 25 | ok |
| 18 | Imperial Overweight  | 155lbs 5ft 1inch | 29 | 29 | ok |
| 19 | Imperial Obese       | 165lbs 5ft 2inch | 30 | 30 | ok |
| 20 | Imperial Obese       | 180lbs 5ft 1inch | 34 | 34 | ok |
| 21 | Imperial Obese 2     | 215lbs 5ft 5inch | 35 | 35 | ok |
| 22 | Imperial Obese 2     | 215lbs 5ft 2inch | 39 | 39 | ok |
| 23 | Imperial Obese 3     | 205lbs 5ft 0 inch| 40 | 40 | ok |
| 24 | Imperial Obese 3     | 215lbs 5ft 0 inch| 42 | 42 | ok |   
 
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Include links for the user to access further information about their health status after using the calculator
2. Reset feature, so that the user can start program again without having to close and then restart the program
3. Should include further options for the user to add their age, gender etc.
4. Add an error message for when a user inputs the incorrect information, currently it doesn't advise the user of the error and does not reset the program
5. Condense the WHO Message or change it so that it appears on more than one line. 