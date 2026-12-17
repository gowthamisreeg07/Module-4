# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
d = {'banana': 'yellow', 'apple': 'red', 'grape': 'purple', 'kiwi': 'green'}

by_keys = dict(sorted(d.items()))
by_values = dict(sorted(d.items(), key=lambda item: item[1]))

print("Original dictionary:", d)
print("Sorted by keys:", by_keys)
print("Sorted by values:", by_values)

## Sample Output
<img width="1052" height="561" alt="image" src="https://github.com/user-attachments/assets/7303fe45-c443-4189-b83c-1d1e3b1e988e" />

## Result
The Output is Executed Successfully.
