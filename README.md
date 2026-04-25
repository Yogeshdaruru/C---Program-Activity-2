# C---Program-Activity-2
# C Programming – Control Flow Statements
### Break | Continue | Goto | Return

---

## Q1. Write a C program to traverse a 2D matrix and print the values until a negative number is found. Use break statement.

### Code:
```c
#include <stdio.h>
int main() {
    int matrix[3][3] = {
        {1, 2, 3},
        {4, -5, 6},
        {7, 8, 9}
    };
    int found = 0;
    printf("Traversing 2D matrix (stop at negative):\n");
    for (int i = 0; i < 3 && !found; i++) {
        for (int j = 0; j < 3; j++) {
            if (matrix[i][j] < 0) {
                printf("Negative number %d found at [%d][%d]. Stopping.\n",
                       matrix[i][j], i, j);
                found = 1;
                break;
            }
            printf("matrix[%d][%d] = %d\n", i, j, matrix[i][j]);
        }
    }
    return 0;
}
```

### Output:
```
Traversing 2D matrix (stop at negative):
matrix[0][0] = 1
matrix[0][1] = 2
matrix[0][2] = 3
matrix[1][0] = 4
Negative number -5 found at [1][1]. Stopping.
```

---

## Q2. Write a C program to print the numbers from 1 to 100 but avoid printing multiples of 3 and numbers containing digit 5 (5,15,25,35,..). Use continue in the program.

### Code:
```c
#include <stdio.h>
int containsFive(int n) {
    while (n > 0) {
        if (n % 10 == 5) return 1;
        n /= 10;
    }
    return 0;
}
int main() {
    printf("Numbers from 1 to 100 (skipping multiples of 3 and numbers containing digit 5):\n");
    for (int i = 1; i <= 100; i++) {
        if (i % 3 == 0 || containsFive(i)) continue;
        printf("%d ", i);
    }
    printf("\n");
    return 0;
}
```

### Output:
```
Numbers from 1 to 100 (skipping multiples of 3 and numbers containing digit 5):
1 2 4 7 8 10 11 13 14 16 17 19 20 22 23 26 28 29 31 32 34 37 38
40 41 43 44 46 47 49 61 62 64 67 68 70 71 73 74 76 77 79 80 82
83 86 88 89 91 92 94 97 98 100
```

---

## Q3. Write a C program that performs division of two user inputs and uses goto to handle errors like division by zero or invalid input by redirecting control for re-entry.

### Code:
```c
#include <stdio.h>
#include <stdlib.h>
int main() {
    float a, b, result;
    char line[100];

    input:
    printf("Enter dividend: ");
    if (fgets(line, sizeof(line), stdin) == NULL) goto input;
    a = atof(line);
    if (line[0] == '\n' || (a == 0 && line[0] != '0')) {
        printf("Invalid input! Please enter a valid number.\n");
        goto input;
    }

    divisor:
    printf("Enter divisor: ");
    if (fgets(line, sizeof(line), stdin) == NULL) goto divisor;
    b = atof(line);
    if (line[0] == '\n' || (b == 0 && line[0] != '0')) {
        printf("Invalid input! Please enter a valid number.\n");
        goto divisor;
    }
    if (b == 0) {
        printf("Error: Division by zero! Enter a non-zero divisor.\n");
        goto divisor;
    }

    result = a / b;
    printf("Result: %.2f / %.2f = %.2f\n", a, b, result);
    return 0;
}
```

### Output:
```
Enter dividend: 20
Enter divisor: 0
Error: Division by zero! Enter a non-zero divisor.
Enter divisor: 4
Result: 20.00 / 4.00 = 5.00
```

---

## Q4. Write a C program for a number guessing game where the loop continues for wrong guesses, breaks on a correct guess, and exits the program using `return` if the user enters -1.

### Code:
```c
#include <stdio.h>
int main() {
    int secret = 42, guess;
    printf("Number Guessing Game! (Enter -1 to exit)\n");
    printf("Hint: The number is between 1 and 100\n");
    while (1) {
        printf("Enter your guess: ");
        scanf("%d", &guess);
        if (guess == -1) {
            printf("You chose to exit. Goodbye!\n");
            return 0;
        }
        if (guess == secret) {
            printf("Correct! You guessed the number %d!\n", secret);
            break;
        } else if (guess < secret) {
            printf("Too low! Try again.\n");
        } else {
            printf("Too high! Try again.\n");
        }
    }
    printf("Game over. Thanks for playing!\n");
    return 0;
}
```

### Output:
```
Number Guessing Game! (Enter -1 to exit)
Hint: The number is between 1 and 100
Enter your guess: 10
Too low! Try again.
Enter your guess: 60
Too high! Try again.
Enter your guess: 42
Correct! You guessed the number 42!
Game over. Thanks for playing!
```

---

## Q5. Write a C program that iterates through an array and, within a loop, uses continue to skip negative elements, break when a zero is encountered, and return to exit the program if an element greater than 100 is found, then print the resulting behavior for the array {10, -5, 20, 0, 150, 30}.

### Code:
```c
#include <stdio.h>
int processArray(int arr[], int size) {
    printf("Processing array: {10, -5, 20, 0, 150, 30}\n");
    for (int i = 0; i < size; i++) {
        if (arr[i] < 0) {
            printf("Skipping negative element: %d (continue)\n", arr[i]);
            continue;
        }
        if (arr[i] == 0) {
            printf("Zero encountered at index %d. Stopping loop (break)\n", i);
            break;
        }
        if (arr[i] > 100) {
            printf("Element %d > 100 found. Exiting program (return)\n", arr[i]);
            return 1;
        }
        printf("Processing element: %d\n", arr[i]);
    }
    return 0;
}
int main() {
    int arr[] = {10, -5, 20, 0, 150, 30};
    int size = 6;
    int result = processArray(arr, size);
    if (result == 0)
        printf("Array processing completed normally.\n");
    else
        printf("Program exited due to element > 100.\n");
    return 0;
}
```

### Output:
```
Processing array: {10, -5, 20, 0, 150, 30}
Processing element: 10
Skipping negative element: -5 (continue)
Processing element: 20
Zero encountered at index 3. Stopping loop (break)
Array processing completed normally.
```

---

