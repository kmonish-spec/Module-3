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
<img width="671" height="357" alt="image" src="https://github.com/user-attachments/assets/b0f9c951-b66b-4d39-90de-afd73701eef8" />

## Output
<img width="682" height="210" alt="image" src="https://github.com/user-attachments/assets/e18b88dc-b843-49be-8f1c-3ca223d20cad" />


## Result
The Python program successfully filters and prints all words from items that do not contain the lowercase letter 'e' (['goal', 'sit']) using re.search().
