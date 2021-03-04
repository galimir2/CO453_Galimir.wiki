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
![Class Diagram](https://github.com/galimir2/CO453_Galimir/blob/master/ConsoleAppProject/App02/Class%20Diagram.PNG)
## Testing
### Console Screen Shots (12 Marks)
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace these examples*    
![BMI Calculator](https://github.com/galimir2/CO453_Galimir/blob/master/ConsoleAppProject/App02/Visual%20Studio%20Debug%20Console.PNG)    
### Web Screen Shots (12 Marks)
*Please replace these examples*    

<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Input.jpg" width="400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Menu.jpg" width=400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Output.jpg" width=400" />     
    
### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)
### Black Box **OR** Unit Tests (48 Marks)
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Select Metric | metric | Should tell you to enter KGs and CMs | Enter KGs and after CMs | ok |
| 02 | Select Imperial | imperial | Should tell you to enter stones, pounds and inches | tells you to enter stones, pounds and inches | ok |
| 03 | Calculate metric | 50kg and 190cm | BMI 13.850415512465373 | 13.850415512465373 | ok |
| 04 | Calculate metric 2 | 90kg and 190cm | BMI 24.93074792243767 | 24.93074792243767 | ok |
| 05 | Metric Underweight | 50kg and 190cm | "You are underweight!" | "You are underweight!" | ok |
| 06 | Metric Overweight | 90kg and 190cm | "You are overweight!" | "You are overweight!" | ok |
| 07 | Metric Normal weight | 80kg and 190cm | "You are healthy and you are in the normal range!" | "You are healthy and you are in the normal range!" | ok |
| 08 | Metric Obese level 1 | 100kg and 180cm | "You are obese level 1!" | "You are obese level 1!" | ok |
| 09 | Metric Obese level 2 | 100kg and 160cm | "You are obese level 2!" | "You are obese level 2!" | ok |
| 10 | Metric Obese level 3 | 120kg and 150cm | "You are obese level 3!" | "You are obese level 3!" | ok |
| 11 | Imperial Normal weight | 11 stones, 4 pounds, 6 feet and 2 inches | BMI 20.283783783783782 normal range | BMI 20.283783783783782 normal range | ok |
| 12 | Imperial Obese Level 1 | 14 stones, 7 pounds, 5 feet and 4 inches | BMI 34.841064453125 obese level 1 range | BMI 34.841064453125 obese level 1 range | ok |
| 13 | Imperial Underweight | 6 stones, 2 pounds, 6 feet and 2 inches | BMI 11.04054054054054 underweight | BMI 11.04054054054054 underweight | ok |
| 14 | Imperial Obese Level 2 | 14 stones, 10 pounds, 5 feet and 2 inches | BMI 37.67377731529657 obese level 2 range | BMI 37.67377731529657 obese level 2 range | ok |
| 15 | Imperial Obese Level 3 | 20 stones, 11 pounds, 5 feet and 2 inches | BMI 53.2187825182102 obese level 3 range | BMI 53.2187825182102 obese level 3 range | ok |
| 16 | Imperial Overweight | 14 stones, 4 pounds, 6 feet and 0 inches | BMI 27.121913580246915 overweight | BMI 27.121913580246915 overweight | ok |
| 17 | Heading prints out | Run the app | "BMI calculator By Galimir Bozmarov" | "BMI calculator By Galimir Bozmarov" | ok |
| 18 | Test for Decimal number input | 50.5kg and 190.5cm | BMI 13.91558338672233 Underweight | BMI 13.91558338672233 Underweight | ok |
| 19 | Capital letters input for Metric | METRIC | Should ask to enter KGs | Asks to input KGs | ok |
| 20 | Capital letters input for Imperial | IMPERIAL | Should ask to enter Stones | Asks to input Stones | ok |
| 21 |  |  |  |  | ok |
| 22 |  |  |  |  | ok |
| 23 |  |  |  |  | ok |
| 24 |  |  |  |  | ok |
   
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Add a menu for the user to chose metric or imperial.
2. Round up the answer as it gives up very big number.
3. Add diet suggestion for each of the different weight categories.
4. Add more information about the different weight categories.
5. Chose gender between Male or Female.