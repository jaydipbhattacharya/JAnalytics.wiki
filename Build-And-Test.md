****Build****   
Download zip , extract and create an eclipse folder structure as follows  
JAnalytics  
--src   
---- matrices  
---- algos  
---- tests   
---- Task  

****Brief description of source  organization ****    
* Matrices : All the basic matrix classes, subclassed from JMatrixAbstract   
* Task:    
** ThreadableTask : manages invocation of lowest unit tasks for work that can be multithreaded( eg matrix multiplication )   
** Other java classes : defines what lowest level unit task needs to do.  
* algos:  Actual implentation of Solver,BlockChloesky, LUDecomp  

****Tests -- all under tests directory****

1) LUTest : Tests LU decomposition. Since LU decomposition puts result in the same coeff matrix( for saving memory ), in case you need to verify the results of LU decomp, save the original matrix.  

2) SolverTest: Solves AX=B, using LU decomposition & Gaussian Elimination , and tests the solution. 
   
3) InvertTest :  testing matrix inversion  
For lowerDiagonal( and upper diagonal ) more efficient algorithm is used 
For regular square matrix it needs find a solution to an equation  
AX=I  , I being identity matrix. This is done using LU decomposition followed by Gaussian Elimination  

4) BlockCholeskyTest: Recursively breaks up a large correlation matrix , eventually applies cholesky alogorithm to the submatrix which does not need to broken up anymore.  

[[ Home|Home]]


