## Welcome to the JAnalytics wiki!
A multi-threaded API for 
+ Basic Matrix operations
+ LU Decomposition
+ Solving AX=B, by linear decomposition, and the Gaussian Elimination
+ BlockCholesky decomposition of large matrices

One of the goals of the API is to be memory-efficient, and prevent creating extra memory for result objects.
because of which you will find things like
+ LU Decomposition producing L and U halves in the source matrix itself, allocating  no more memory.
+ Transpose is only a view to original matrix
+ Correlation matrix stores only lower half.
+ Unit Matrices of nxn are represented by a vector of n doubles.
+ so on and so forth

LU Decomposition and solving linear equations:
Given AX=B
=> PAX = PB , P being [ Permutation Matrix ] (https://en.wikipedia.org/wiki/Permutation_matrix). Essentially, Permutation Matrix is square matrix where diaginal elements are 1 and rest are zero.

/****
	 * Ax=B PAx=PB LUx=PB Let Ux=Y So, LY=PB Solve for Y
	 * 
	 * 
	 * then Ux=Y Solve for x
	 * 



