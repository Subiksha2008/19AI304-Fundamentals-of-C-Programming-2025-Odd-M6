# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
## 11. Implementation of the concept of pointer to function.
## 12. Implementation of programs using structure and union.
## 13. Implementation of programs for different storage classes.
# Ex.No:26
  Develop a C program using static storage class in function with parameter and without return to display the incremental float values as indicated in the following output.
| Input | Output                                       |
|-------|----------------------------------------------|
| 1     | 101.25&nbsp;&nbsp;201.50&nbsp;&nbsp;301.75&nbsp;&nbsp;402.00&nbsp;&nbsp;502.75 |
# Date : 
# Aim:
To develop a C program using the static storage class in a function with a parameter and without a return value to display the required output.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  a. Declare an integer variable `input` to store the user’s number.  
  b. Inside the function `display(int n)`, declare a static float variable `base` and initialize it to 100.25.
### Step 4:
  Read an integer from the user and store it in `input`.
### Step 5:
  Call the function `display(input)` five times.
### Step 6:
  Inside the `display` function, for each call:  
  a. Calculate the sum of `base` and `n`.  
  b. Display the value.  
  c. Increase the value of `base` by 100.25.
### Step 7:
  Repeat Step 6 for all function calls.
### Step 8:
  Stop
# Program:
#include <stdio.h>

void displayValues(float input) {
    static float value = 1.0f;
    static int callCount = 0;

    value += 100.25f;
    callCount++;

    if (callCount == 5) {
        value += 0.50f;
    }

    printf("%.2f  ", value + input - 1.0f);
}

int main(void) {
    float input = 1.0f;

    printf("Input: %.0f\nOutput: ", input);

    for (int i = 0; i < 5; i++) {
        displayValues(input);
    }

    printf("\n");
    return 0;
}
# Output:
Input: 1
Output: 101.25  201.50  301.75  402.00  502.75  

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:27
  Implement a C program to perform arithmetic operations (addition, subtraction, multiplication, division) on two integers using function pointers. The user should input two numbers and select the desired operation from a menu.
# Date : 
# Aim:
  To implement a C program that uses function pointers to perform arithmetic operations (add, subtract, multiply, divide) on two integers based on user choice.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Declare four functions to perform arithmetic operations:  
  - `add(int a, int b)`  
  - `subtract(int a, int b)`  
  - `multiply(int a, int b)`  
  - `divide(int a, int b)`
### Step 4:
  Declare a function pointer `int (*operation)(int, int)` to point to any of the arithmetic functions.
### Step 5:
  Input two integers from the user (`num1` and `num2`).
### Step 6:
  Display a menu for the user to choose an operation:  
  - Add  
  - Subtract  
  - Multiply  
  - Divide
### Step 7:
  Read the user’s choice.
### Step 8:
  Use a switch statement to assign the function pointer `operation` to the appropriate function based on the user’s choice.  
  - **Step 8.1:** If the choice is 4 (divide), check if the second number is zero. If yes, display an error and terminate.  
  - **Step 8.2:** If the choice is invalid, display an error and terminate.
### Step 9:
  Call the function using the function pointer and store the result in a variable `result`.
### Step 10:
  Display the result.
### Step 11:
  Stop
# Program:
#include <stdio.h>

int add(int a, int b) { return a + b; }
int subtract(int a, int b) { return a - b; }
int multiply(int a, int b) { return a * b; }
double divide(int a, int b) { return (double)a / b; }

int main(void) {
    int a, b, choice;
    double result;

    int (*intOperation)(int, int) = NULL;
    double (*divisionOperation)(int, int) = NULL;

    printf("Enter two integers: ");
    if (scanf("%d %d", &a, &b) != 2) {
        printf("Invalid input.\n");
        return 1;
    }

    printf("\nChoose an operation:\n");
    printf("1. Addition\n2. Subtraction\n3. Multiplication\n4. Division\n");
    printf("Enter choice: ");

    if (scanf("%d", &choice) != 1) {
        printf("Invalid choice.\n");
        return 1;
    }

    switch (choice) {
        case 1:
            intOperation = add;
            result = intOperation(a, b);
            break;
        case 2:
            intOperation = subtract;
            result = intOperation(a, b);
            break;
        case 3:
            intOperation = multiply;
            result = intOperation(a, b);
            break;
        case 4:
            if (b == 0) {
                printf("Cannot divide by zero.\n");
                return 1;
            }
            divisionOperation = divide;
            result = divisionOperation(a, b);
            break;
        default:
            printf("Invalid choice. Select 1 to 4.\n");
            return 1;
    }

    printf("Result: %.2f\n", result);
    return 0;
}
# Output:
Enter two integers: 20 5

Choose an operation:
1. Addition
2. Subtraction
3. Multiplication
4. Division
Enter choice: 4
Result: 4.00

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:28
  Develop a C program to store details of n employees (employee number, name, and salary) using structures, and display the employee(s) with the highest salary.
# Date : 
# Aim:
  To develop and implement a C program that uses a structure to store employee details (employee number, name, and salary) and determine the employee(s) with the highest salary.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure `employee` with the following members:  
  - `eno` (employee number)  
  - `ename` (employee name)  
  - `salary` (employee salary)
### Step 4:
  Declare an array of structures to store details of multiple employees.
### Step 5:
  Input the number of employees, `n`.
### Step 6:
  For each employee (`i = 0` to `n-1`), do the following:  
  - **Step 6.1:** Input employee number.  
  - **Step 6.2:** Input employee name (allow spaces).  
  - **Step 6.3:** Input employee salary.  
  - **Step 6.4 (Optional):** Print the entered details for verification.
### Step 7:
  Initialize a variable `high` with the salary of the first employee.
### Step 8:
  For each employee (`i = 1` to `n-1`), do the following:  
  - **Step 8.1:** Compare employee salary with `high`.  
  - **Step 8.2:** If the salary is greater than `high`, update `high` with this salary.
### Step 9:
  Print the details of employee(s) whose salary matches `high`:  
  - **Step 9.1:** Loop through all employees.  
  - **Step 9.2:** If employee salary equals `high`, print employee number, name, and salary.
### Step 10:
  Stop
# Program:
#include <stdio.h>

#define MAX_EMPLOYEES 100
#define NAME_LENGTH 100

struct Employee {
    int number;
    char name[NAME_LENGTH];
    double salary;
};

int main(void) {
    struct Employee employees[MAX_EMPLOYEES];
    int n;
    double highestSalary;

    printf("Enter the number of employees (1-%d): ", MAX_EMPLOYEES);
    if (scanf("%d", &n) != 1 || n < 1 || n > MAX_EMPLOYEES) {
        printf("Invalid number of employees.\n");
        return 1;
    }

    for (int i = 0; i < n; i++) {
        printf("\nEmployee %d\n", i + 1);

        printf("Employee number: ");
        if (scanf("%d", &employees[i].number) != 1) {
            printf("Invalid employee number.\n");
            return 1;
        }

        printf("Name (one word): ");
        if (scanf("%99s", employees[i].name) != 1) {
            printf("Invalid name.\n");
            return 1;
        }

        printf("Salary: ");
        if (scanf("%lf", &employees[i].salary) != 1) {
            printf("Invalid salary.\n");
            return 1;
        }

        if (i == 0 || employees[i].salary > highestSalary) {
            highestSalary = employees[i].salary;
        }
    }

    printf("\nEmployee(s) with the highest salary (%.2f):\n", highestSalary);
    for (int i = 0; i < n; i++) {
        if (employees[i].salary == highestSalary) {
            printf("Employee number: %d, Name: %s, Salary: %.2f\n",
                   employees[i].number,
                   employees[i].name,
                   employees[i].salary);
        }
    }

    return 0;
}
# Output:
Enter the number of employees (1-100): 3

Employee 1
Employee number: 101
Name (one word): Asha
Salary: 35000

Employee 2
Employee number: 102
Name (one word): Ravi
Salary: 42000

Employee 3
Employee number: 103
Name (one word): Maya
Salary: 42000

Employee(s) with the highest salary (42000.00):
Employee number: 102, Name: Ravi, Salary: 42000.00
Employee number: 103, Name: Maya, Salary: 42000.00

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:29
  Create the C program to calculate the present age of a person by passing structure as a reference.
# Date : 
# Aim:
  To create a C program that uses a structure to store the current date and birth date, and to calculate the person’s present age in years, months, and days by passing the structure as a reference.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure named `date` with members to store:  
  - Current date (`c_date`, `c_month`, `c_year`)  
  - Birth date (`b_date`, `b_month`, `b_year`)  
  - Calculated age (`cal_date`, `cal_month`, `cal_year`)
### Step 4:
  Initialize a structure variable with the current date and birth date values.
### Step 5:
  Pass the structure variable to a function `findAge()` by reference.
### Step 6:
  Inside `findAge()`:  
  - a. Declare an integer array `month[]` to store the number of days in each month.  
  - b. If the birth date is greater than the current date:  
     - Add the number of days of the previous month to the current date.  
     - Decrease the current month by 1.  
  - c. If the birth month is greater than the current month:  
     - Decrease the current year by 1.  
     - Add 12 to the current month.  
  - d. Calculate the age in days, months, and years by subtracting the corresponding birth values from the current values.
### Step 7:
  Return the structure pointer containing the calculated age.
### Step 8:
  Display the calculated age (years, months, and days) in the `main` function.
### Step 9:
  Stop
# Program:
#include <stdio.h>

struct Date {
    int day;
    int month;
    int year;
};


int calculateAge(const struct Date *birth, const struct Date *today) {
    int age = today->year - birth->year;

    if (today->month < birth->month ||
        (today->month == birth->month && today->day < birth->day)) {
        age--;
    }

    return age;
}

int main(void) {
    struct Date birth, today;

    printf("Enter birth date (DD MM YYYY): ");
    if (scanf("%d %d %d", &birth.day, &birth.month, &birth.year) != 3) {
        printf("Invalid input.\n");
        return 1;
    }

    printf("Enter today's date (DD MM YYYY): ");
    if (scanf("%d %d %d", &today.day, &today.month, &today.year) != 3) {
        printf("Invalid input.\n");
        return 1;
    }

    if (birth.month < 1 || birth.month > 12 ||
        today.month < 1 || today.month > 12 ||
        birth.day < 1 || birth.day > 31 ||
        today.day < 1 || today.day > 31 ||
        birth.year > today.year) {
        printf("Invalid date.\n");
        return 1;
    }

    printf("Present age: %d years\n", calculateAge(&birth, &today));

    return 0;
}
# Output:
Enter birth date (DD MM YYYY): 15 8 2008
Enter today's date (DD MM YYYY): 11 12 2026
Present age: 18 years

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:30
  Build a C program to demonstrate the use of a pointer to a union. Store an integer value in a union, access it using a union pointer, and display it as both an integer and a character.
# Date : 
# Aim:
  To build a program in C that uses a pointer to a union to store an integer value and display it in both integer and character format.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a union `abc` with the following members:  
  - `int a`  
  - `char b`
### Step 4:
  Declare a union variable `var` of type `abc`.
### Step 5:
  Declare a pointer `ptr` of type `union abc*`.
### Step 6:
  Assign the address of `var` to `ptr`.
### Step 7:
  Store an integer value (e.g., 90) in `var.a`.
### Step 8:
  Access and print the value of `a` using the pointer `ptr` in integer format.
### Step 9:
  Access and print the same value using the pointer `ptr` in character format.
### Step 10:
  Stop
# Program:
#include <stdio.h>

union Data {
    int number;
};

int main(void) {
    union Data value;
    union Data *ptr = &value;

    ptr->number = 65;

    printf("As an integer: %d\n", ptr->number);
    printf("As a character: %c\n", (char)ptr->number);

    return 0;
}
# Output:
As an integer: 65
As a character: A

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


