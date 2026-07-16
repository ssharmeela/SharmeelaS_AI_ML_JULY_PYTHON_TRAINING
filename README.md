1. Why is discount=0 safe but cart=[] dangerous?
Answer:
discount=0 is safe because an integer cannot be changed. 
cart=[] is dangerous because a list can be changed, so the same list is shared in every function call.


2. What is the difference between rebinding and mutating?
Answer:
Rebinding means assigning a variable to a new object.
Example:
a = [1, 2]
a = [3, 4]
Mutating means changing the existing object without creating a new one.
Example:
a = [1, 2]
a.append(3)

3. Which of these are mutable? — list, tuple, dict, set, str, int
Answer:
Mutable: List, Dictionary, Set
Immutable: Tuple, String, Integer

4. When you pass a list into a function and modify it, do changes reflect outside? Why?
Answer:
Yes. The changes will reflect outside because a list is mutable. When we modify it inside the function, the original list is also modified.





