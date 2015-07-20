### Introduction

Tabu search is a pluggable heuristic search algorithm that can be successfully applied as a basis for many domain-specific optimization problems [1]. [2], [3]. As a heuristic, it can't guarantee that a globally optimal solution will always be found, but it will always find at least a local optimum of the objective function.

The basic idea of the search routine is that it climbs towards a local maximum and keeps a limited number of traversed states as history, in order to reduce the memory requirements of the program. The history is then used in a domain-specific way to prohibit (make tabu) similar states to those already visited, in order to keep exploring the search space instead of revisiting old solutions. Also, aspiration criteria have to be defined for lifting this restriction whenever it would prevent the algorithm from finding a better solution. The last component of tabu search is to define transitions (moves) between different states in the domain and an objective function to evaluate those states, that will be maximized by the algorithm.

### Moves

In our implementation of the tabu search algorithm, we allow the following moves (transitions) between valid student-group assignments.

* **Swap:** `swap(s1: Student, s2: Student)`

    <img src="https://www.lucidchart.com/publicSegments/view/55acee60-d6ec-4e8c-bbd1-651d0a0047f9/image.png" height="250px"/>

    Simply swap the (current) places of 2 students (in different groups). It's also a valid move to swap a student in a group with a student in the waiting list, although in this case the subject shouldn't be mandatory for the student going to the waiting list.

* **Switch:** `switch(s: Student, g: Group)`
    
    <img src="https://www.lucidchart.com/publicSegments/view/55acf16b-cf8c-449b-9ff6-65c20a00c2b0/image.png" height="250px"/>

    Move a student from his current group to another one. After the move has been performed, the minimal and maximal group size requirements of both the old and the new group have to be fulfilled. It's also valid to switch a non-mandatory student to the waiting list and a student from the waiting list to a regular group.

* **Drop Group:** `dropGroup(g: Group)`

    <img src="https://www.lucidchart.com/publicSegments/view/55acfc10-ef7c-46f1-9c3f-05ac0a00800d/image.png" height="250px"/>

    Drop a group from the course and move all students currently assigned to it to the waiting list. This move is only valid, if the group to be dropped is not mandatory for the subject.

* **Fill Group:** `fillGroup(g: Group, ss: Set[Student])`

    <img src="https://www.lucidchart.com/publicSegments/view/55acfdb3-6d40-40d8-ba72-0b840a00800d/image.png" height="250px"/>

    Fill an empty group with students from the waiting list. The number of students should be equal or greater than the minimum size and equal or less than the maximum size of the group.

### References

1. R. Hübscher, _Assigning Students to Groups Using General and Context-Specific Criteria_.
2. F. Glover and M. Laguna, _Tabu Search_, Kluwer Academic, 1997.
3. F.W. Glover and G.A. Kochenberger, _Handbook of Metaheuristics_, eds. Springer, 2003.