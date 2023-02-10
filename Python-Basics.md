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

**Functions in Python:**<br>

Python Functions | Usage
-- | --
def isEven(num):<br> &emsp; return num%2==0 | Basic Function to return value
def hcf(a,b):<br> &emsp; while a!=0 and b!=0:<br> &emsp;&emsp;&emsp;a=a%b | Combining a and b conditions
double = lambda x: 2*x | This is the way of creating function in 1 line , where x is input parameter and 2*x is the output return value

**DataStructures Mapping between Python and Java:**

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
 
**Strings DataStructure:**<br>
&emsp;&emsp;&emsp;&emsp;Python supports single quotes string, double quotes string, three quotes string(Used for preserving space)<br>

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
sentence="hello how are you"<br> words = sentence.split()<br> len(words) | provides the number of words in a sentence

**Tuple DataStructure:**

&emsp;&emsp;&emsp;&emsp;Default DataStructure when a comma seperated value is Tuple datastructure

Tuple DataStructure | Usage
-- | --
t1= (1,2,3,4)<br> print(t1)<br> print(t1[0]) | It’s similar to list, the only difference is tuples are immutable <br> All other options are allowed
t1=0//Not allowed | Not allowed as its immutable
(1,2)*3 => (1,2,1,2,1,2) | This is similar to list
tuple([3,4,5])<br> Output is (3,4,5) | Constructor for converting list to tuple, Similar to str(),list()
(10) // Not Allowed <br> print((10)) | When only 1 element is present in a tuple , python won’t consider as a tuple , bcoz Ex: (3*2)=>(6), this is just a calculation value and not a tuple , so it confuses between calculation & tuple
(100,) | Inorder to consider a tuple with a single value , we use this(just to avoid the previous line problem)
t1 = (100,200,300)<br> t2=t1<br>print(t2) | Output -> (100,200,300)
a,b,c = t1<br> print(a) | Output -> 100, this is called as unpacked<br>Tuple is unpacked into 3 variables
def foo():<br> &emsp;return 100,200,300 <br> t3=foo()<br> print(t3)<br> | Output -> (100,200,300) 
t4= 4,5,6<br> print(t4) | Output -> (4,5,6), Default tuple is provided

**Dictionary DataStructure:**<br>
 &emsp;&emsp;&emsp;&emsp;Its similar to Hashmap 

Dictionary DataStructure | Usage
-- | --
d={<br>"Anne":"12345",<br> "Bill": 3242<br>}<br> print(d) | Output-> {"Anne":"12345", "Bill": 3242}     
d["Anne"]| Output -> 12345
d["Don"]=67890 <br> print(d) | Adding a new Value to the dictionary <br> Output-> {"Anne":"12345", "Bill": 3242 , "Don":67890}
d.pop(key) | Deleting element by key only is possible
d = dict(a=1,b=2,c=3) | constructor for creating a dictionary is dict()
d3 = dict([('Anne',123),('Bill',345)])| Dict created from a list of Tuples 
d3.keys() | Provides List of keys
d3.values() | Provides List of values

**Sets DataStructure:** <br>
  &emsp;&emsp;&emsp;&emsp;Its unordered and doesn't allow duplicates<br>
Sets DataStructure | Usage
-- | --
s1={} | This is a set 
s1={1,2,3,4,5,2,3} | Only Unique values are permitted , duplicates are ignored
s1.add(7) | Adding an element to the set (in a unordered way)
s1.remove(2) | Removing the specified element
s1[0]//Not allowed | Indexing is not allowed
s1[0]=3//Not allowed | Assignment is not allowed as indexing itself not possible
len(s1)  | provides length
sum(s1)  | provides sum
max(s1)  | provides max
set(list) | constructor creation for a set
s1={1,2,3}<br> s2={3,4}<br> print(s1,s2) | Output-> {1,2}{3,4}
s1.union(s2) | Output -> {1,2,3,4}
s1.intersection(s2) | Output -> set() // An Empty set is returned, also it won't return {} because this is common between dict & set
type() | Returns the type of a specific attribute
s1.difference(s2) | Output->{1,2} , because 3 is common between both , that is subtracted and the remaining elements of s1 is returned
s1.symmetric_difference(s2) | Output->{1,2,4} , here only common element is removed from both the sets and union is performed




