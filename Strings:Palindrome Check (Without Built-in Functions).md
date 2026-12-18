# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program

s = "google"
rev = s[::-1]

if s == rev:
    print(s, "is a palindrome")
else:
    print(s, "is not a palindrome")

## Output
<img width="1362" height="396" alt="image" src="https://github.com/user-attachments/assets/510bbc3d-ae96-4117-8cf0-d5d79f00e0b8" />

## Result
The program executed successfully and produced the required output.
