[[Pointers]]
[[File Management in C]]

- main()- user defined function

- ek baar return statement use krdi toh voh vaala function finish ho jaata hai i.e kitni bhi return statement likhdo output value me ek hi aata sabse first vaale return ka
- you can include multiple return statements but only one vaue will be returned
- if we remove library printf scanf will become user defined fns
- as they are pre defined fns


- In C we have to write ; after every code
and before writing any code include the following sentences:
![[Pasted image 20240816211942.png]]
- first program
![[Pasted image 20240816214205.png]]
- to take input from user we use scanf funtion
![[Pasted image 20240816221006.png]]
in above code we use
- %d for integer
- %f for float data type
- %c for char 
proceeded by &

- performing various arithmetic operations
- sum ke baad hi print sum ka code dena hoga vrna error hoga
![[Pasted image 20240817161922.png]]
here if we use division operator it will only display quotient and not the remainder ie the fractional part as we have chosen integer data type.
![[Pasted image 20240817162449.png]]
- to display the fractional part
- replace the int data type with float and replace the
- %d with %f
- as the placeholder for float is %f
- now the output is:
![[Pasted image 20240817162923.png]]
- if we want only till 2 decimal places then
- instead of %f write %.2f
- another data type to store real nos. is double
- so instead of float we can also use double

- DIVISION OPERATER GIVES QUOTIENT WHILE MODULUS OPERATOR GIVES REMAINDER(%)
- to print a%b in out put in code we need to put 2% ie:
- MODULUS OPERATOR ONLY WORKS IN INT DATA TYPE
![[Pasted image 20240817164429.png]]
- priority order
- for same priorrity the operator that is left-most is executed first
![[Pasted image 20240817165324.png]]
