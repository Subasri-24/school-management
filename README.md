# school-management
Using with inheritance and abstraction of oops concepts. Developed a system to manage students, teachers, classes, and exams using object-oriented programming principles, improving data organization and accessibility.
from abc import ABC, abstractmethod
class Person(ABC):
    def __init__(self, name, id):
        self.name = name
        self.id = id
    def display_details(self):
        pass
class Student(Person):
    def __init__(self, name, id, grade):
        super().__init__(name, id)
        self.grade = grade

    def display_details(self):
        print(f"Student Name: {self.name}, ID: {self.id}, Grade: {self.grade}")
class Teacher(Person):
    def __init__(self, name, id, subject):
        super().__init__(name, id)
        self.subject = subject

    def display_details(self):
        print(f"Teacher Name: {self.name}, ID: {self.id}, Subject: {self.subject}")

class Classroom:
    def __init__(self, class_name):
        self.class_name = class_name
        self.students = []
        self.teacher = None

    def assign_teacher(self, teacher):
        self.teacher = teacher

    def add_student(self, student):
        self.students.append(student)

    def show_class_details(self):
        print(f"Class: {self.class_name}")
        if self.teacher:
            print("Teacher:")
            self.teacher.display_details()
        else:
            print("No teacher assigned.")
        print("Students:")
        for student in self.students:
            student.display_details()
class Exam:
    def __init__(self, subject, date, class_name):
        self.subject = subject
        self.date = date
        self.class_name = class_name

    def display_exam_details(self):
        print(f"Exam for Class: {self.class_name} | Subject: {self.subject} | Date: {self.date}")

t1 = Teacher("Mrs.madhu", 201, "pyhton")
s1 = Student("suba", 101, "A")
s2 = Student("sneha", 102, "B")
class_10A = Classroom("10A")
class_10A.assign_teacher(t1)
class_10A.add_student(s1)
class_10A.add_student(s2)
class_10A.show_class_details()
exam1 = Exam("python", "10-08-2025", "Full stack development")
exam1.display_exam_details()
#oops
#inheritance
#abstraction
