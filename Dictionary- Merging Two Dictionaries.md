## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```
def merge(dict1, dict2):
    result = {**dict1, **dict2}
    return result

dict1 = {'a': 10, 'b': 20}
dict2 = {'c': 30, 'd': 40}

print("Merged dictionary:", merge(dict1, dict2))
```
## Output
<img width="777" height="32" alt="image" src="https://github.com/user-attachments/assets/880ea130-52b3-4c50-be12-95dbbffe32c3" />

## Result
The program was executed successfully and the merged dictionary containing key-value pairs from both dictionaries was displayed.
