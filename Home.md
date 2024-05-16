
_I have to plan a week of classes with students. I have six students that have eight different classes at different times. Not all students have to attend all classes and some classes can overlap in time, as long as no student should be in both classes. I have to find the combinations of schedules that fulfill certain specific constraints. For example students a and b must share at least two afternoons in Class 1, Class 2 is only visited by student c and can only take part on two afternoons, and Class 3 is only offered on a specific day but all students must attend. How can I find combinations of classes for all six students that adhere to the constrains?_

_I would like to find the schedule(s) that spreads everyone's classes as evenly as possible over the week. No student should have, for example, an overly packed Monday and Tuesday and no classes on two other days._

_Each day can have 5 classes, each class lasts for 90 mins._


This kind of problem can be solved using the Edmonds–Karp maximum flow algorithm. https://en.wikipedia.org/wiki/Edmonds%E2%80%93Karp_algorithm

- Construct an empty directed graph
- Add a source vertex
- Add a vertex for each student
- Add an edge with capacity 8 from the source to each student
- Add a vertex for each class
- Add an edge with capacity 1 from each each student to every class student must attend
- Add a vertex for each time a class can be scheduled ( there will be 5 * 5 = 25 times, assuming 5 day week )
- Add an edge with capacity 8 ( number of students ) from each class to each time possible for that class.
- Add a sink vertex
- Add an edge with capacity 8 from each time to the sink
- Apply Edmonds–Karp
- Output all class times that have non-zero flow

To enforce the 'even classes on each day' constraint, an iterative approach is required.  If the first run produces too many classes for a student on one day, remove the edges between one of the classes and the times on that day, and run E-K again.  Repeat until you are satisfied the schedule is sufficiently even.