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

n = int(input("Enter number of elements: "))
words = []

for i in range(n):
    word = input("Enter element: ")
    words.append(word)

result = [w for w in words if not re.search('e', w)]

print("Filtered list:", result)


```
## Output
<img width="412" height="176" alt="image" src="https://github.com/user-attachments/assets/815984e3-dee4-4e82-b3f6-d6f85f9244cd" />


## Result
Thus, the Python program was executed successfully, and the expected output was obtained.
