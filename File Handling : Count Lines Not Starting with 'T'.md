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
```
count = 0

f = open("story.txt", "r")

for line in f:
    if not line.startswith('T'):
        count = count + 1

f.close()

print("Number of lines:", count)
```
## Output
```
story.txt
The sun was shining brightly.
A boy went to the park.
There were many beautiful flowers.
The birds were singing.
He played with his friends.
They returned home happily.
```
<img width="516" height="37" alt="image" src="https://github.com/user-attachments/assets/bc35109e-c14e-46d3-817b-a5270c91ab35" />

## Result
The program was executed successfully and the number of lines in story.txt that do not start with the alphabet 'T' was displayed.
