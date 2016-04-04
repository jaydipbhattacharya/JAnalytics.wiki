****Build****   
Download zip , extract and create an eclipse folder structure as follows  
JAnalytics  
--src   
---- matrices  
---- algos  
---- tests   
---- Task  

****Brief description of source  organization ****    
* Matrices : All the basic matrix classes, subclassed from JMatrixAbstract   + a catch-all utility class
* Task:    
** ThreadableTask : manages invocation of lowest unit tasks for work that can be multithreaded( eg matrix multiplication )   
** Other java classes : defines what lowest level unit task needs to do.  
* algos:  Actual implentation of Solver,BlockChloesky, LUDecomp  

****Tests -- all under tests directory****    
make sure to put at least 1024M here : -Xmx1024m -Xms1024m  
1) LUTest : Tests LU decomposition. Since LU decomposition puts result in the same coeff matrix( for saving memory ), in case you need to verify the results of LU decomp, save the original matrix.  After decomposition is done LUDecomp object.getLowerDecomposed() and lu.getUpperDecomposed() gives the decomposed matrices. 

2) SolverTest: Solves AX=B, using LU decomposition & Gaussian Elimination , and tests the solution. This test program is self explanatory.
   
3) InvertTest :  testing matrix inversion  
For lowerDiagonal( and upper diagonal ) more efficient algorithm is used 
For regular square matrix it needs find a solution to an equation  
AX=I  , I being identity matrix. This is done using LU decomposition followed by Gaussian Elimination  

4) BlockCholeskyTest: Recursively breaks up a large correlation matrix , eventually applies cholesky alogorithm to the submatrix which does not need to broken up anymore.  BlcokCholesky() is invoked with an integer  size parameter. After recursive partitioning, if size < this size, then actual cholesky is invoked, other partitining continues. Howeever, regular cholesky works for pretty large matrices. I have tested in my prehistoric 8GB machine, 10000 X 10000 matrix decomposed in about 500 seconds. If you go higher up ,consider using blockcholesky. You can force blockcholesky to use regular cholesky by passing this size parameter same as matrix size.

[[ Home|Home]]


