## 🧠 Problem
Move all zeros in an array to the end while maintaining the order of non-zero elements.

## 🧾 Example
Input:  [0, 1, 0, 3, 12]  
Output: [1, 3, 12, 0, 0]

## 🚀 Approach
I used the two pointer technique.  
One pointer (i) traverses the array and another pointer (j) keeps track of position for non-zero elements.  
Whenever a non-zero element is found, it is swapped with position j.
