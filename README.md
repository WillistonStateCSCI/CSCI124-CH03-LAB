# CSCI124-CH03-LAB
Programming Exercises From C++ Programming: From Problem Analysis to Program Design by DS Malik
## CH03PE08 Instructions
Linda is starting a new cosmetic and clothing business and would like to make a net profit of approximately 10% after paying all the expenses, which include merchandise cost, store rent, employees’ salary, and electricity cost for the store. 

She would like to know how much the merchandise should be marked up so that after paying all the expenses at the end of the year she gets approximately 10% net profit on the merchandise cost. 

Note that after marking up the price of an item she would like to put the item on 15% sale. 
  
Write a program that prompts Linda to enter:
1. The total cost of the merchandise.
2. The salary of the employees (including her own salary).
3. The yearly rent.
4. The estimated electricity cost. 

The program then outputs how much the merchandise should be marked up (as a percentage) so that Linda gets the desired profit.

> Since your program handles currency, make sure to use a data type that can store decimals with a decimal precision of 2. 
### CH03PE08 Test A  - No Expenses Except Cost of Merchandise
**Input:**  
25000    
0    
0    
0    
**Output:**  
Merchandise should be marked up by approximately 129.41%   
### CH03PE08 Test B  - Including Salaries, but no other Expenses
**Input:**  
25000  
12000  
0  
0  
**Output:**  
Merchandise should be marked up by approximately 185.88%  
### CH03PE08 Test C - Including All Expenses except Electricity 
**Input:**  
25000  
12000  
2000  
0    
**Output:**  
Merchandise should be marked up by approximately 195.29%   
### CH03PE08 Test D  
**Input:**  
25000  
12000  
2000  
200  
**Output:**  
Merchandise should be marked up by approximately 196.24%   

## CH03PE12 Instructions  
Two cars *A* and *B* leave an intersection at the same time. Car *A* travels west at an average speed of *x* miles per hour and car *B* travels south at an average speed of *y* miles per hour.

Write a program that prompts the user to enter:
1. The average speed of both the cars.
2. The elapsed time (in hours and minutes, separated by a space).
 * Ex: For two hours and 30 minutes, **2 30** would be entered.

The program then outputs:
1. The (shortest) distance between the cars.

> Because your answer should be in decimal format with a precision to at least 2 decimal places, be careful when performing mathematical operations on different data types, it might give you unexpected results.  
### CH03PE12 Test A - Car A does not move  
**Input:**  
0  
35  
2 30    
**Output:**  
The shortest distance between the cars is:  87.50 mile(s).  
### CH03PE12 Test B - Car B does not move  
**Input:**  
25  
0  
2 30    
**Output:**  
The shortest distance between the cars is:  62.50 mile(s).  
### CH03PE12 Test C - Both Cars Move
**Input:**  
25  
35  
2 30    
**Output:**  
The shortest distance between the cars is:  107.53 mile(s).  
### CH03PE12 Test D - Alternate Problem
**Input:**  
5  
15  
4 10    
**Output:**  
The shortest distance between the cars is:  65.88 mile(s).  
