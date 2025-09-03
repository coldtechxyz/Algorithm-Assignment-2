Perfect — let’s break this down step by step 🔎

We need:

A procedure dot_product that computes the scalar product of two vectors.

An algorithm that, given n pairs of vectors, determines if they are orthogonal (dot product = 0).

A modified version if dot_product is a function instead of a procedure.

1️⃣ Dot Product Procedure (Algorithm form)

The dot product of two vectors v1 = (x1, x2, …, xn) and v2 = (y1, y2, …, yn) is:

      n
𝑝𝑠 =  ∑   v1[i]×v2[i]
     i=1



Procedure dot_product(v1, v2, ps):

Procedure dot_product(v1, v2, ps)
    ps ← 0
    For i ← 1 to length(v1) do
        ps ← ps + v1[i] * v2[i]
    EndFor
EndProcedure


Here, ps is returned by modifying the variable (since it’s a procedure).

2️⃣ Orthogonality Algorithm (using the procedure)
Algorithm check_orthogonal
    Input: n (number of vector pairs), and n pairs of vectors (v1, v2)
    For k ← 1 to n do
        Call dot_product(v1[k], v2[k], ps)
        If ps = 0 then
            Output "Vectors ", k, " are orthogonal"
        Else
            Output "Vectors ", k, " are NOT orthogonal"
        EndIf
    EndFor
EndAlgorithm

3️⃣ Modified Version (if dot_product is a function)

If we use a function instead, it directly returns the result:

Function dot_product(v1, v2)
    ps ← 0
    For i ← 1 to length(v1) do
        ps ← ps + v1[i] * v2[i]
    EndFor
    Return ps
EndFunction


Algorithm with function:

Algorithm check_orthogonal
    Input: n (number of vector pairs), and n pairs of vectors (v1, v2)
    For k ← 1 to n do
        ps ← dot_product(v1[k], v2[k])
        If ps = 0 then
            Output "Vectors ", k, " are orthogonal"
        Else
            Output "Vectors ", k, " are NOT orthogonal"
        EndIf
    EndFor
EndAlgorithm


✅ In summary:

Procedure version → modifies ps as an output variable.

Function version → directly returns the dot product.