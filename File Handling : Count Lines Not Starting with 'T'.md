# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
file = open("story.txt", "r")
count = 0
for line in file:
    if not line.startswith('T'):
        count = count + 1
file.close()
print("Number of lines not starting with 'T':", count)

## Output
<img width="1051" height="487" alt="image" src="https://github.com/user-attachments/assets/6919cbf9-30c6-43f5-9462-e5b18e73e1d9" />

## Result
The Output is Executed Successfully.
