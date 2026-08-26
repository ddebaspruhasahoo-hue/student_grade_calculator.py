# student_grade_calculator.py
: "A simple Python program to calculate student total marks, percentage, and grade."
# Student Grade Calculator Program in Python

def calculate_grade(marks):
    if marks >= 90:
        return 'A+'
    elif marks >= 80:
        return 'A'
    elif marks >= 70:
        return 'B'
    elif marks >= 60:
        return 'C'
    elif marks >= 50:
        return 'D'
    else:
        return 'F (Fail)'

def main():
    print("--- Student Grade Calculator ---")
    student_name = input("Enter Student Name: ")
    
    # Taking marks for 3 subjects
    sub1 = float(input("Enter marks for Subject 1: "))
    sub2 = float(input("Enter marks for Subject 2: "))
    sub3 = float(input("Enter marks for Subject 3: "))
    
    total = sub1 + sub2 + sub3
    percentage = total / 3
    
    print("\n--------------------------------")
    print(f"Student Name : {student_name}")
    print(f"Total Marks  : {total}/300")
    print(f"Percentage   : {percentage:.2f}%")
    print(f"Grade        : {calculate_grade(percentage)}")
    print("--------------------------------")

if __name__ == "__main__":
    main()
