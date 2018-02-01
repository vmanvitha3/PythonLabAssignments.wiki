**Source Code Link:**

<a href="https://github.com/vmanvitha3/PythonLabAssignments/tree/master/LabAssignment1/Source">Code Link</a>

**Question 1:**

**Objective:** To verify password entered by the user against the rules  
**Features:** password should follow the below rules
* Not less than 6 characters and not more than 16 characters
* Contain at least one uppercase and one lowercase letter
* Contain at least one number
* Contains at least one special character from the [$@!*] 

**Input/output Screenshots:**
 <img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment1/Documentation/Screenshots/1.JPG">

**Implementation with code snippet:**


* I have used while loop to keep asking the user to enter password till he types a right one.
<img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment1/Documentation/Screenshots/Code_1.JPG">

* I have used if conditions and regular expressions (imported re to use re.search) to search if password meets minimum requirements of having an uppercase, lowercase, numbers and special characters.
 <img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment1/Documentation/Screenshots/Code1_1.JPG">

**References:**

* https://stackoverflow.com/questions/41117733/validation-a-password-python
* https://codereview.stackexchange.com/questions/165187/password-checker-in-python

**Question 2:**

**Objective:** To display middle word, longest word and reverse each word in the sentence and print all words  

**Features:** It has 3 functions. They will complete our objectives

**Input/output Screenshots:**

<img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment1/Documentation/Screenshots/2.JPG">

**Implementation with code snippet:**
* Once the user enters the string, it calls functions to find the longest word and middle word. It also calls a function to reverse each word of the string. In this I have used for loop to read each word in the string and if conditions to check.
 <img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment1/Documentation/Screenshots/Code2_1.JPG">

 <img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment1/Documentation/Screenshots/Code2_3.JPG">
 
* I have used split() method to split the string based on space and join() to ‘ ‘.join words together leaving space in between.
 <img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment1/Documentation/Screenshots/Code2_2.JPG">

**References:**

* https://stackoverflow.com/questions/7382979/debug-find-the-middle-words-in-a-list-of-words 
* https://stackoverflow.com/questions/18078595/how-do-i-reverse-each-word-in-a-string-but-in-the-same-sentence-order?noredirect=1&lq=1
* https://stackoverflow.com/questions/32833575/how-to-find-the-longest-word-in-python

**Question 3:**

**Objective:** To find a triplet from a given list of numbers which will result in zero when triplets are added. 

**Features:** defined a function which finds triplets

**Input/output Screenshots:**

 <img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment1/Documentation/Screenshots/3.JPG">

**Implementation with code snippet:**

* I have defined a function to find triplets and have three loops where the first loop will loop from the first element and goes on and leaves last two elements. The second loop will start from the second element depending on the n first loop and leaves the last element in the list. The last loop will depend on the second loop and ends at the last element. 
 
<img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment1/Documentation/Screenshots/Code3_1.JPG">


* We check if adding numbers from each loop will result in a zero if it does then it is a triplet else it doesn’t have one. It keeps looping for triplets till there are no numbers left.
 <img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment1/Documentation/Screenshots/Code3_2.JPG">

**References:**

* https://www.geeksforgeeks.org/find-triplets-array-whose-sum-equal-zero/


**Question 4:**

**Objective:**  To find students common in both classes and also to print students not common in both classes

**Features:**  We pass both classes students list to function as arguments and find our objective.

**Input/output Screenshots:**
 
 <img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment1/Documentation/Screenshots/4.JPG">
<img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment1/Documentation/Screenshots/4_1.JPG">

**Implementation of code snippet:**

* I have created two files which contain student names from Python and web application class.

* I store names from each file into a different list and call function which finds common students in both classes.

* I used loops and conditions to compare each student with list of students from other class. If student is found in both classes, then added their name to commonList else added to uncommonList and displayed results. 
 <img src="https://github.com/vmanvitha3/PythonLabAssignments/blob/master/LabAssignment1/Documentation/Screenshots/Code4.JPG">

**References:**

* https://stackoverflow.com/questions/29686952/nested-loops-to-determine-students-in-two-classes-both




