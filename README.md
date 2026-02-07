# EIGENVALUES-AND-EIGENVECTORS
## Name: Roshini A
## Register number: 212224230233
## Aim:
To write a python program to find the Eigenvalues and Eigen Vectors
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step1 :
Read the given square matrix.
### Step 2: 
Import the NumPy library and store the matrix in array form.
### Step 3:
Using np.linalg.eig(), obtain the eigenvalues and eigenvectors of the given matrix.
### Step 4: 
Display the eigenvalues and the corresponding eigenvectors.

## Program:
```
import numpy as np

A = np.array([[-2,2,-3],
              [2, 1,-6],
              [-1,-2,0]])
              
values, vectors = np.linalg.eig(A)

print("Eigen values are", values, "and Eigen Vectors are", vectors)
```

## Output:
<img width="1351" height="165" alt="image" src="https://github.com/user-attachments/assets/4ba412e6-0b97-4679-8c06-b9371f6b7f51" />

## Result:
Thus the Eigenvalue and Eigenvector is successfully solved using python program
