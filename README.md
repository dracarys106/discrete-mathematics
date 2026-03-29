## PRACTICAL QUESTIONS
### Q1.
```
Create a class SET. Create member functions to perform the following SET operations:
a. is member: check whether an element belongs to the set or not and return
value as true/false.
b. powerset: list all the elements of the power set of a set.
c. subset: check whether one set is a subset of the other or not.
d. union and intersection of two Sets.
e. complement: assume universal set as per the input elements from the user.
f. set difference and symmetric difference between two sets.
g. cartesian product of sets.
Write a menu driven program to perform the above functions on an instance of the SET
class. 
```
### ANSWER 1.
```python
# Class representing a SET
class SET:
    def __init__(self):
        # List to store elements of set
        self.s = []

    # Function to take input
    def input_set(self):
        n = int(input("Enter number of elements: "))
        print("Enter elements:")

        for _ in range(n):
            x = int(input())

            # Avoid duplicates (important property of set)
            if x not in self.s:
                self.s.append(x)

    # Function to display set
    def display(self):
        print("{", end=" ")
        for x in self.s:
            print(x, end=" ")
        print("}")

    # a) Check membership
    def is_member(self, x):
        # Returns True if element is present, else False
        return x in self.s

    # b) Power Set
    def power_set(self):
        n = len(self.s)
        print("Power Set:")

        # Total subsets = 2^n
        for i in range(1 << n):
            print("{", end=" ")
            for j in range(n):
                # Check if j-th bit is set
                if i & (1 << j):
                    print(self.s[j], end=" ")
            print("}")

    # c) Check subset (B ⊆ A)
    def is_subset(self, B):
        # Check every element of B is in A
        for x in B.s:
            if x not in self.s:
                return False
        return True

    # d) Union
    def union(self, B):
        result = SET()
        result.s = self.s.copy()

        # Add elements from B if not already present
        for x in B.s:
            if x not in result.s:
                result.s.append(x)

        return result

    # d) Intersection
    def intersection(self, B):
        result = SET()

        # Add only common elements
        for x in self.s:
            if x in B.s:
                result.s.append(x)

        return result

    # e) Complement (U - A)
    def complement(self, universal):
        result = SET()

        # Elements in universal but not in current set
        for x in universal.s:
            if x not in self.s:
                result.s.append(x)

        return result

    # f) Difference (A - B)
    def difference(self, B):
        result = SET()

        # Elements in A but not in B
        for x in self.s:
            if x not in B.s:
                result.s.append(x)

        return result

    # f) Symmetric Difference
    def symmetric_difference(self, B):
        result = SET()

        # A - B
        for x in self.s:
            if x not in B.s:
                result.s.append(x)

        # B - A
        for x in B.s:
            if x not in self.s:
                result.s.append(x)

        return result

    # g) Cartesian Product
    def cartesian_product(self, B):
        print("Cartesian Product:")

        # Pair each element of A with each element of B
        for x in self.s:
            for y in B.s:
                print(f"({x},{y})", end=" ")
        print()


# ----------- MAIN PROGRAM (MENU DRIVEN) -----------

A = SET()
B = SET()
U = SET()

print("Enter Set A:")
A.input_set()

print("Enter Set B:")
B.input_set()

print("Enter Universal Set:")
U.input_set()

while True:
    print("\n--- MENU ---")
    print("1. Check Membership")
    print("2. Power Set")
    print("3. Subset Check (B ⊆ A)")
    print("4. Union")
    print("5. Intersection")
    print("6. Complement of A")
    print("7. Difference (A - B)")
    print("8. Symmetric Difference")
    print("9. Cartesian Product")
    print("10. Exit")

    choice = int(input("Enter choice: "))

    if choice == 1:
        x = int(input("Enter element: "))
        if A.is_member(x):
            print("Element is present in Set A")
        else:
            print("Element is NOT present")

    elif choice == 2:
        A.power_set()

    elif choice == 3:
        if A.is_subset(B):
            print("B is subset of A")
        else:
            print("B is NOT subset of A")

    elif choice == 4:
        A.union(B).display()

    elif choice == 5:
        A.intersection(B).display()

    elif choice == 6:
        A.complement(U).display()

    elif choice == 7:
        A.difference(B).display()

    elif choice == 8:
        A.symmetric_difference(B).display()

    elif choice == 9:
        A.cartesian_product(B)

    elif choice == 10:
        print("Exiting...")
        break

    else:
        print("Invalid choice!")
```
```
INPUT
Enter Set A:
3
1 2 3

Enter Set B:
2
2 4

Enter Universal Set:
5
1 2 3 4 5

OUTPUT
Membership
Enter element: 2
Element is present in Set A

Power Set
{ }
{ 1 }
{ 2 }
{ 1 2 }
{ 3 }
{ 1 3 }
{ 2 3 }
{ 1 2 3 }

Subset
B is NOT subset of A

Union
{ 1 2 3 4 }

Intersection
{ 2 }

Complement (A)
{ 4 5 }

Difference (A - B)
{ 1 3 }

Symmetric Difference
{ 1 3 4 }

Cartesian Product
(1,2) (1,4) (2,2) (2,4) (3,2) (3,4)
```
### Q2.
```
Create a class RELATION, use Matrix notation to represent a relation. Include member
functions to check if the relation is Reflexive, Symmetric, Anti-symmetric, Transitive. Using
these functions check whether the given relation is: Equivalence or Partial Order relation or
None
```
### ANSWER 2.
```python
# Class representing a RELATION using matrix notation
class RELATION:
    def __init__(self):
        self.n = 0           # number of elements
        self.matrix = []     # adjacency matrix

    # Function to take input of relation matrix
    def input_relation(self):
        self.n = int(input("Enter number of elements: "))
        print("Enter the relation matrix (0/1):")

        for i in range(self.n):
            row = list(map(int, input().split()))
            self.matrix.append(row)

    # Display matrix (for clarity)
    def display(self):
        print("Relation Matrix:")
        for row in self.matrix:
            print(row)

    # 1) Check Reflexive
    def is_reflexive(self):
        # All diagonal elements must be 1
        for i in range(self.n):
            if self.matrix[i][i] != 1:
                return False
        return True

    # 2) Check Symmetric
    def is_symmetric(self):
        # matrix[i][j] == matrix[j][i]
        for i in range(self.n):
            for j in range(self.n):
                if self.matrix[i][j] != self.matrix[j][i]:
                    return False
        return True

    # 3) Check Anti-Symmetric
    def is_antisymmetric(self):
        # If (i,j) and (j,i) both exist, then i must equal j
        for i in range(self.n):
            for j in range(self.n):
                if i != j and self.matrix[i][j] == 1 and self.matrix[j][i] == 1:
                    return False
        return True

    # 4) Check Transitive
    def is_transitive(self):
        # If (i,j) and (j,k) exist, then (i,k) must exist
        for i in range(self.n):
            for j in range(self.n):
                if self.matrix[i][j] == 1:
                    for k in range(self.n):
                        if self.matrix[j][k] == 1 and self.matrix[i][k] != 1:
                            return False
        return True

    # Final classification
    def check_relation_type(self):
        reflexive = self.is_reflexive()
        symmetric = self.is_symmetric()
        antisymmetric = self.is_antisymmetric()
        transitive = self.is_transitive()

        print("\n--- Properties ---")
        print("Reflexive:", reflexive)
        print("Symmetric:", symmetric)
        print("Anti-Symmetric:", antisymmetric)
        print("Transitive:", transitive)

        print("\n--- Relation Type ---")

        # Equivalence Relation: Reflexive + Symmetric + Transitive
        if reflexive and symmetric and transitive:
            print("It is an Equivalence Relation")

        # Partial Order: Reflexive + Anti-symmetric + Transitive
        elif reflexive and antisymmetric and transitive:
            print("It is a Partial Order Relation")

        else:
            print("It is neither Equivalence nor Partial Order")


# -------- MAIN PROGRAM --------

R = RELATION()

R.input_relation()
R.display()

R.check_relation_type()
```
```
INPUT
Enter number of elements: 3

Enter matrix:
1 1 0
1 1 0
0 0 1

OUTPUT
Reflexive: True
Symmetric: True
Anti-Symmetric: False
Transitive: True

It is an Equivalence Relation
```
### Q3.
```
Write a Program that generates all the permutations of a given set of digits, with or without
repetition.
```
### ANSWER 3.
```python
# Program to generate permutations of digits
# Covers both:
# 1) Without repetition
# 2) With repetition

from itertools import permutations, product

# Function: permutations WITHOUT repetition
def perm_without_repetition(digits):
    print("\nPermutations WITHOUT repetition:")

    # permutations() generates all arrangements without repeating elements
    perms = permutations(digits)

    for p in perms:
        print(p)


# Function: permutations WITH repetition
def perm_with_repetition(digits, length):
    print("\nPermutations WITH repetition:")

    # product() with repeat generates permutations with repetition allowed
    perms = product(digits, repeat=length)

    for p in perms:
        print(p)


# -------- MAIN PROGRAM --------

# Input digits
digits = list(map(int, input("Enter digits (space-separated): ").split()))

while True:
    print("\n--- MENU ---")
    print("1. Permutations WITHOUT repetition")
    print("2. Permutations WITH repetition")
    print("3. Exit")

    choice = int(input("Enter choice: "))

    if choice == 1:
        # Length = total digits (standard permutation)
        perm_without_repetition(digits)

    elif choice == 2:
        length = int(input("Enter length of permutation: "))
        perm_with_repetition(digits, length)

    elif choice == 3:
        print("Exiting...")
        break

    else:
        print("Invalid choice!")
```
```
INPUT
Enter digits:
1 2 3

OUTPUT
Without Repetition
(1, 2, 3)
(1, 3, 2)
(2, 1, 3)
(2, 3, 1)
(3, 1, 2)
(3, 2, 1)

With Repetition (length = 2)
(1, 1)
(1, 2)
(1, 3)
(2, 1)
(2, 2)
(2, 3)
(3, 1)
(3, 2)
(3, 3)
```
### Q4.
```
For any number n, write a program to list all the solutions of the equation x1 + x2 + x3 + ...+
xn = C, where C is a constant (C<=10) and x1, x2, x3,...,xn are nonnegative integers, using
brute force strategy
```
### ANSWER 4.
```python
# Program to find all non-negative integer solutions of:
# x1 + x2 + ... + xn = C
# using brute force (recursive approach)

def find_solutions(n, C, current_solution, index):
    # Base case: if we have assigned all n variables
    if index == n:
        # Check if sum becomes exactly 0
        if C == 0:
            print(current_solution)
        return

    # Try all possible values from 0 to C for current variable
    for i in range(C + 1):
        current_solution[index] = i  # assign value

        # Recursively solve for remaining variables
        find_solutions(n, C - i, current_solution, index + 1)


# -------- MAIN PROGRAM --------

n = int(input("Enter value of n: "))
C = int(input("Enter value of C (<=10): "))

# Initialize list to store current solution
current_solution = [0] * n

print("\nAll possible solutions:")
find_solutions(n, C, current_solution, 0)
```
```
INPUT
n = 3
C = 2

OUTPUT
[0, 0, 2]
[0, 1, 1]
[0, 2, 0]
[1, 0, 1]
[1, 1, 0]
[2, 0, 0]
```
### Q5.
```
 Write a Program to evaluate a polynomial function. (For example store f(x) = 4n2 + 2n + 9
in an array and for a given value of n, say n = 5, compute the value of f(n)).
```
### ANSWER 5.
```python
# Program to evaluate a polynomial using an array
# Example: f(n) = 4n^2 + 2n + 9

# Function to evaluate polynomial
def evaluate_polynomial(coeffs, n):
    result = 0
    power = len(coeffs) - 1  # highest power

    # Loop through coefficients
    for c in coeffs:
        # c * n^power
        result += c * (n ** power)
        power -= 1

    return result


# -------- MAIN PROGRAM --------

# Example polynomial: 4n^2 + 2n + 9
# Stored as [4, 2, 9]
coeffs = list(map(int, input("Enter coefficients (highest to lowest degree): ").split()))

n = int(input("Enter value of n: "))

# Evaluate polynomial
result = evaluate_polynomial(coeffs, n)

print("Value of polynomial:", result)
```
```
INPUT
Enter coefficients:
4 2 9

Enter n:
5

OUTPUT
Value of polynomial: 119
```
### Q6.
```
Write a Program to check if a given graph is a complete graph. Represent the graph using
the Adjacency Matrix representation. 
```
### ANSWER 6.
```python
# Program to check whether a graph is a COMPLETE GRAPH
# using adjacency matrix representation

# A complete graph means:
# Every pair of distinct vertices is connected by an edge

# Function to check complete graph
def is_complete_graph(matrix, n):
    for i in range(n):
        for j in range(n):
            # Skip diagonal (no self-loop required)
            if i == j:
                continue

            # If any pair of distinct vertices is not connected
            if matrix[i][j] == 0:
                return False

    return True


# -------- MAIN PROGRAM --------

n = int(input("Enter number of vertices: "))

print("Enter adjacency matrix (0/1):")
matrix = []

for i in range(n):
    row = list(map(int, input().split()))
    matrix.append(row)

# Check if graph is complete
if is_complete_graph(matrix, n):
    print("The graph is a COMPLETE GRAPH")
else:
    print("The graph is NOT a complete graph")
```
```
INPUT
Enter vertices: 3

Matrix:
0 1 1
1 0 1
1 1 0

OUTPUT
The graph is a COMPLETE GRAPH
```
### Q7.
```
Write a Program to accept a directed graph G and compute the in-degree and outdegree of
each vertex
```
### ANSWER 7.
```python
# Program to compute In-degree and Out-degree of each vertex
# in a directed graph using adjacency matrix

# -------- MAIN PROGRAM --------

n = int(input("Enter number of vertices: "))

print("Enter adjacency matrix (0/1):")
matrix = []

# Input adjacency matrix
for i in range(n):
    row = list(map(int, input().split()))
    matrix.append(row)

print("\nVertex\tIn-degree\tOut-degree")

# Loop through each vertex
for i in range(n):
    in_degree = 0
    out_degree = 0

    for j in range(n):
        # Out-degree: sum of row (edges going OUT from vertex i)
        out_degree += matrix[i][j]

        # In-degree: sum of column (edges coming INTO vertex i)
        in_degree += matrix[j][i]

    print(f"{i}\t{in_degree}\t\t{out_degree}")
```
```
INPUT
Enter vertices: 3

Matrix:
0 1 1
0 0 1
1 0 0

OUTPUT
Vertex   In-degree   Out-degree
0        1           2
1        1           1
2        2           1
```