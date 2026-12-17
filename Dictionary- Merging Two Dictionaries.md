## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
dict1 = {'a': 10, 'b': 20}
dict2 = {'c': 30, 'd': 40}

def merge():
    merged = {**dict1, **dict2}
    return merged

print("Merged dictionary:", merge())

## Output
<img width="1045" height="476" alt="image" src="https://github.com/user-attachments/assets/8f8760ce-eaed-4e77-b5de-49d60060f45a" />

## Result
The Output is Executed Successfully.
