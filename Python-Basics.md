Datatypes of Python and difference from Java:<br>


Python DataType | Usage
-- | --
Numbers | Integers
Floating point Numbers | Ex: 0.1
Strings |  
Boolean | True,False


Declaration of Python:<br>

Python Declaration | Usage
-- | --
x=5 | No need to specify int x=5
x=6<br> x=“Changed” | Even i can reassign from Integer to String , its accepted
a == b | It will check for the values are equal 
a is b | It will check whether the address of both the objects are same or not
print(“StrPrint”)<br> print(‘Strprint’) | It allows single quotes & double quotes for string
print(8/3) | Floating Division , 2.666
print(8//3) | Integer Division and gives the floor,<br> Result is 2
print(-8//3) | Integer Division and Result is -3 (because -3 is the floor value and -2 is the ceil value)
print(2 ** 3) | Equivalent to Java's Math.pow(2,3)
if age >=18:<br>&emsp;print("eligible")<br>elif age>21:<br>&emsp;print("Not Eligible")<br>else:<br>&emsp;print("Else") | No brackets are required<br> Indentation is required to know where its used
signal="red"<br> action= "stop" if signal=="red" else "go"<br> print(action) | Providing single line ternary condition,<br>output is stop 
for i in range(1,5):<br>&emsp; print(i) <br> for i in range(1,9,2):<br> &emsp;print(i)<br> for i in range(10,0,-1):<br> &emsp;print(i)| It prints from 1,2,3,4(see here 5 is not included)<br> In second for loop it gets incremented by 2(3rd param)<br> In third for loop it gets decremented by 1
cmd = input("Enter Command:")<br> while cmd != "quit":<br> &emsp;print(cmd)| Getting input from User and run while loop  
or | Java's or symbol 
and | Java's && Symbol 
not | Java's ! Symbol

Functions in Python:<br>

Python Functions | Usage
-- | --
def isEven(num):<br> &emsp; return num%2==0 | Basic Function to return value
def hcf(a,b):<br> &emsp; while a!=0 and b!=0:<br> &emsp;&emsp;&emsp;a=a%b | Combining a and b conditions


DataStructures Mapping between Python and Java:

List DataStructure | Usage 
-- | --
marks= [10,20,30,50,60,”string”] | i)Arrays in python are called Lists <br> ii)Different Datatypes are supported in same list
marks[0] -> Output : 10<br> marks[-1] -> Output:string<br> | 0 -> indexing for list from beginning <br> -1 -> index for list from end <br> It supports Negative Index, where negative index starts from the last element(-1)<br>
marks[1:4] -> Output 20,30,50 | Its called slicing, it output value from 1st index to less than 4th index
print(len(marks)) | It provides the length of the array , like .length() in java
print(max(marks)) | Finds Max of Marks list
print(sum(marks)) | Finds sum of Marks list
[1,2,3]+[4,5] -> Output [1,2,3,4,5] | Concatenates the list
marks= [1,2,3]<br> marks.append(5)<br> print(marks) | Append(Add at the end) of the list,<br> Output -> [1,2,3,5]
marks.insert(0,100) | Insert at specific index<br> Syntax :(index,Value to be inserted)
marks.pop()| Value which is removed at the end <br> output ->5 
marks.remove(value) | First occurence of that value will be removed
marks.pop(index) | Removes at specific index
for v in marks:<br> &emsp; print(v) <br>&emsp;&emsp;(or)<br> for i in range(len(marks)):<br> &emsp; print(marks[i])<br>&emsp;&emsp; (or)<br> for i,v in enumerate(marks):<br> &emsp;&emsp;print(i,v) //prints index & value | Print the Marks
a=[10,20,30]<br> d= list(a)<br> e=a[0:3]| list() - Converting to a list(if its already a list , then also converts to list)<br> [0:3] - Taking elements from index 0 to 3<br>[0:] - It starts from 0 and goes till end<br> [:3] - It starts from 0 and goes till 3 
a=[10,20,30]<br>c=list(a)<br>d=a[:]<br>e=a.copy() | Different types to copy list
a=[10,20,30]<br>b=a | Here b won't have a copy of list , instead b have reference to a's address
mat = [ [10,20,30], [40,50,60]] | 2 dimensional list or nested list <br> mat[0] = [1,2] <br> mat[0][0] = 1
mat * 2 | Duplicates the matrix [ [10,20,30],[40,50,60],[10,20,30],[40,50,60]] <br>not what we expect like each element multiplied by 2 
result = [x**2 for x in range(1,5)]<br> print(result) | {x^2 | x E (1,5)} Its also called List Comprehension
result = [x**2 for x in range(1,10) if x > 5] | V(for all symbol) should be replaced with for loop , |(such that Symbol) should be replaced with if condition
 
Strings:
Python supports single quotes string, double quotes string, three quotes string(Used for preserving space)
String DataStructure | Usage
-- | --
S = “Hello World” <br>print(S[0]) | Output : H<br> It can print specific character
print(S[-1]) | Output : d<br> It prints from last index
print(S[1:4]) | Output : ell <br> Slicing Example
print(s[1:10:2]) | Step Slicing (Step Size can be increased) <br> Output: el ol
print(s[:5]) | Output : Hello (From beginning to less than 5)
s[0]='Y'(Not allowed) | This is not allowed , as its immutable
a="Hello"<br> b=a <br> a="Yello"<br> print(a) // Yello <br> print(b)// Hello | Reason for a & b prints different values bcoz <br> 'a' we have created a new memory point & b points to old memory point
id(a) | Provides the hashed Version of a (kind of address)
a="hello"<br> b=a<br> c=str(a)<br> d=a[:]<br> e="hello" <br> f="hel"+""+"lo" <br> print(a is a)<br> print(b is a)<br> print(c is a)<br> print(d is a)<br> print(e is a)<br> print(f is a) | Different types to create String(Diff is For list it will show different address because its mutable but here its immutable so creating same point)  
print(s.index("e"))  | prints the index at which the element is present
print(s.index("o"))  | Here is 'o' is present twice, but it checks from left side and return the first index
print(s.index("o",5)) | Starting index for searching (5 is the starting index) 
print(s.index("ll")) | Finds index even with 2 characters , Ex: 2
print(s.upper()) <br> print(s.lower()) <br> print(s.title())  | Converts to UpperCase , lowerCase , TitleCase
print(s.startswith("he"))|False
print(web.lower().startswith("https")) | True
email = '''Hi  <br>Hello <br>&emsp;World''' <br> print(email) | Spaces are preserved in this 3 quoted string
length=3<br> s = "Length of this is"+str(length)<br> s = f"Length of this is {length}" | There are 2 ways to represent string and variable together ,<br> 1)str(number) and adding to String <br> 2)f"Str {variable}" <br> 
    