pointers are variables that store address of another variable

#### syntax of pointer variables 
int a=10;
![[Pasted image 20240825091438.png]]
p=&a ---> stores address of a and points towards a
print p gives address of a
print ![[Pasted image 20240825112906.png]]
gives value assigned to a
![[Pasted image 20240825113040.png]]
this will change value of a from 10 to 12
![[Pasted image 20240825113130.png]]
pointer arithmeitc
![[Pasted image 20240825115547.png]]


### pointer types,voids, arithmetic

![[Pasted image 20240825141106.png]]
output:
![[Pasted image 20240825141804.png]]
now for-
![[Pasted image 20240825141833.png]]
output-
![[Pasted image 20240825141855.png]]
here value becomes one. this is because
1025 in binary-00000000 00000000 00000100 00000001
               byte4         byte 3         byte 2       byte 1
               
since p0 is a char pointer(size only 1 byte )when we typecast the right-most byte(00000001) is stored in p0
and it will only look at one byte(rightmost) to output the value 
hence value output=1

Now, p0+1 will take us to byte 2 and value output will be 4 (decimal conversion of the binary byte 00000100)

#### void pointers
![[Pasted image 20240825144210.png]]
since void pointers are not mapped to any data type, they cannot be dereferenced and we cannot perform arithmetic operations on them.

### call by reference
 tut5
 ![[Pasted image 20240825225118.png]]
 ![[Pasted image 20240825225125.png]]

![[Pasted image 20240825230217.png]]

### pointers and arrays






