# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program

```
import re

l = input("Enter list elements: ").split()

result = [i for i in l if not re.search('e', i)]

print("Filtered list:", result)

```
## Output
<img width="297" height="52" alt="image" src="https://github.com/user-attachments/assets/6b5839d5-a648-4b0d-8d5e-079c260cfe40" />


## Result
Thus, the Python program was executed successfully, and the expected output was obtained.
