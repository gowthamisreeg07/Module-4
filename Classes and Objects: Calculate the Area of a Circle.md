# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program
import math

class cse:
    def mech(self, r):
        area = math.pi * r * r
        print("Area of circle:", round(area, 2))

r = float(input("Enter radius of the circle: "))
obj = cse()
obj.mech(r)

## Output
<img width="1035" height="570" alt="image" src="https://github.com/user-attachments/assets/cb1527ec-42e4-4c6b-8c03-ccae2d50bdb6" />

## Result
The Output is Executed Successfully.
