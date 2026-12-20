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
```
d = {'b': 'mango', 'a': 'apple', 'c': 'banana'}

# Sort by keys
key_sort = dict(sorted(d.items()))

# Sort by values
value_sort = dict(sorted(d.items(), key=lambda item: item[1]))

print("Original dictionary:", d)
print("Sorted by keys:", key_sort)
print("Sorted by values:", value_sort)
```
## Sample Output
<img width="912" height="90" alt="image" src="https://github.com/user-attachments/assets/2de48bbd-9a7b-461a-9c09-84dfe37a82e1" />

## Result
The program was executed successfully and the dictionary sorted alphabetically by keys and values was displayed.
