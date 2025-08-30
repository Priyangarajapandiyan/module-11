# module-11

## EXP NO:21 C PROGRAM TO CREATE A FUNCTION TO FIND THE GREATEST NUMBER Aim: To write a C program to create a function to find the greatest number

## Algorithm:

Include the necessary header #include <stdio.h>.
Use a series of if and else if statements to compare the values and return the maximum among them.
Declare variables n1, n2, n3, n4, and greater to store user input and the result.
Use scanf to take four integers as input.
Call the max_of_four function with the input integers and store the result in the greater variable
Program: 

#include <stdio.h>

// Function to find the greatest number among four
int max_of_four(int a, int b, int c, int d) {
    int max = a;
    if (b > max)
        max = b;
    if (c > max)
        max = c;
    if (d > max)
        max = d;
    return max;
}

int main() {
    int n1, n2, n3, n4, greater;

    // Input
    printf("Enter four integers: ");
    scanf("%d %d %d %d", &n1, &n2, &n3, &n4);

    // Function call
    greater = max_of_four(n1, n2, n3, n4);

    // Output
    printf("The greatest number is: %d\n", greater);

    return 0;
}


## Output: 

<img width="1421" height="702" alt="image" src="https://github.com/user-attachments/assets/8ce134d2-49dc-4653-a6fd-ac2cda573f77" />


## Result: Thus, the program that create a function to find the greatest number is verified successfully.

## EXP NO:22 C PROGRAM TO PRINT THE MAXIMUM VALUES FOR THE AND, OR AND XOR COMPARISONS Aim: To write a C program to print the maximum values for the AND, OR and XOR comparisons

## Algorithm:

Define a function calculate_the_max that takes two integers n and k as parameters.
Declare variables a, o, and x to store the maximum values for AND, OR, and XOR operations, respectively.
Use nested loops to iterate through pairs of integers (i, j) from 1 to n.
Within the loops, check conditions for AND, OR, and XOR operations and update the corresponding maximum values (a, o, x).
Declare variables n and k to store user input.
Use scanf to take two integers as input.
Call the calculate_the_max function with input values.
Program:

#include <stdio.h>

// Function to calculate maximum values
void calculate_the_max(int n, int k) {
    int a = 0, o = 0, x = 0;

    for (int i = 1; i <= n; i++) {
        for (int j = i + 1; j <= n; j++) {
            int and_val = i & j;
            int or_val  = i | j;
            int xor_val = i ^ j;

            if (and_val < k && and_val > a)
                a = and_val;

            if (or_val < k && or_val > o)
                o = or_val;

            if (xor_val < k && xor_val > x)
                x = xor_val;
        }
    }

    printf("Maximum AND value: %d\n", a);
    printf("Maximum OR value : %d\n", o);
    printf("Maximum XOR value: %d\n", x);
}

int main() {
    int n, k;

    // Input
    printf("Enter values of n and k: ");
    scanf("%d %d", &n, &k);

    // Function call
    calculate_the_max(n, k);

    return 0;
}


## Output:


<img width="1567" height="699" alt="image" src="https://github.com/user-attachments/assets/ef61d488-cfa9-4bcf-a69a-148a94d4da73" />


## Result: Thus, the program to print the maximum values for the AND, OR and XOR comparisons is verified successfully.

## EXP NO:23 C PROGRAM TO WRITE THE LOGIC FOR THE REQUESTS Aim: To write a C program to write the logic for the requests

## Algorithm:

Declare variables noshel and noque to store the number of shelves and the number of queries, respectively.
Use scanf to take two integers as input for the number of shelves and queries.
Declare a 2D array shelarr to represent shelves and books, and an array nobookarr to store the number of books on each shelf.
Declare variables k and c to keep track of the book index and the total number of books.
Use a for loop to iterate over the queries.
## Program: 

#include <stdio.h>

int main() {
    int noshel, noque;
    scanf("%d %d", &noshel, &noque);

    // 2D array for books (max 1000 per shelf assumed)
    int shelarr[noshel][1000];
    int nobookarr[noshel];

    // Initialize number of books on each shelf to 0
    for (int i = 0; i < noshel; i++) {
        nobookarr[i] = 0;
    }

    for (int q = 0; q < noque; q++) {
        int type;
        scanf("%d", &type);

        if (type == 1) {
            // Add book with given pages to shelf
            int x, pages;
            scanf("%d %d", &x, &pages);

            int idx = nobookarr[x];         // current book count
            shelarr[x][idx] = pages;        // insert book
            nobookarr[x]++;                 // increment count
        } 
        else if (type == 2) {
            // Print number of pages in y-th book on x-th shelf
            int x, y;
            scanf("%d %d", &x, &y);
            printf("%d\n", shelarr[x][y]);
        } 
        else if (type == 3) {
            // Print number of books on x-th shelf
            int x;
            scanf("%d", &x);
            printf("%d\n", nobookarr[x]);
        }
    }

    return 0;
}


## Output: 

<img width="1567" height="699" alt="image" src="https://github.com/user-attachments/assets/16682e5b-ab5f-49f7-a71b-ee7e5bd8007a" />


## Result: Thus, the program to write the logic for the requests is verified successfully.

## EXP NO:24 C PROGRAM PRINT THE SUM OF THE INTEGERS IN THE ARRAY. Aim: To write a C program print the sum of the integers in the array.

## Algorithm:

Declare a variable n to store the number of integers.
Use scanf to take an integer n as input.
Declare an array a of size n to store the integers.
Declare a variable sum and initialize it to zero.
Use a for loop to iterate n times:
Use scanf to input each integer and add it to the sum.
Print the final sum using printf.
Program:


#include <stdio.h>

int main() {
    int n, i, sum = 0;

    // Input number of elements
    printf("Enter the number of integers: ");
    scanf("%d", &n);

    int a[n];  // Array of size n

    // Input elements and calculate sum
    printf("Enter %d integers:\n", n);
    for (i = 0; i < n; i++) {
        scanf("%d", &a[i]);
        sum += a[i];
    }

    // Print result
    printf("Sum of the integers = %d\n", sum);

    return 0;
}

## Output:

<img width="1799" height="714" alt="image" src="https://github.com/user-attachments/assets/8af7e9c3-2ab4-4572-bab4-84b377589282" />


## Result: Thus, the program prints the sum of the integers in the array is verified successfully.

## EXP NO 25: C PROGRAM TO COUNT THE NUMBER OF WORDS IN A SENTENCE

## Aim:

To write a C program that counts the number of words in a given sentence.

## Algorithm:

Input the sentence: Take a sentence from the user.
Initialize a counter variable: This will keep track of the number of words.
Process each character of the sentence: o Iterate through the sentence, checking each character. o If a character is not a space, it may belong to a word. If it's the first non-space character after a space or at the start, increment the word count.
Handle spaces and punctuation: Skip over spaces, punctuation marks, and consider each word as a sequence of characters separated by spaces.
Display the result: After processing the sentence, output the total word count.
Program: 

#include <stdio.h>
#include <string.h>
#include <ctype.h>

int main() {
    char str[1000];
    int i, count = 0;
    int inWord = 0;  // Flag to track if we are inside a word

    // Input
    printf("Enter a sentence: ");
    fgets(str, sizeof(str), stdin);

    // Traverse the string
    for (i = 0; str[i] != '\0'; i++) {
        if (!isspace(str[i]) && !ispunct(str[i])) {
            if (inWord == 0) {   // start of a new word
                count++;
                inWord = 1;
            }
        } else {
            inWord = 0;  // encountered space/punctuation, end of word
        }
    }

    // Output result
    printf("Number of words in the sentence: %d\n", count);

    return 0;
}


## Output:

<img width="1897" height="695" alt="image" src="https://github.com/user-attachments/assets/41748d0f-5625-469b-a14e-4df455b40f35" />


## Result:

Thus, the program that counts the number of words in a given sentence is verified successfully.
