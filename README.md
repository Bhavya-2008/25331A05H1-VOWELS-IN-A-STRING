# 25331A05H1-VOWELS-IN-A-STRING
#include <stdio.h>
#include <string.h>
#include <ctype.h>
int main() {
    char str[100];
    int count = 0;
    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin); // Using fgets to include spaces
    for (int i = 0; str[i] != '\0'; i++) {
        // Convert character to lowercase to simplify the check
        char c = tolower(str[i]);
        if (c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u') {
            count++;
        }
    }
    printf("Total number of vowels: %d\n", count);
    return 0;
}
