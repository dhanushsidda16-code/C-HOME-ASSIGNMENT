# C-HOME-ASSIGNMENT
# SIDDA DHANUSH
# 212224243006
# String Functions in C

## 1. Program to Count the Number of Vowels Using a Separate Function

### Program
```c
#include <stdio.h>

int countVowels(char str[])
{
    int i = 0, count = 0;

    while (str[i] != '\0')
    {
        char ch = str[i];

        if (ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u' ||
            ch == 'A' || ch == 'E' || ch == 'I' || ch == 'O' || ch == 'U')
        {
            count++;
        }

        i++;
    }

    return count;
}

int main()
{
    char str[100];

    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);

    printf("Number of vowels = %d", countVowels(str));

    return 0;
}
```

### Output
```text
Enter a string: Saveetha Engineering College
Number of vowels = 12
```

---

# 2. Program to Reverse a String Without Using strrev()

## Program
```c
#include <stdio.h>

void reverseString(char str[])
{
    int length = 0, i;
    char temp;

    while (str[length] != '\0')
    {
        length++;
    }

    length--;

    for (i = 0; i < length; i++, length--)
    {
        temp = str[i];
        str[i] = str[length];
        str[length] = temp;
    }
}

int main()
{
    char str[100];

    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);

    int len = 0;
    while (str[len] != '\0')
    {
        len++;
    }

    if (str[len - 1] == '\n')
    {
        str[len - 1] = '\0';
    }

    reverseString(str);

    printf("Reversed string = %s", str);

    return 0;
}
```

### Output
```text
Enter a string: Programming
Reversed string = gnimmargorP
```

---

# 3. Program to Check Whether a String is Palindrome or Not

## Program
```c
#include <stdio.h>

int isPalindrome(char str[])
{
    int start = 0, end = 0;

    while (str[end] != '\0')
    {
        end++;
    }

    end--;

    while (start < end)
    {
        if (str[start] != str[end])
        {
            return 0;
        }

        start++;
        end--;
    }

    return 1;
}

int main()
{
    char str[100];

    printf("Enter a string: ");
    scanf("%s", str);

    if (isPalindrome(str))
    {
        printf("The string is a palindrome");
    }
    else
    {
        printf("The string is not a palindrome");
    }

    return 0;
}
```

### Output
```text
Enter a string: madam
The string is a palindrome
```

---

# 4. Program to Calculate the Length of a String Manually

## Program
```c
#include <stdio.h>

int stringLength(char str[])
{
    int length = 0;

    while (str[length] != '\0')
    {
        length++;
    }

    return length;
}

int main()
{
    char str[100];

    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);

    int len = stringLength(str);

    if (str[len - 1] == '\n')
    {
        len--;
    }

    printf("Length of the string = %d", len);

    return 0;
}
```

### Output
```text
Enter a string: Computer Science
Length of the string = 16
```

---

# 5. Program to Count the Number of Words in a Sentence

## Program
```c
#include <stdio.h>

int countWords(char str[])
{
    int i = 0, words = 0;

    while (str[i] != '\0')
    {
        if ((i == 0 && str[i] != ' ') ||
            (str[i] != ' ' && str[i - 1] == ' '))
        {
            words++;
        }

        i++;
    }

    return words;
}

int main()
{
    char str[200];

    printf("Enter a sentence: ");
    fgets(str, sizeof(str), stdin);

    printf("Number of words = %d", countWords(str));

    return 0;
}
```

### Output
```text
Enter a sentence: C programming is easy to learn
Number of words = 6
```

---

# GitHub Submission Instructions

1. Create a new repository in :contentReference[oaicite:0]{index=0}  
2. Create a file named `README.md`  
3. Copy and paste all the above content into the file  
4. Commit and push the repository  
5. Open the README file in GitHub and print/save it as PDF using browser print option  
6. Upload the generated PDF for submission  
7. Submit both:
   - GitHub Repository Link
   - PDF File
