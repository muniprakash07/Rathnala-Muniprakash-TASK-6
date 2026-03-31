

# Task 1: Encapsulation (User Class)

class User:
    def __init__(self):
        self.__user_name = None
        self.__pwd = None

    def set_user(self, user_name, pwd):
        self.__user_name = user_name
        self.__pwd = pwd

    def get_user(self):
        return self.__user_name

    def register(self):
        print("registering")

    def login(self):
        print("logining")

# --- Execution ---
user = User()
user.set_user("john", "secure123")
user.register()
user.login()







# Task 2: Inheritance (User → Student, Faculty)


# Parent Class

class User:
    def register(self):
        print(" registered...")
    
    def login(self):
        print(" login ")

# Child Class 1

class Student(User):
    def student_greet(self):
        print("Hello Student")

# Child Class 2

class Faculty(User):
    def faculty_greet(self):
        print("Hello Faculty")

# Multilevel Inheritance:

class TempFaculty(Faculty):
    def tempFaculty_greet(self):
        print("Hello Temp Faculty")

# EXECUTION

print("--- Student Object ---")
s1 = Student()
s1.register()       
s1.student_greet()  

print(" TempFaculty Object ")
tf1 = TempFaculty()
tf1.register()       
tf1.faculty_greet()  
tf1.tempFaculty_greet() 


print("\n--- Parent Attempting to Access Child Method ---")
u1 = User()
u1.login()

print("Parent cannot access student_greet() because it is specific to Student.")





 # Task 3: Method Overriding

class user :
    def register(self):
        print("register")

    def login(self):
        print("logining")    

# Parent Class

class User:
    def greet(self):
        print("Welcome User")

# Child Class 1

class Student(User):
    def greet(self):
        print("Welcome Student")

# Child Class 2

class Faculty(User):
    def greet(self):
        print("Welcome Faculty")

#  Execution

student = Student()

student.greet() 

faculty = Faculty()

faculty.greet()  





# Task 4: Method Chaining


class user :
    def register (self):
        print("registered")
        return self

    def login (self):
        print("logined")
        return self

    def greet (self):
        print ("enjoy everyone")


# execution 

user1 =user()            

user1.login()

user1 .greet()

user1.register ()





# Task 5: Combined Task (Real-Time)


# 1. Encapsulation:

class User:
    users_count = 0 

    def __init__(self, user_name, pwd):
        self.user_name = user_name  
        self.__pwd = pwd           
        User.users_count += 1

    def register(self):
        print( "registering")
        return self

    def login(self):
        print("logining")
        return self

    def greet(self):
        print("Hello from User")
        return self

# 2. Inheritance: student and faculty inherit from User

 # 3. Method Overriding

class Student(User):
    def greet(self):
        print("Hi student")
        return self

 # 3. Method Overriding

class Faculty(User):
    def greet(self):
        print("Hi teacher")
        return self

# 4. Method Chaining:
class user :
    def register(self):
        print("registered")

    def login(self):
        print("logining")

    def greet(self):
        print ("enjoy everyone")        

# execution

print("users list")

s1 = Student("Alice", "123")

f1 = Faculty("Bob", "456")

s1.register().login().greet()

f1.register().login().greet()

print(f"Total Users: {User.users_count}")
