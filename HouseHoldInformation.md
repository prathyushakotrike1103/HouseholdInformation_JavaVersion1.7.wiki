1.	Objective:

The goal of project is to process input data, which includes information about occupant and their households and produce an output. The output contains information about each household and number of occupants, also presenting details of each occupant in specific household sorted by Last Name then First Name, with all occupants aged above 18.

2.	Implementation:

The code is developed as a standalone executable in the Java programming language, adhering to the given instructions. The application processes the specified input data from a text file/csv file and the expected output displayed on the console.

3.	Input Data:

The input data file comprises values representing individuals' information, enclosed in double quotes, and separated by commas. These values include First Name, Last Name, Address, City, State, and Age.

4.	Output:

The expected output includes:
•	Each household and the number of occupants.
•	For each household, the First Name, Last Name, Address, City, State and Age of occupants sorted by Last Name then First Name, considering only those older than 18.


5.	Approach:

a.	Parse the input data to extract information about individuals and their households.
b.	Group individuals by households and count the number of occupants in each household.
c.	For each household, filter out occupants older than 18.
d.	Sort the remaining occupants by Last Name then First Name.
e.	Print the household information, the number of occupants, and the sorted details of eligible occupants.

6.	Assumptions:

The input data is well-formatted i.e., individuals' information, enclosed in double quotes, and separated by commas, and each record contains all required fields.

7.	Main Functionality:

The script is designed to perform the following main steps:
•	Read input data from a text file.
•	Process the data to organize information by households.
•	Filter and sort occupants details based on specific criteria.
•	Generate and display the desired output.

8.	File Handling:

The application utilizes Java's file handling capabilities to read input data from a text file/csv file. It adheres to the specified file format, which contains comma-separated values enclosed in double quotes.


9.	Data Processing:

•	Parsing: Parse the input data to extract individual details, including First Name, Last Name, Address, City, State, and Age.
•	Grouping: Group individuals by households based on shared addresses and make sure address doesn’t contain any special characters and all characters are converted to upper case.
•	Counting: Determine the count of occupants in each household.
•	Filtering: Filter out occupants aged 18 and below.
•	Sorting: Sort eligible occupants by Last Name, then by First Name.


10.	 Output Generation:

•	Household Information: Display details for each household. (Address & no of occupants)
•	Occupant Information: Present sorted information for occupants aged 18 and above.

11.	Error Handling:
The code includes error-handling mechanisms to gracefully manage scenarios like missing or incomplete data in the input file.

12.	Unit Testing:

Unit tests cover various scenarios, including different input formats, edge cases and age variations, ensuring the reliability and correctness of the code.

Sample Input

![image](https://github.com/prathyushakotrike1103/HouseHoldInformation/assets/63363471/20531579-661e-4b49-b664-9fdbc48780b0)

 

Sample Output

![image](https://github.com/prathyushakotrike1103/HouseholdInformation_JavaVersion1.7/assets/63363471/ca230b46-2a49-45c2-873d-fdce68501c3b)

 


![image](https://github.com/prathyushakotrike1103/HouseHoldInformation/assets/63363471/be1df776-16c8-4fa5-a0ce-35d99a66d75a)




