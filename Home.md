## Welcome to the JAnalytics wiki!
A multi-threaded API for 
+ Basic Matrix operations
+ LU Decomposition
+ Solving AX=B, by LU decomposition, and the Gaussian Elimination, see below
+ BlockCholesky : cholesky decomposition of large matrices  

****Why yet another matrix math library ?  ****
* This is more of a learning to tool to understand basic concepts
* all math docs ( even simple ones ) tend to be awfully littered with math symbolisms and jargons
* hardly any easy to understand implementation online 

One of the goals of the API is to be memory-efficient, and prevent creating extra memory for result objects.
because of which you will find things like
+ LU Decomposition producing L and U halves in the source matrix itself, allocating  no more memory.
+ Transpose is only a view to original matrix
+ Correlation matrix stores only lower half.
+ Unit Matrices of nxn are represented by a vector of n doubles.
+ Lower diagonal/Upperdiaginal uses a triangle as storage.
+ recursive decomposition of blockchloesky does not create new matrices, it disssects into the original matrix recursively
+ so on

**LU Decomposition and solving linear equations:**  
Given AX=B
=> PAX = PB , P being [ Permutation Matrix ] (https://en.wikipedia.org/wiki/Permutation_matrix).  
             Essentially, Permutation Matrix is square matrix where diaginal elements are 1 and rest are zero.
=> LUX = PB, where PA is decomposed into L( Lower)  and U( Upper ) halves    
Let UX=Y,so solve for Y first    
=> LY=PB    
=> Y=INV(L)PB, INV being inverse of L.    
solve UX=Y  
X = INV(U)Y 

**BlockCholesky decomposition**   
Cholesky decomposition will decompose a singular correlation matrix into symmetric lower and upper halves
This is a pre-requisite steps for simulating correlated random numbers. However, for large matrices, this tends to be extremely memory and compute intensive, therefore a divide and conquer algorithm is sought after as follows.
 
BlockCholesky algorithm works as follows:
Partition the original correlation matrix A as follows, make sure A11 is a square Matrix 
 
A11 |A12               
A21 | A22          

Lower decomposition L can be written as below, L11 , L22 being lower diagonal matrix themselves , and L12=0  
L=      
L11| L12              
L21| L22 

Therefore upper decomposition TR(L) is(  ie transpose of the above lower diagonal matrix L ),  
TR(L) =           
TR(L11) | TR(L21)               
TR(L12) | TR(L22)   

A=L\*TR(L), therefore  ,      
L11\*TR(L11) + 0\*0 = A11    
=> L11 = Blockcholesky( A11 ) , by definition   
  
L11\*TR(L21) + 0\*TR(L22) = A12   
=> L21 = TR(A12\*INV(L11) )   
    
L21\*TR(L21) + L22\*TR(L22) = A22   
=> L22\*TR(L22) = A22 - L21\*TR(L21)   
So, L22 is by definition BlockCholesky( A22 - L21\*TR(L21) )  
There lies the divide and conquer and the recursive blockchloesky.
At some point when dimension of the matrix on which you invoke blockcholesky is manageable size,  
then you invoke real cholesky there, and the recursion terminates  
[[ Build And Test|Build And Test]]