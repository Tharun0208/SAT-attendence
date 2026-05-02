# SAT-attendence
## 1. Write a c program to print all prime numbers between two limits.

```
#include <stdio.h>

int main() {
    int start, end, i, j, isPrime;

    printf("Enter the starting limit: ");
    scanf("%d", &start);

    printf("Enter the ending limit: ");
    scanf("%d", &end);

    printf("Prime numbers between %d and %d are:\n", start, end);

    for(i = start; i <= end; i++) {
        if(i <= 1)
            continue; 

        isPrime = 1; 

        for(j = 2; j <= i / 2; j++) {
            if(i % j == 0) {
                isPrime = 0;  
                break;
            }
        }

        if(isPrime == 1)
            printf("%d ", i);
    }

    return 0;
}
```
## output
<img width="629" height="363" alt="image" src="https://github.com/user-attachments/assets/ef516580-ff13-41eb-b010-c704b327bbfc" />

## 2. Write a c program to count the number of digits in a number.
```
#include <stdio.h>

int main() {
    int num, count = 0;

    printf("Enter a number: ");
    scanf("%d", &num);

  
    if(num == 0) {
        count = 1;
    } else {
     
        if(num < 0)
            num = -num;

        while(num > 0) {
            num = num / 10;  
            count++;
        }
    }

    printf("Number of digits = %d", count);

    return 0;
}
```
## output
<img width="558" height="314" alt="image" src="https://github.com/user-attachments/assets/e3b44ea1-b61e-4b3c-ae1e-23eaf1a26a0c" />

## 3. Write a c program to print the alphabet S in n x n matrix.
```
#include <stdio.h>

int main() {
    int n, i, j;

    printf("Enter the value of n: ");
    scanf("%d", &n);

    for(i = 0; i < n; i++) {
        for(j = 0; j < n; j++) {

     
            if(i == 0 || i == n/2 || i == n-1 || 
               (j == 0 && i < n/2) || 
               (j == n-1 && i > n/2)) {
                printf("* ");
            } else {
                printf("  ");
            }
        }
        printf("\n");
    }

    return 0;
}
```
## output
<img width="761" height="365" alt="image" src="https://github.com/user-attachments/assets/c4a2b7ee-6546-45d5-b1c5-ad801c005952" />

## 4. Write a c program to print the pyramid pattern.

    *

  ***

 *****

*******
```
#include <stdio.h>

int main() {
    int n, i, j;

    printf("Enter number of rows: ");
    scanf("%d", &n);

    for(i = 1; i <= n; i++) {


        for(j = 1; j <= n - i; j++) {
            printf(" ");
        }

      
        for(j = 1; j <= (2 * i - 1); j++) {
            printf("*");
        }

        printf("\n");
    }

    return 0;
}
```
## output
<img width="782" height="351" alt="image" src="https://github.com/user-attachments/assets/107a7c22-87f9-479a-9252-f35ace86b3e6" />

## 5. Write a c program to find GCD of two numbers using loop.
```
#include <stdio.h>

int main() {
    int a, b, i, gcd;

    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);

   
    if(a < 0) a = -a;
    if(b < 0) b = -b;


    for(i = 1; i <= a && i <= b; i++) {
        if(a % i == 0 && b % i == 0) {
            gcd = i;
        }
    }

    printf("GCD = %d", gcd);

    return 0;
}
```
## output
<img width="732" height="380" alt="image" src="https://github.com/user-attachments/assets/a88297eb-c933-458f-85c6-8f2ee845b6bd" />






