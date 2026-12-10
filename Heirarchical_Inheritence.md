# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
```
class Details:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def getName(self):
        return self.name

    def getAge(self):
        return self.age

class Employee(Details):
    def __init__(self, name, age, employee_id, department):
        super().__init__(name, age)
        self.employee_id = employee_id
        self.department = department

    def getEmployeeDetails(self):
        return f"Name: {self.getName()}, Age: {self.getAge()}, ID: {self.employee_id}, Dept: {self.department}"

class Patient(Details):
    def __init__(self, name, age, patient_id, disease):
        super().__init__(name, age)
        self.patient_id = patient_id
        self.disease = disease

    def getPatientDetails(self):
        return f"Name: {self.getName()}, Age: {self.getAge()}, ID: {self.patient_id}, Disease: {self.disease}"

emp = Employee(
    input("Employee Name: "),
    int(input("Employee Age: ")),
    input("Employee ID: "),
    input("Department: "),
)
pat = Patient(
    input("Patient Name: "),
    int(input("Patient Age: ")),
    input("Patient ID: "),
    input("Disease: "),
)

print("Employee ->", emp.getEmployeeDetails())
print("Patient ->", pat.getPatientDetails())

```
## Sample Output
<img width="625" height="257" alt="Screenshot 2026-12-10 205755" src="https://github.com/user-attachments/assets/30d92ac2-5995-4342-a2e5-ce5f5c3bc5cd" />

### Result
Thus, the Python program to demonstrate hierarchical inheritance using Employee and Patient classes was successfully executed, and the details were displayed successfully.
