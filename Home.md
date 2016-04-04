## Welcome to the JAnalytics wiki!
**** A multi-threaded API for ****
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

[[ Functional Details|Functional Details]]   
[[ Build And Test|Build And Test]]   
[[ Forthcoming|Forthcoming]]