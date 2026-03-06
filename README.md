# 0305-nested-list-python
#Given the names and grades for each student in a class of  students, store them in a nested list and print the name(s) of any student(s) having the second lowest grade.
try to find the seconds one using list
Loop (for loop)
A loop repeats actions multiple times.
Syntax:
for i in range(3):
    print("Hello", i)
    1️⃣ for Loop
A for loop repeats code multiple times.
Example:
for i in range(3):
    print("Hello")
Output:
Hello
Hello
Hello
Meaning:
range(3) → run 3 times
i changes each loop: 0, 1, 2
If we do not need the variable, we use _.
for _ in range(3):
    print("Hello")
_ means:
👉 the loop number is not important
2️⃣ range()
range(n) means:
repeat n times
Example:
range(5)
Runs:
0 1 2 3 4
So:
for _ in range(5):
means:
repeat 5 times
3️⃣ input() inside a loop
Example:
for _ in range(int(input())):
    name = input()
    score = float(input())
Step-by-step:
1️⃣ First input → number of students
5
2️⃣ Loop runs 5 times
Each loop asks:
name
score
Example input:
Harry
37.21
Berry
37.21
Tina
37.2
Akriti
41
Harsh
39
4️⃣ Creating an Empty List
Before storing data, we create an empty list.
students = []
Why?
Because we need a container to store data later.
Think like:
students = empty box
5️⃣ append() (adding data)
We add items using append().
students.append([name, score])
Example result:
students =
[
['Harry', 37.21],
['Berry', 37.21],
['Tina', 37.2]
]
Each item is a list inside a list.
6️⃣ Nested List
A nested list = list inside another list.
Example:
students = [
    ['Harry', 37.21],
    ['Berry', 37.21],
    ['Tina', 37.2]
]
Structure:
students
   │
   ├── ['Harry', 37.21]
   ├── ['Berry', 37.21]
   └── ['Tina', 37.2]
7️⃣ List Comprehension
You also learned this:
grades = [score for name, score in students]
This means:
Take every score from students
and create a new list
Result:
grades = [37.21, 37.21, 37.2]
