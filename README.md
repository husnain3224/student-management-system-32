"""Student Management System - a beginner Python project."""

TOTAL_MARKS = 100


def get_name():
    while True:
        name = input("Enter student name: ").strip()
        if name:
            return name
        print("Name cannot be empty.")


def get_marks():
    while True:
        try:
            marks = float(input(f"Enter marks (0-{TOTAL_MARKS}): "))
        except ValueError:
            print("Please enter a number.")
            continue
        if 0 <= marks <= TOTAL_MARKS:
            return marks
        print(f"Marks must be between 0 and {TOTAL_MARKS}.")


def calculate_percentage(marks):
    return marks / TOTAL_MARKS * 100


def calculate_grade(percentage):
    if percentage >= 80:
        return "A"
    elif percentage >= 70:
        return "B"
    elif percentage >= 60:
        return "C"
    elif percentage >= 50:
        return "D"
    else:
        return "F"


def add_student(students):
    name = get_name()
    marks = get_marks()
    percentage = calculate_percentage(marks)
    students.append({
        "name": name,
        "marks": marks,
        "percentage": percentage,
        "grade": calculate_grade(percentage),
    })


def display_students(students):
    print("\n--- All Student Records ---")
    for number, student in enumerate(students, start=1):
        print(
            f"{number}. Name: {student['name']} | "
            f"Marks: {student['marks']:g} | "
            f"Percentage: {student['percentage']:.2f}% | "
            f"Grade: {student['grade']}"
        )


def main():
    students = []
    while True:
        add_student(students)
        answer = input("Add another student? (yes/no): ").strip().lower()
        while answer not in ("yes", "y", "no", "n"):
            answer = input("Please type yes or no: ").strip().lower()
        if answer in ("no", "n"):
            break
    display_students(students)


if __name__ == "__main__":
    main()
