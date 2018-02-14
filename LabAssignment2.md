                                             # Assignment 2 Report

<p>SourceCode: <a href="https://github.com/vmanvitha3/PythonLabAssignments/tree/master/LabAssignment2/Source">Click Here</a></p>

## Q1:

**Objectives:**

Returns a tuple containing book names given range of books prices

**Features:**

Use of dictionary and how to retrieve values based on range 

**Implementation with input/output code snippets:**
* Create a dictionary containing book names and their values
* Create an empty list 
* Loop through dictionary to find keys whose value matches given range
* Add such keys to the empty list
* Print Result as shown in screenshot
 
**Output Screenshot:**
 

<img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment2/Documentation/Q1_Output.JPG">


**Configuration:**

Installed Python 3.6 in PyCharm

**Limitations:**

* Dictionary used in this program is hardcoded, so we have to change the code to change input on which the code works

**References:**

* https://stackoverflow.com/questions/10498132/how-to-filter-dictionary-keys-based-on-its-corresponding-values


## Q2:

**Objectives:**

Create a list containing contacts and let user choose how to display/edit contact

**Features:**

Used lot of methods and list of dictionaries to store contacts

**Implementation with input/output code snippets:**

* Create a contact list using list of dictionaries
* Let user choose how to display/edit contact
* If user chooses to display contact by Name
* If user chooses to display contact by Number
* If user chooses to edit contact by Name 
* If user chooses to edit contact by Number		 
* If user chooses to edit contact by Email 
* If chosen any other invalid options
 
**Output Screenshot:**
  

<img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment2/Documentation/Q2_Output1.JPG">


<img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment2/Documentation/Q2_Output2.JPG">


<img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment2/Documentation/Q2_Output3.JPG">


<img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment2/Documentation/Q2_Output4.JPG">


<img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment2/Documentation/Q2_Output5.JPG">


<img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment2/Documentation/Q2_ExitChoiceOutput.JPG">



**Configuration:**

Installed Python 3.6 in PyCharm

**Limitations:**

* This code is limited to editing/displaying existing contacts. Its functionality cannot create a new contact. It can be easily added but not given as a requirement.

**References:**

* http://www.pythonforbeginners.com/dictionary/dictionary-manipulation-in-python
* https://stackoverflow.com/questions/4291236/edit-the-values-in-a-list-of-dictionaries


## Q3:


**Objectives:**

Create Library Management System

**Features:**

* Created 5 classes and a main class.
* Used default constructor in all classes i.e.,__init__
* Used inheritance and multiple inheritance
* Used super class to call constructor of Base Class
* Used self and also data member/class attribute
* Admin can add new text book to shelf where as student can borrow books by requesting books

**Implementation with input/output code snippets:**

* Created 5 classes as below
* * Books: Which store information in the form of dictionary (title,availability) and (title,prices)
* * Person: which store information about student or admin like first and last name, id and validate their credentials when they sign in
* * Library, AdminHandler: Both classes inherits functionality of checkOut class and initializes values of Person(student/admin based on type) and adds items to cart(if student), adds new books to shelf(if admin).
* * checkout: adds details to person record and if student adds requested books to cart and prints items in cart along with total amount to pay for the books. It inherits functionality of Books and Person.
 
* In main function i.e., in startRequest file, 
* * we create an instance of AdminHandler classs and pass it values of Admin,credentials and type.
* * Then call currentStatus() method to display books list and their availability count
* * It calls addItemToShelf() method to add new item to books list
* * Again call currentStatus() method to display new addition of text book

**Output Screenshot: **
  

<img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment2/Documentation/Output1.JPG">



* In main function i.e., in startRequest file, 
* * we create a second object which is an instance of Library class and pass it values of student details, credentials, requested book name and type.
 
* * Then call currentStatus() method to display books list and their availability count
 
* * It calls checkAvailability() method to check for book availability and decrement it by 1 if available
 
* * Again call currentStatus() method to display new addition of text book
* * And using getTotalPrice() method display items in cart and also price to pay for items
 
**Output Screenshot: **
 

<img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment2/Documentation/Output2.JPG">
 

**Configuration:**

Installed Python 3.6 in PyCharm

**Limitations:**

* Used hardcoded dictionary key value pairs for (books_title, availability_number) and also for (books_title, prices)
* When an instance of admin adds a new book to the available list and updates the list, the change happens only for that particular object.(this can be seen in output screenshots where admin added new book “sql” but student cannot see it)
* This we can overcome by saving books and their values in a file and update file every time we add a book or remove a book
* Implementation is limited to adding one book(by admin) or requesting one book(by student) which can be extended to multiple additions using loops. This is a basic program.

**References:**

* https://codereview.stackexchange.com/questions/49124/airline-hotel-reservation-system-in-python-follow-up
* http://www.teachyourselfpython.com/challenges.php?a=01_Solve_and_Learn&t=6-Advanced_Classes_OOP_Programming&s=03-Library_Management_System
 

## Q4:

**Objectives:**

To find most frequent value in the vector created by user using numpy

**Features:**

Used numpy methods to create Vector list and to find frequency

**Implementation with input/output code snippets:**

* Import numpy package
* Create a vector list of size 15 and values ranging between 0 to 20 (inclusive)
* Apply argmax() on output of bincount() by passing vector to bincount().
* argmax() method is used to return index of maximum value present in the array/vector list.
* bincount() method is used to return arrays containing frequency count of numbers e.g., for 0 value frequency of 0 value is written at index 0 in an array, similary for all values present in the range.
 
**Output Screenshot: **

 

<img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment2/Documentation/Q4_Output.JPG">


**Configuration:**

Installed Python 3.6 in PyCharm and imported numpy package to use N-Dimensional arrays

**Limitations:**

If maximum count is same for multiple indices after applying bincount(), argmax() choses the first index which has maximum value and ignores the rest


**References:**
* https://www.w3resource.com/python-exercises/numpy/python-numpy-random-exercise-13.php
* https://stackoverflow.com/questions/6252280/find-the-most-frequent-number-in-a-numpy-vector
* https://stackoverflow.com/questions/28961246/numpy-bincount-and-numpy-argmax-function-pseudocodes
