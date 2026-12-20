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
<img width="648" height="470" alt="image" src="https://github.com/user-attachments/assets/4e99d375-7c7b-450a-93db-001ef1816a7e" />

## Output
<img width="935" height="228" alt="image" src="https://github.com/user-attachments/assets/7a033ebc-e8d1-4d9a-9249-07960e4acf1b" />

## Result
Hence the program and output is obtained
