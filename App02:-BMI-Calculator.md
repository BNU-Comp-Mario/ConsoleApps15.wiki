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
![Class Diagram](https://github.com/BNU-Comp-Mario/ConsoleApps15/blob/master/img/classdiagramapp02.PNG)
## Testing
### Console Screen Shots (12 Marks)
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace these examples*    
![Testing01](https://github.com/BNU-Comp-Mario/ConsoleApps15/blob/master/img/app02testing01.PNG)
![Testing02](https://github.com/BNU-Comp-Mario/ConsoleApps15/blob/master/img/app02testing02.PNG)   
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
| 01 | Metric Units Testing | 45.5kg & 1.52m | BMI 19 Normal | Your BMI is 19. You are Normal! | Expected Result |
| 02 | Metric BMI Testing | 55kg & 1.90m | BMI 15 Underweight | Your BMI is 15. You are Underweight! | Expected Result |
| 03 | Metric BMI Testing | 80kg & 1.70m| BMI 27 Overweight | Your BMI is 27. You are Overweight! | Expected Result |
| 04 | Metric BMI Testing | 86.4kg & 1.62m | BMI 32 Obese Class 1 | Your BMI is 32. You are Obese Class I | Expected Result |
| 05 | Metric BMI Testing | 86kg & 1.52m | BMI 37 Obese Class 2 | Your BMI is 37. You are Obese Class II | Expected Result |
| 06 | Metric BMI Testing | 98kg & 1.52m | BMI 42 Obese Class 3 | Your BMI is 42. You are Obese Class III | Expected Result |
| 07 | Misspelt Metric Unit Choice | mtric | Error | Error: Invalid Unit Choice | Error Displayed as Expected |
| 08 | Misspelt Imperial Unit Choice | imperl | Error | Error: Invalid Unit Choice | Error Displayed as Expected |
| 09 | Try To Input a Different Unit Choice | qwerty | Error | Error: Invalid Unit Choice | Error Displayed as Expected |
| 10 | Metric BMI Testing | BMI 29 Overweight | 68.2kg & 1.52m | Your BMI is 29. You are Overweight! | Expected Result |
| 11 | Metric BMI Testing | BMI 28 Overweight | 68.2kg & 1.54m | Your BMI is 28. You are Overweight! | Expected Result |
| 12 | Metric BMI Testing | BMI 27 Overweight | 68.2kg & 1.57m | Your BMI is 27. You are Overweight! | Expected Result |
| 13 | Metric BMI Testing | BMI 26 Overweight | 68.2kg & 1.60m | Your BMI is 26. You are Overweight! | Expected Result |
| 14 | Metric BMI Testing | BMI 25 Overweight | 68.2kg & 1.62m | Your BMI is 25. You are Overweight! | Expected Result |
| 15 | Metric BMI Testing | BMI 24 Normal | 68.2kg & 1.65m | Error: Invalid Data | Error |
| 16 | Metric BMI Testing | BMI 23 Normal | 68.2kg & 1.67m | Your BMI is 24. You are Normal! | Expected Result |
| 17 | Metric BMI Testing | BMI 22 Normal | 68.2kg & 1.70m | Your BMI is 23. You are Normal! | Expected Result |
| 18 | Metric BMI Testing | BMI 21 Normal | 68.2kg & 1.72m | Your BMI is 22. You are Normal! | Expected Result |
| 19 | Metric BMI Testing | BMI 20 Normal | 68.2kg & 1.75m | Your BMI is 21. You are Normal! | Expected Result |
| 20 | Metric BMI Testing | BMI 19 Normal | 68.2kg & 1.77m | Your BMI is 20. You are Normal! | Expected Result |
| 21 | Metric BMI Testing | BMI 18 Normal | 68.2kg & 1.80m | Your BMI is 19. You are Normal! | Expected Result |
| 22 | Metric BMI Testing | BMI 17 Normal | 68.2kg & 1.83m | Your BMI is 18. You are Normal! | Expected Result |
| 22 | Metric BMI Testing | BMI 40 Obese Class 3 | 93kg & 1.52m | Your BMI is 40. You are Obese Class III | Expected Result |
| 23 | Metric BMI Testing | BMI 39 Obese Class 2 | 90kg & 1.54m | Your BMI is 37. You are Obese Class II | Expected Result |
| 24 | Metric BMI Testing | BMI 31 Obese Class 1 | 75kg & 1.54m | | Expected Result |
| 25 | Imperial Units Testing | imperialBmiResult = (Pounds * 703) / (Inches*Inches); // I tried this formula with many different syntaxes and none worked properly so all the final values are wrong |
## Evaluation (20 Marks)
1. Add one history page with the last calculations.
2. Show global population statistics. 
3. Show BAME warning on a separate page instead of every calculation.
4. Adding the option to share you're BMI calculation with other users.
5. Save the best and worst BMI calculation on the device.