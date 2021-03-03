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

## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Metric Underweight   | 45kg 193cm | 12 | | |
| 02 | Metric Underweight   | 45kg 157cm | 18| | |
| 03 | Metric Healthy       | 47kg 160cm | 18 | | |
| 04 | Metric Healthy       | 90kg 193cm | 24 |  | |
| 05 | Metric Overweight    | 59kg 152cm | 25 | | |
| 06 | Metric Overweight    | 84kg 167cm | 29| | |
| 07 | Metric Obese         | 70kg 152cm | 30| | |
| 08 | Metric Obese         | 97kg 180cm | 34 | | |
| 09 | Metric Obese 2       | 93kg 152cm | 35| | |
| 10 | Metric Obese 2       | 95kg 154cm | 39 | | |
| 11 | Metric Obese 3       | 93kg 152cm | 40| | |
| 12 | Metric Obese 3       | 97kg 152cm | 42| | |
| 13 | Imperial Underweight | miles = 1.0 | 5280 | 5280 | ok |
| 14 | Imperial Underweight | miles = 2.0 | 10560 | 10560 | ok |
| 15 | Imperial Healthy     | feet = 5280 | 1.0 | 1.0 | ok |
| 16 | Imperial Healthy     | feet = 10560 | 2.0 | 2.0 | ok |
| 17 | Imperial Overweight  | miles = 1.0 | 1609.34 | 1609.34 | ok |
| 18 | Imperial Overweight  | miles = 2.0 | 3218.69 | 3218.69 | ok |
| 19 | Imperial Obese       | metres = 1609.34 | 1.0 | 1.0 | ok |
| 20 | Imperial Obese       | metres = 3218.69 | 2.0 | 2.0| ok |
| 21 | Imperial Obese 2     | metres = 1.0 | 3.28084 | 3.28084 | ok |
| 22 | Imperial Obese 2     | metres = 2.0 | 6.56168 | 6.56168 | ok |
| 23 | Imperial Obese 3     | feet = 3.28084 | 1.0 | 1.0 | ok |
| 24 | Imperial Obese 3     | feet = 6.56168 | 2.0 | 2.0 | ok |   
 
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation