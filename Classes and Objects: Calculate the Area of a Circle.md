<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3f5da3fd-309e-4f13-99bf-1c9f9f8a9d07" /># Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program
```
import math

class cse:
    def mech(self, r):
        return math.pi * r ** 2

r = float(input("Enter the radius: "))
obj = cse()
print("Area of the circle:", obj.mech(r))
```


## Output
<img width="1920" height="1080" alt="Screenshot 2026-12-11 202717" src="https://github.com/user-attachments/assets/49a68ee0-8bac-4d6b-90d0-2053b551c276" />

## Result
Thus, the code is executed successfully.
