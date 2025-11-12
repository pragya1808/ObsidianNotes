#### Dynamic memory location
allocated using new operator
memory freed using delete operator

### noskipws
In C++, `noskipws` is an **input manipulator** provided in the `<iomanip>` or `<iostream>` library. It stands for "no skip whitespace" and is used to instruct the input stream (`cin`) **not to skip whitespace characters** like spaces, tabs (`\t`), and newlines (`\n`) when reading input.

![[Pasted image 20241214153056.png]]
![[Pasted image 20241214155032.png]]

`str.resize(n)`
used to resize a string to size n;



![[Pasted image 20240817224158.png]]
- ctrl+fwd slash to turn an line into a comment or vice versa
- c++ has 5 variable types int,float,char,boolean,(t/f)double(stores all real nos.)
- local and global variable can have same name in C++

## data types in c++
   - built in(int/float/char/double/boolean)
   -  user defined(structure/union/enum)
   - derived(array/functions/pointers)
##### built in data types

- in built in character data types we can only input one character for each variable or else unexpected output
![[Pasted image 20240819133348.png]]
local variable takes precedence over global variable
![[Pasted image 20240901075745.png]]
output 678 explanation link-https://www.youtube.com/watch?v=JrnQ-915czY&list=PLu0W_9lII9agpFUAlPFe_VNSlXW5uE0YL&index=4

## header files
there are 2 types of header files 
- system header files- built in
- user driven header files
![[Pasted image 20240821222322.png]]
google c++ standard library headers to get header files list
## operators
- arithmetic
- comparison
- logical
cin>> extraction operator to take input from user
endl and \n - to output new line
:: (scope resolution)- tells the global variable
&& - and
|| - or
!= - not
a++
a--
++a
--a and many more
read tut6 file for more notes on this
## variables
float double and long double literals
a no. like 34.4 is by default considered double
to turn it into float write 34.4f or 34.4F

### read tut 7 and 8 file for full notes
reference variables
once we make a reference variable, all the changes done in reference variable will also be done in the original variable
![[Pasted image 20240822102028.png]]
if we do not want a variable to update it's value use
###### const keyword

## Manipulators
endl- for new line
###### cout<<a<<endl;
- setw: under iomanip 
- used to introduce space before printing variable
![[Pasted image 20240822104244.png]]

## operator precendence
*, /,% on same level operated from L->R if given in same code
+,- pess precedence than abpouve but both on the same level

![[Pasted image 20240822104442.png]]
17. comma left to right

##  basic control structures
sequence
selection
loop
![[Pasted image 20240822114158.png]]

#### if else ladder statements(sequence selection)
![[Pasted image 20240822121246.png]]
if elseif and else should be in same line/margin
- two methods to implement sequence structure-
- if else if else ladder
- or switch() break case statement

### loops in c++
- for
- while
- do while
- // syntax for for loop
//for(initialisation;condition;upsdation)
![[Pasted image 20240822130402.png]]
- while loop
syntax while(condition):{
c++ statements;
}
![[Pasted image 20240822130328.png]]
do while loop
syntax:
do
{
c++ statements;
}while(condition)
![[Pasted image 20240822131424.png]]
### difference between while and do while

in while agar while(false) condition dedi toh loop nhi chalega
in do-while agar while(false) condition di toh loop ek baar chalega fir nhi chalega.

### break and continue
jha pr break hoga vha loop se bahar nikal jaenge
![[Pasted image 20240824140436.png]]
agar cout se phle break daala toh 2 print nhi hoga kunki phle hi loop se nikal jaega

- continue- me 2 ko skip krdega aur baaki sab print ho jaega. ie jo voh particular iteration selected h usse rok do baaki sab chala do

## pointers in c++
& ---> address of operator
*
dereference operator

for more notes refer c_notes

## arrays in c++

marks[1,2,3,4] -> array
* address of first block of array sirf name likhne se display ho jaata hai; no need to use & like in pointers
![[Pasted image 20240831125024.png]]

### structure
codewharry tut 14

### union
similar to structure but ye storage kam leta h 
explained in tut 14

### functions
ek code ko parts me break krk alg alg kaam krvana
![[Pasted image 20240831125350.png]]


* FORMAL PARAMETERS- jo hamne function me banae hote hai e.g. a,b
* ACTUAL PARAMETERS-values jo function ko pass krai jaati hai e.g num1,num2
* VOID FUNCTION- na kuch leta h na kuch deta h

### REFERENCE VARIABLE
&y=x
a y ki value bhi x ki value jitni ho jaegi
aur jo change y me krenge voh x me bhi hoga

#### inline functions
we cannot make big codes into inline functions as it will take too much space
only make small codes into inline functions
* saves compile time
* should not be used with static variables

#### default arguments
* jab ham koi fn banake usme koi defaut value set krte h 
* fir agar ham main fn me koi value provide nhi krenge toh function uss default value se run hoga
* default arguments should always me on EXTREME RIGHT otherwise error aa jaata h

###### const character
const char lagane se variable code me kbahi bhi change nhi kr skte

#### recursion
this approach is used to print factorial and fibonacci
tut18
* function used for fibonacci sequence is fib
* function used for factorial sequence is factorial

### Inline functions
|**Aspect**|**Normal Function**|**Inline Function**|
|---|---|---|
|**Definition**|A function where the compiler generates a separate function call at runtime.|A function where the compiler replaces the function call with its actual code (if possible).|
|**Function Call Overhead**|Requires overhead for function call (e.g., storing registers, jumping to function code, returning to the caller).|No function call overhead because the code is expanded inline.|
|**Use of `inline` Keyword**|Does not use the `inline` keyword.|Declared using the `inline` keyword.|
|**Complexity**|Suitable for both simple and complex functions.|Best suited for small and simple functions.|
|**Performance**|May result in slightly slower execution due to the function call overhead.|Can improve performance for small functions by eliminating the function call.|
|**Code Size**|Code size remains small as the function is defined once and called when needed.|Code size may increase due to code duplication (known as code bloat).|
|**Recursion**|Normal functions can be recursive.|Inline functions generally cannot be recursive, as it can lead to infinite expansion.|
|**Compiler Discretion**|Always implemented as a separate function call.|The compiler may ignore the `inline` request if the function is too complex or unsuitable for inlining.|
|**Debugging**|Debugging is easier because the function call stack is preserved.|Debugging can be harder as inline expansion removes the function call stack.|
|**Example**|`cpp void print() { cout << "Hello"; }`|`cpp inline void print() { cout << "Hello"; }`|

---

### Example to Illustrate the Difference:

#### **Normal Function**

![[Pasted image 20241224155103.png]]
`

- **Behavior**: The program jumps to the `add` function's memory location, performs the addition, and returns back to `main()`.

---

#### **Inline Function**

![[Pasted image 20241224155118.png]]

- **Behavior**: The `add(5, 10)` call is replaced directly with `5 + 10` in the program, eliminating the function call overhead.

###### When to Use:

- Use **normal functions** for large or complex code, recursion, or rarely called functions.
- Use **inline functions** for small, frequently called functions, such as getters, setters, or simple calculations.


![[Pasted image 20241224155331.png]]
