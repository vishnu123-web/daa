# practical_1
# Summary:-
In this experiment, five sorting algorithms were implemented and analyzed: Bubble Sort,
Selection Sort,
Insertion Sort, Merge Sort, and Quick Sort.
Each algorithm takes a list of numbers as input, sorts the elements in ascending order, and measures the execution time.
Bubble Sort repeatedly compares adjacent elements and swaps them if they are in the wrong order.
It is simple but inefficient for large datasets.
Selection Sort finds the smallest element from the unsorted portion and places it in the correct position.
Its performance remains O(n²) in all cases.
Insertion Sort inserts each element into its proper position within the sorted portion of the array.
It performs well for small or nearly sorted datasets.
Merge Sort follows the divide-and-conquer approach by splitting the array into smaller parts, sorting them, and then merging them.
It provides consistent O(n log n) performance.
Quick Sort selects a pivot element and partitions the array into smaller and larger elements before recursively sorting them.
It is generally one of the fastest sorting algorithms in practice.
The execution time and complexity analysis help compare the efficiency of these sorting techniques for different input sizes.

# Conclusion:-
From the analysis, it is observed that Bubble Sort, Selection Sort,
and Insertion Sort are suitable for small datasets but become inefficient as the number of elements increases because of their O(n²) time complexity.
Merge Sort and Quick Sort perform much better for large datasets with an average time complexity of O(n log n).
Among all the algorithms, Quick Sort is generally the fastest in practical applications,
while Merge Sort provides stable and predictable performance. Therefore, for large amounts of data
Merge Sort and Quick Sort are preferred, whereas Insertion Sort can be useful for small or nearly sorted datasets.
The experiment demonstrates the importance of choosing the appropriate sorting algorithm based on the size and nature of the data.

# practical_2
# Summary
The binary_search() function repeatedly divides the search range into two halves. It compares the target value with the middle element and eliminates the half of the list where the target cannot exist. This process continues until the target is found or the search range becomes empty.
The program also uses time.perf_counter() to measure and display the execution time of the binary search operation. If the target is found, its index in the sorted list is displayed; otherwise, the program reports that the target was not found.
Time Complexity:
Best Case: O(1)
Average Case: O(log n)
Worst Case: O(log n)
Space Complexity: O(1)

# Conclusion
Binary Search is an efficient searching algorithm, especially for large sorted datasets. By eliminating half of the remaining elements after each comparison, it significantly reduces the number of operations required compared with a linear search.
The program demonstrates that Binary Search has a worst-case time complexity of O(log n) and uses constant extra space, making it highly efficient. However, the list must be sorted before searching. Therefore, Binary Search is most beneficial when the data is already sorted or when the same sorted data will be searched multiple times.

# practical_3

 # Summary
In the Max-Heap Sort implementation, the elements are converted to negative values because Python's heapq provides a Min Heap by default. The elements are then repeatedly removed from the heap and converted back to positive values, producing the array in descending order. For example, [1, 5, 3] produces [5, 3, 1].
In the Min-Heap Sort implementation, the input list is directly converted into a Min Heap using heapq.heapify(). The smallest element is repeatedly removed from the heap, producing the array in ascending order. For example, [18, 7, 45] produces [7, 18, 45].
Both implementations have:
Best Case: O(n log n)
Average Case: O(n log n)
Worst Case: O(n log n)
The programs also calculate the actual execution time for the sorting operation.

# Conclusion
Heap Sort is an efficient sorting technique that provides a consistent O(n log n) time complexity in the best, average, and worst cases. The Min Heap can be used to sort elements in ascending order, while the Max Heap can be used to sort elements in descending order.
The programs demonstrate how heaps can be effectively used for sorting and how Python's heapq module simplifies heap operations. Compared with simpler sorting algorithms such as Bubble Sort and Selection Sort, Heap Sort is generally more suitable for larger datasets because its performance remains O(n log n) even in the worst case.

# practical_4
# summary
In the Iterative method, a for loop multiplies all integers from 1 to n to calculate the factorial. In the Recursive method, the function repeatedly calls itself with n-1 until it reaches the base case of 0 or 1.
For example, when the input is 5, both methods produce the result 120.
The time complexity of both methods is O(n) because they perform approximately n multiplication operations.
Iterative Time Complexity: O(n)
Recursive Time Complexity: O(n)
Iterative Space Complexity: O(1)
Recursive Space Complexity: O(n), due to the function call stack
The program also compares the execution times of the two approaches.

 # Conclusion
Both iterative and recursive methods successfully calculate the factorial of a number and have O(n) time complexity. The iterative approach generally uses less memory because it does not require recursive function calls, giving it an advantage for very large values of n.
The recursive approach is simpler and demonstrates the concept of recursion, but it requires additional stack memory and may encounter Python's recursion-depth limitation for sufficiently large inputs. Therefore, the iterative method is generally more memory-efficient, while the recursive method is useful for understanding and demonstrating recursive problem-solving.

# practical_7
# Summary
The Making Change Problem is solved using Dynamic Programming by breaking the problem into smaller subproblems.
An array is used to store the minimum number of coins required for each amount.
Previously calculated results are reused, which makes the algorithm more efficient than repeatedly solving the same subproblems.

# Conclusion
The Making Change Problem demonstrates the importance of Dynamic Programming in solving optimization problems.
The algorithm successfully finds the minimum number of coins needed to make a given amount.
It provides an efficient solution with a time complexity of O(amount × number of coins)
and can be applied to various real-world problems involving resource allocation and optimization.

# Practical_5
# Summary
The 0/1 Knapsack Problem is solved efficiently using Dynamic Programming by dividing the problem into smaller subproblems.
A two-dimensional DP table is used to store the maximum value possible for different numbers of items and capacities.
For every item, the algorithm decides whether including or excluding it gives a better result.

# Conclusion
The implementation of the 0/1 Knapsack Problem using Dynamic Programming successfully finds the maximum possible value without exceeding the knapsack's capacity. Dynamic Programming avoids repeated calculations and provides an efficient solution compared with a simple recursive approach. 
This method is useful in resource allocation, budget planning, cargo loading, and other optimization problems.

# Practical_6
# Summary
Matrix Chain Multiplication is an optimization problem where the objective is to 
determine the best order for multiplying a sequence of matrices.
Dynamic Programming is used to store the minimum multiplication cost of smaller,
matrix chains and reuse those results to solve larger chains efficiently.

# Conclusion
The Matrix Chain Multiplication problem using Dynamic Programming successfully. 
finds the minimum number of scalar multiplications required to multiply a sequence of matrices.
By solving smaller subproblems and storing their results in a DP table, 
The algorithm avoids repeated calculations and provides an efficient solution with O(n³) time complexity.

# Practical_8

# Summary:

DFS and BFS algorithms were implemented using Python to traverse a graph represented by an adjacency list. 
DFS uses recursion to visit nodes deeply, while BFS uses a queue to visit nodes level by level.
Both methods successfully visited all six nodes starting from A.

# Conclusion:

Thus, DFS and BFS graph traversal techniques were successfully implemented using Python. 
DFS visits nodes depth-wise, while BFS visits nodes level-wise. 
Both algorithms correctly traversed the given graph starting from node A.
# Practical_9 – Prim's Algorithm

## Summary:

Prim's algorithm was implemented using Python to find the Minimum Spanning Tree (MST) of a connected, weighted graph. It starts from a selected vertex and repeatedly chooses the minimum-weight edge connecting a visited vertex to an unvisited vertex. The process continues until all vertices are included in the spanning tree. It helps to connect all vertices with the minimum possible total edge weight without forming cycles.

## Conclusion:

Thus, Prim's algorithm was successfully implemented using Python. The algorithm selected the minimum-weight edges to construct the Minimum Spanning Tree. All vertices were connected with minimum total cost without forming cycles. The obtained minimum spanning tree had a total cost of 7.

---

# Practical_10 – Kruskal's Algorithm

## Summary:

Kruskal's algorithm was implemented using Python to find the Minimum Spanning Tree (MST) of a weighted graph. It works by sorting all edges in increasing order of their weights and selecting the smallest edge first. An edge is added only if it does not form a cycle with the already selected edges. The process continues until all vertices are connected. This algorithm uses the Union-Find method to detect cycles efficiently.

## Conclusion:

Thus, Kruskal's algorithm was successfully implemented using Python. The algorithm selected the edges in increasing order of their weights and avoided the formation of cycles. It successfully generated the Minimum Spanning Tree connecting all vertices. The obtained minimum spanning tree had a total cost of 7.

---

# Practical_11 – Floyd-Warshall Algorithm

## Summary:

The Floyd-Warshall algorithm was implemented using Python to find the shortest distances between all pairs of vertices in a weighted graph. It is a Dynamic Programming algorithm that uses a distance matrix to store the shortest paths. It checks whether a shorter path exists through an intermediate vertex and updates the distance matrix accordingly. The algorithm repeats this process for all vertices to obtain the final shortest distance matrix.

## Conclusion:

Thus, the Floyd-Warshall algorithm was successfully implemented using Python. The algorithm calculated the shortest distances between every pair of vertices in the graph. By using Dynamic Programming, it updated the distance matrix through intermediate vertices. Finally, the shortest distance matrix was obtained successfully.

---

# Practical_12 – Travelling Salesman Problem

## Summary:

The Travelling Salesman Problem (TSP) was implemented using Python to find the minimum-cost route for visiting a given set of cities. The objective is to visit every city exactly once and return to the starting city. The program uses permutations to generate different possible routes and calculates the total travel cost of each route. Finally, it selects the route with the minimum total cost.

## Conclusion:

Thus, the Travelling Salesman Problem was successfully implemented using Python. The program generated different possible routes and calculated their total travel costs. It identified the shortest possible route that visits every city exactly once and returns to the starting city. The minimum travel cost obtained was 80.
