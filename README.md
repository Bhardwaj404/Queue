# Queue
# Queues in Python

> Data Structures notes — Second Year Engineering
> Topic: Queue (FIFO)

---

## 1. What is a Queue?

A **Queue** is a linear data structure that follows **FIFO** — First In, First Out.

- Elements are added at the **rear** (`enqueue`)
- Elements are removed from the **front** (`dequeue`)
- Think: a line at a ticket counter — first person in line is served first.

**Contrast with Stack:** Stack is LIFO (Last In, First Out) — like a stack of plates.

### Real-world / CS uses
- BFS (Breadth-First Search) in graphs & trees
- CPU task scheduling
- Print spooling / print queues
- Handling requests in web servers
- Producer-consumer problems (multithreading)

---

## 2. Core Operations

| Operation | Description | Time Complexity (ideal) |
|-----------|-------------|--------------------------|
| `enqueue` | Add element to rear | O(1) |
| `dequeue` | Remove element from front | O(1) |
| `peek/front` | View front element without removing | O(1) |
| `is_empty` | Check if queue is empty | O(1) |
| `size` | Count of elements | O(1) |

---

## 3. Implementation 1 — `collections.deque` (Recommended)

`deque` (double-ended queue) is the standard, efficient way to implement a queue in Python.

```python
from collections import deque

q = deque()

# Enqueue
q.append(10)
q.append(20)
q.append(30)
print(q)  # deque([10, 20, 30])

# Dequeue
front = q.popleft()
print(front)  # 10
print(q)      # deque([20, 30])

# Peek
print(q[0])   # 20

# Check empty
print(len(q) == 0)  # False
```

**Why `deque` and not a plain `list`?**
`list.pop(0)` is **O(n)** because every remaining element has to shift left by one.
`deque.popleft()` is **O(1)** because `deque` is implemented as a doubly linked list internally.

➡️ **Rule of thumb:** never use a plain `list` as a queue in performance-sensitive code.

---

## 4. Implementation 2 — `queue.Queue` (Thread-safe)

Used when multiple threads share a queue (producer-consumer pattern). Has locking overhead — don't use for simple single-threaded logic.

```python
import queue

q = queue.Queue()
q.put(1)
q.put(2)
q.put(3)

print(q.get())  # 1
print(q.get())  # 2
```

---

## 5. Implementation 3 — Build Your Own (for understanding / exams)

Useful for interviews and DSA courses to show you understand the underlying logic.

```python
class Queue:
    def __init__(self):
        self.items = []

    def enqueue(self, item):
        self.items.append(item)

    def dequeue(self):
        if self.is_empty():
            raise IndexError("dequeue from empty queue")
        return self.items.pop(0)   # O(n) — tradeoff of list-based queue

    def peek(self):
        if self.is_empty():
            return None
        return self.items[0]

    def is_empty(self):
        return len(self.items) == 0

    def size(self):
        return len(self.items)


# Usage
q = Queue()
q.enqueue(5)
q.enqueue(15)
q.enqueue(25)
print(q.dequeue())  # 5
print(q.peek())     # 15
print(q.size())     # 2
```

---

## 6. Variants to Know

### a) Circular Queue
Fixed-size buffer that wraps around instead of shifting elements — avoids wasted space. Common in OS and embedded systems courses.

```python
class CircularQueue:
    def __init__(self, capacity):
        self.queue = [None] * capacity
        self.capacity = capacity
        self.front = self.size = 0
        self.rear = capacity - 1

    def is_full(self):
        return self.size == self.capacity

    def is_empty(self):
        return self.size == 0

    def enqueue(self, item):
        if self.is_full():
            raise OverflowError("Queue is full")
        self.rear = (self.rear + 1) % self.capacity
        self.queue[self.rear] = item
        self.size += 1

    def dequeue(self):
        if self.is_empty():
            raise IndexError("Queue is empty")
        item = self.queue[self.front]
        self.front = (self.front + 1) % self.capacity
        self.size -= 1
        return item
```

### b) Priority Queue
Dequeues by priority instead of insertion order. Python's `heapq` module implements a min-heap for this.

```python
import heapq

pq = []
heapq.heappush(pq, (2, "medium priority"))
heapq.heappush(pq, (1, "high priority"))
heapq.heappush(pq, (3, "low priority"))

print(heapq.heappop(pq))  # (1, 'high priority')
```

### c) Double-Ended Queue (Deque)
Insert/remove from **both** ends. `collections.deque` supports this natively.

```python
from collections import deque

dq = deque()
dq.append(1)       # add to rear
dq.appendleft(2)    # add to front
dq.pop()             # remove from rear
dq.popleft()         # remove from front
```

---

## 7. Practice Problem — BFS using a Queue

Classic use case: traversing a graph level by level.

```python
from collections import deque

def bfs(graph, start):
    visited = set()
    q = deque([start])
    visited.add(start)
    order = []

    while q:
        node = q.popleft()
        order.append(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                q.append(neighbor)

    return order


graph = {
    'A': ['B', 'C'],
    'B': ['A', 'D'],
    'C': ['A', 'D'],
    'D': ['B', 'C']
}

print(bfs(graph, 'A'))  # ['A', 'B', 'C', 'D']
```

---

## 8. Quick Revision Checklist

- [ ] Can explain FIFO vs LIFO
- [ ] Can implement queue using `deque`
- [ ] Know why `list.pop(0)` is inefficient
- [ ] Can build a queue class from scratch
- [ ] Understand circular queue logic (wraparound with `%`)
- [ ] Know when to use `queue.Queue` vs `deque`
- [ ] Can trace through BFS using a queue on paper

---

## References
- [Python `collections.deque` docs](https://docs.python.org/3/library/collections.html#collections.deque)
- [Python `queue` module docs](https://docs.python.org/3/library/queue.html)
- [Python `heapq` module docs](https://docs.python.org/3/library/heapq.html)