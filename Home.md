Welcome to the R_vs_Python wiki!
In this page you can find the equivalent code syntax between R and Python. For people who already know one of this program can easily code the other one.

|                      R Programming                        |              PYTHON Programming                           |
| --------------------------------------------------------- | --------------------------------------------------------- |
|  **Case sensitivity:**                                    |                                                           |
|     R is case sensitive                                   |  Python is also case sensitive                            |
|  **Package library:**                                                                                                 |
|  .libPaths() - to get the list of libs containing R pkg   | import sys                                                |
|  .libPaths(.libPaths(), "<new-lib>")                      | print (sys.path)  # to get the list of modules            |
|   to add newlib for pkg                                   | sys.path.append('/home/user/python-libs') # to add new lib 
||for python modules |

import sys
- to add new-lib for package

**Keywords:**
R: Most of the keywords are in lowercase except TRUE, FALSE, NA etc
Python: All the keyword are in lowercase except True, False and None and they must be written as it is. The list of all the keywords are given below.

**Multi Line Code:**
R: Don't need a explicit mention for multi line statement, R automatically finds 
Python: we can make a statement extend over multiple lines with the line continuation character (\) at the end

**Code block and Indentation:**
R: use curly braces {} is mandatory t define a block of code and indentation is optional for readability
Python: indentation is essential to identify the code block 

**Docstring:** To a short description of the function
R: TBFilled
Python: Define a function and also add a short description of using 3 double quotes between the freeform text
Find the function description using using functionname dot __doc__
example: 
def double(num):
    """Function to double the value"""
    return 2*num
print(double.__doc__)
Function to double the value

**multiple assignment:**
R: multiple assignment in a single statement is not allowed
Python: allowed. the following is valid 
a,b,c = 1, 2.5, "test" 

**Boolean values:**
R: TRUE, FALSE means 1 and 0 respectively 
Python: True, False means 1 and 0 respectively 

**Special literals:**
R: NULL
Python: None

**Object types:**
R: scalar, vector, matrix, dataframe, list
Python: scalar, tuple, list, dictionary, set
examples:
numbers = (1, 2, 3) #tuple
fruits = ["apple", "mango", "orange"] #list
alphabets = {'a':'apple', 'b':'ball', 'c':'cat'} #dictionary
vowels = {'a', 'e', 'i' , 'o', 'u'} #set

**Check object type and Compare functions:**
R: class(a), is.integer(), is.character() etc
Python: type(a), isinstance(a, int), isinstance(a, str) etc

**Index:**
R: Array index value starts from One 
example:
num = c(1,2,3,4,5,6,7,8,9)  # note values are combined using c() 
> print(num[0])
numeric(0)                  # array index cannot be zero
> print(num[1])             
[1] 1                       # fetching the first array item
> print(num[1:4])       
[1] 1 2 3 4                 # fetching the first array item
> print(num[0:2])
[1] 1 2
> print(num[5:])            # end value is a must unlike python
Error: unexpected ']' in "print(num[5:]"
> print(num[6:0])          
[1] 6 5 4 3 2 1             # prints in reverse order

Python: Array index value start from Zero
example:
num = (1,2,3,4,5,6,7,8,9)  # There is no function invoked like in R
print(num[0])
print(num[1])
print(num[1:4])
print(num[0:2])
print(num[5:])
print(num[6:0])
ouput:
1
2
(2, 3, 4)
(1, 2)
(6, 7, 8, 9)
()

**Strings:**
R: enclosed within single or double quotes
python: enclosed within single or double . triple quotes for multi line


**Looping Statements:**
R: FoorLoop
for(i in 1:10){
 print(i)
}
Python: ForLoop
for i in range(