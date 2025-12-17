# MULTIPROCESSING
## 🧠 PHASE 5: Multiprocessing — BASICS
## 1. Why Multiprocessing Exists

Threads:
* Share memory
* Blocked by GIL for CPU work

Processes:
* Separate memory
* Separate Python interpreters
* Run in **parallel on multiple CPU cores**

📌 Rule:

**CPU-bound work → multiprocessing**

## 2. The MOST IMPORTANT RULE
**You MUST use this:**
```Python
if __name__ == "__main__":
```

Why?
* Windows & macOS spawn processes
* Without it → infinite process creation 💥

## 3. Your First Process
```Python
from multiprocessing import Process

def task():
    print("Hello from process")

if __name__ == "__main__":
    p = Process(target=task)
    p.start()
    p.join()
```

🧠 Think:

New process = new Python interpreter

## 4. Multiple Processes
```Python
from multiprocessing import Process
import os

def task():
    print("PID:", os.getpid())

if __name__ == "__main__":
    processes = []

    for _ in range(4):
        p = Process(target=task)
        processes.append(p)
        p.start()

    for p in processes:
        p.join()
```

Each PID is different → true parallelism ✅

## 5. Processes Do NOT Share Memory

This will **NOT** work:
```Python
counter = 0

def increment():
    global counter
    counter += 1
```

Each process has its own copy ❌

## 6. Process vs Thread (Quick Contrast)
| Feature       | Thread | Process  |
| ------------- | ------ | -------- |
| Memory        | Shared | Separate |
| Startup       | Fast   | Slower   |
| CPU-bound     | ❌      | ✅        |
| Communication | Easy   | Harder   |


## 7. Measuring CPU Speedup (Try This)
```Python
from multiprocessing import Process
import time

def cpu_task():
    s = 0
    for _ in range(10**7):
        s += 1

if __name__ == "__main__":
    start = time.time()

    processes = []
    for _ in range(4):
        p = Process(target=cpu_task)
        processes.append(p)
        p.start()

    for p in processes:
        p.join()

    print("Time:", time.time() - start)
```
You should see **real speedup** on multi-core CPUs.

## 8. When NOT to Use Multiprocessing

    ❌ Small tasks
    ❌ Heavy data sharing
    ❌ Very frequent communication

Overhead matters.

**🧪 Exercises (IMPORTANT)**
**Exercise 1**

Run the same CPU task:
* Single process
* Multiple processes
Compare time

**Exercise 2**

Print:
* Process ID
* Parent Process ID

**🧠 Phase 5 Mental Model**

```arduino
Main Process
 ├── Process 1 (own memory)
 ├── Process 2 (own memory)
 ├── Process 3 (own memory)
```
No shared memory unless explicitly done.

**⚠️ Common Beginner Mistakes**
* Forgetting `__main__`
* Expecting shared variables
* Creating too many processes
* Using multiprocessing for I/O tasks


## 🔗 PHASE 6: Inter-Process Communication (IPC)

## 1. The Core Problem

Processes:
* Do NOT share memory
* Cannot access each other’s variables

So this fails:
```Python
data = []

def worker():
    data.append(1)  # modifies local copy only
```

👉 Solution: **IPC mechanisms**

## 2. IPC Tools in Python (Big Picture)
| Tool      | Use Case                    |
| --------- | --------------------------- |
| `Queue`   | Best & safest               |
| `Pipe`    | Two-way communication       |
| `Value`   | Single shared value         |
| `Array`   | Shared array                |
| `Manager` | Shared objects (dict, list) |

## 3. multiprocessing.Queue (MOST IMPORTANT)
**Why Queue is best:**
* Process-safe
* Handles locking internally
* Simple API

**Example:**
```Python
from multiprocessing import Process, Queue

def worker(q):
    q.put("Hello")

if __name__ == "__main__":
    q = Queue()
    p = Process(target=worker, args=(q,))
    p.start()
    print(q.get())
    p.join()
```

✅ Safe
✅ Simple
✅ Scalable

## 4. Producer–Consumer with Processes

```Python
from multiprocessing import Process, Queue
import time

def producer(q):
    for i in range(5):
        q.put(i)
        time.sleep(0.5)

def consumer(q):
    while True:
        item = q.get()
        print("Consumed:", item)

if __name__ == "__main__":
    q = Queue()
    p1 = Process(target=producer, args=(q,))
    p2 = Process(target=consumer, args=(q,), daemon=True)

    p1.start()
    p2.start()

    p1.join()
```
📌 Same pattern as threading, different module.

## 5. Pipe — Two-Way Communication

```Python
from multiprocessing import Process, Pipe

def worker(conn):
    conn.send("Hello from child")
    msg = conn.recv()
    print("Received:", msg)

if __name__ == "__main__":
    parent, child = Pipe()
    p = Process(target=worker, args=(child,))
    p.start()

    print(parent.recv())
    parent.send("Hello from parent")
    p.join()
```
🔑 Pipes are:
* Faster
* One-to-one only

## 6. Shared Memory: Value & Array
**Shared Value:**
```Python
from multiprocessing import Process, Value

def increment(val):
    with val.get_lock():
        val.value += 1

if __name__ == "__main__":
    val = Value('i', 0)
    processes = []

    for _ in range(5):
        p = Process(target=increment, args=(val,))
        processes.append(p)
        p.start()

    for p in processes:
        p.join()

    print(val.value)
```

**Shared Array:**
```Python
from multiprocessing import Array
```

⚠️ Must manage locks manually.

## 7. Manager (High-Level Shared Objects)
```Python
from multiprocessing import Process, Manager

def worker(d):
    d["x"] = d.get("x", 0) + 1

if __name__ == "__main__":
    with Manager() as manager:
        d = manager.dict()

        processes = []
        for _ in range(5):
            p = Process(target=worker, args=(d,))
            processes.append(p)
            p.start()

        for p in processes:
            p.join()

        print(d)
```
📌 Easy but slow (uses a server process).

## 8. Choosing the Right IPC Tool

| Need              | Use           |
| ----------------- | ------------- |
| Task distribution | Queue         |
| Simple two-way    | Pipe          |
| Shared counter    | Value         |
| Shared list/dict  | Manager       |
| High performance  | Queue / Value |

## 9. Common IPC Mistakes

    ❌ Forgetting to close pipes
    ❌ Blocking forever on get()
    ❌ Overusing Manager
    ❌ Sending huge objects too often

**🧪 Exercises (IMPORTANT)**
**Exercise 1**

Build:

* 1 producer
* 3 consumers
Using multiprocessing.Queue

**Exercise 2**

Implement a shared counter using Value

**🧠 Phase 6 Mental Model**

```arduino
Process A → Queue → Process B
```