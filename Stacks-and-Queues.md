# What is a Stack
* Push - Nodes or items that are put into the stack are pushed
* Pop - Nodes or items that are removed from the stack are popped
* Top - This is the top of the stack
* FILO concept: First In Last Out. This means that the first item in the stack, will be the last item out
* LIFO concept: Last In First Out This means that the last item in the stack, will be the first item out
* Pushing a node onto a stack will be an O(1) operation
* when you are adding a node you are going to want to _Push_ it into the stack.Then reassign the _top_
* Pop O(1): popping a node off of the stack and is the action of removing a node from the top
* with Pop O(1) the top node will also be your temp. Then after the following node will become the top node. Once that is done then the original top can safely be removed 
* Peek O(1): you will be viewing the top node of the stack. You do not re-assign the next property when you Peek 
* Queue: Enqueue - Nodes or items that are added to the queue. Dequeue - Nodes or items that are removed from the queue. Front - This is the front/first node of the queue. Rear - This is the rear/last node of the queue
* Enqueue O(1): this is the action that you use when you add an item to a queue
* _Enqueue_ action is done with an O(1) operation in time because it does not matter how many other items live in the queue, it takes the same amount of time to perform the operation
