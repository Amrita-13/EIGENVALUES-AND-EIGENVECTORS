# EIGENVALUES-AND-EIGENVECTORS
## Aim:
To write a python program to find the Eigenvalues and Eigen Vectors
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:

**Step 1:** Import the `numpy` module using `import numpy as np` to use its built-in functions for calculation.

**Step 2:** Prepare the matrix from the given values row by row and assign it to `np.array()`, since the matrix must be square for eigenvalues to exist.

**Step 3:** Apply the `np.linalg.eig()` function on the matrix, which returns two results — the first is the array of eigenvalues and the second is the array whose columns are the corresponding eigenvectors.

**Step 4:** Print the eigenvalues and eigenvectors, then end the program.

## Program:
```
import os
os.environ["OPENBLAS_NUM_THREADS"] = "1"

import numpy as np

a = np.array([[4, 2], [2, 4]])

values, vectors = np.linalg.eig(a)

print('Eigen values are {} and Eigen Vectors are {}'.format(values, vectors))
```

## Output:
<img width="1397" height="868" alt="image" src="https://github.com/user-attachments/assets/cbb110b7-1482-4dc5-bc28-028bd820a3e1" />

## Result:
Thus the Eigenvalue and Eigenvector is successfully solved using python program
