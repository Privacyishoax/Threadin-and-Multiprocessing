# THREADING
# 🧠 PHASE 1: How Programs Run (FOUNDATION)
## 1. What Really Happens When You Run a Python Program
When you run:

        python app.py

The operating system does this:

**✅ Creates a PROCESS**

A process is:

* A running program
* Has its own memory
* Has its own resources
* Is isolated from other processes

Think of a process as:
*🏠 A locked house with its own rooms (memory)*

## 2. What Is a Process? (Deep but Simple)
A **process** contains:
* Program code
* Memory (variables, objects)
* One or more threads
* OS resources (files, sockets)

Key rule:

*❌ One process cannot directly access another process’s memory*

*That’s why multiprocessing is safe but heavier.*

## 3. What Is a Thread?

A **thread** is:
* A unit of execution inside a process
* Shares memory with other threads in the same process

**Important:**

* Every process starts with **ONE thread** → the **main thread**

Mental model:

        Process
        ├── Thread 1 (main)
        ├── Thread 2
        └── Thread 3

*🧠 Threads are like multiple hands working inside the same brain*

## 4. Why Threads Exist?

Without threads:
* Program does one thing at a time
* CPU waits during slow operations (network, disk)

Example:

        download_file()   # waits 2 seconds
        download_file()   # waits another 2 seconds


⏱️ Total = 4 seconds

With threads:

        download_file()  # thread 1
        download_file()  # thread 2

⏱️ Total ≈ 2 seconds

*👉 Threads are perfect for waiting tasks.*

## 5. The BIG TRUTH: Python GIL (Very Important)
**What is the GIL?**

**Global Interpreter Lock**

It ensures:

Only **ONE thread executes Python bytecode at a time**

**A simple analogy 🏫**

**Imagine a classroom:**

    Students = threads
    Whiteboard = Python interpreter
    Teacher’s permission = GIL

Only one student can write on the whiteboard at a time.
Others must wait, even if there are many boards (CPU cores) in the building.

Consequences:


| Task Type               | Threads Help? |
| ----------------------- | ------------- |
| I/O-bound (API, file)   | ✅ YES         |
| CPU-bound (math, loops) | ❌ NO          |

Example:

```Python
# CPU-heavy
for i in range(10**8):
    pass
```
*Threads won’t speed this up ❌*
*Multiprocessing will ✅*

## 6. Threads vs Processes (Clear Comparison)
| Feature        | Thread | Process  |
| -------------- | ------ | -------- |
| Memory         | Shared | Separate |
| Speed to start | Fast   | Slower   |
| Communication  | Easy   | Harder   |
| GIL impact     | Yes    | No       |
| Crash safety   | Low    | High     |


## 7. When to Use What (Rule of Thumb)

**Use threading when:**

* Waiting for:
    * Network
    * Disk
    * User input
* Web scraping
* API calls

**Use multiprocessing when:**

* Heavy computation
* Image/video processing
* Data analysis

## 8. Visual Summary (Lock This In)

        Your Computer
        ├── Process A (Python app)
        │    ├── Thread 1
        │    ├── Thread 2
        │    └── Thread 3
        │
        └── Process B (Another app)
            └── Thread 1
**🧪 Tiny Thought Experiment (Important)**

Answer this mentally:

If two threads modify the same variable at the same time, what happens?

**✅ Bug / Race Condition**

This is why **locks** exist (Phase 3).


# 🧵 PHASE 2: Python Threading — BASICS
## 1️⃣ Your First Thread (Minimal & Clean)
**Step 1: Import threading**
```Python
import threading
```
**Step 2: Define a function (this is the work)**
```Python
def task():
    print("Task is running")
```
**Step 3: Create a thread**
```Python
t = threading.Thread(target=task)
```
**Step 4: Start the thread**
```Python
t.start()
```
**🔑 Important:**
* **start()** tells Python: *run this function in another thread*
* NEVER call **run()** directly

## 2. What start() REALLY Does
```Python
t.start()
```
Internally:

1. OS creates a new thread
2. That thread runs `task()`
3. Main thread continues immediately

⚠️ This means output order is **not guaranteed**

## 3. `join()` — Waiting for a Thread
**Problem:**

Main program may exit before thread finishes.

**Solution:**
```Python
t.join()
```
Example:
```Python
import threading
import time

def task():
    time.sleep(2)
    print("Done")

t = threading.Thread(target=task)
t.start()
t.join()

print("Main finished")
```

🧠 Output order:
```CSS
Done
Main finished
```

## 4. Multiple Threads
```Python
import threading
import time

def task(name):
    print(f"Starting {name}")
    time.sleep(1)
    print(f"Finished {name}")

threads = []

for i in range(3):
    t = threading.Thread(target=task, args=(i,))
    threads.append(t)
    t.start()

for t in threads:
    t.join()

print("All done")

```
**What this teaches:**

* Threads run concurrently
* args must be a tuple
* Always join threads

## 5. Main Thread vs Child Threads
```Python
print(threading.current_thread().name)
```
Common thread names:

* `MainThread`
* `Thread-1`, `Thread-2`, ...
Try:
```Python
def task():
    print(threading.current_thread().name)

t = threading.Thread(target=task)
t.start()
```
## 6. Threads Are NOT Faster for CPU Work

Try this:
```Python
import threading
import time

def cpu_task():
    count = 0
    for _ in range(10**7):
        count += 1

start = time.time()

t1 = threading.Thread(target=cpu_task)
t2 = threading.Thread(target=cpu_task)

t1.start()
t2.start()

t1.join()
t2.join()

print("Time:", time.time() - start)
```
👉 You’ll see **no real speedup**
(GIL in action)

## 7.Threads ARE Faster for I/O
```Python
import threading
import time

def io_task():
    time.sleep(2)

start = time.time()

threads = []
for _ in range(5):
    t = threading.Thread(target=io_task)
    t.start()
    threads.append(t)

for t in threads:
    t.join()

print("Time:", time.time() - start)
```
*⏱️ ~2 seconds instead of ~10 seconds ✅*

## Common Beginner Mistakes (Avoid These)

    ❌ Calling `run()` instead of `start()` 
    ❌ Forgetting `join()`
    ❌ Expecting CPU speedup
    ❌ Sharing data without protection (next phase)

**🧪 Mini Exercises (DO THESE)**
**Exercise 1**

Create **3 threads** that print:
```CSS
Thread X starting
Thread X finished
```
**Exercise 2**

Measure time for:
* 5 sleep calls without threads
* 5 sleep calls with threads

***Phase 2 Mental Model***

```mathematica
Main Thread
 ├── Thread A (task)
 ├── Thread B (task)
 └── Thread C (task)
```
All share memory

Only one executes Python bytecode at once






# 🔒 PHASE 3: Thread Safety & Locks (CRITICAL)
## 1. The Core Problem: Race Condition
**Example (BROKEN CODE):**
```Python
import threading

counter = 0

def increment():
    global counter
    for _ in range(100_000):
        counter += 1

threads = []
for _ in range(2):
    t = threading.Thread(target=increment)
    threads.append(t)
    t.start()

for t in threads:
    t.join()

print(counter)
```
**Expected:**

    200000

**Reality:**
```Java
❌ Random number (often less)
```
**WHY?**

Because:
```Python
counter += 1
```

is NOT atomic. It expands to:

1. Read counter
2. Add 1
3. Write counter

Two threads can interleave here → **data corruption**

## 2. What Is Thread Safety?

Code is **thread-safe** if it behaves correctly when accessed by multiple threads at the same time.

Shared data = danger ⚠️

## 3. Lock: The Simplest Protection
**A lock ensures:**

Only **one thread** enters a critical section at a time.

**Corrected Code:**
```Python
import threading

counter = 0
lock = threading.Lock()

def increment():
    global counter
    for _ in range(100_000):
        with lock:
            counter += 1

threads = []
for _ in range(2):
    t = threading.Thread(target=increment)
    threads.append(t)
    t.start()

for t in threads:
    t.join()

print(counter)
```

✅ Always correct

## 4. Critical Section (Important Term)
```Python
with lock:
    # critical section
```
This is **the smallest code block** that must be protected.

🔑 Rule:

Keep critical sections **short**

5️⃣ `with lock` vs `lock.acquire()`

These are equivalent:

**Bad style:**
```Python
lock.acquire()
counter += 1
lock.release()
```
**Good style:**
```Python
with lock:
    counter += 1
```

Why?

* Safer
* Auto-release even if error occurs

## 6. Deadlock (Classic Disaster)
**Example (DON’T RUN):**
```Python
lock1 = threading.Lock()
lock2 = threading.Lock()

def task1():
    with lock1:
        with lock2:
            print("Task 1")

def task2():
    with lock2:
        with lock1:
            print("Task 2")
```

🧠 If both threads grab one lock → **forever waiting**

## 7. How to Avoid Deadlocks

✅ Always acquire locks in same order
✅ Keep locks minimal
✅ Avoid nested locks when possible

## 8. RLock (Reentrant Lock)
**Problem:**

A thread needs the same lock twice.

**Solution:**
```Python
lock = threading.RLock()
```

Allows:
```Python
with lock:
    with lock:
        pass
```

Use **only when necessary**

## 9. Semaphore (Advanced Control)
**Limit access count**
```Python
sem = threading.Semaphore(3)
```
Only **3 threads** allowed at once.

Use cases:
* DB connections
* API rate limits

## 10. Queue: The SAFEST Way to Share Data
Why Queue is special:

* Thread-safe by default
* No locks needed
```Python
from queue import Queue

q = Queue()

def producer():
    q.put("data")

def consumer():
    item = q.get()
    print(item)
    q.task_done()
```

📌 Prefer `Queue` over manual locks whenever possible.

**🧪 Visual Mental Model**
```pgsql
Threads
 ├── lock.acquire()
 │    └── critical section
 └── lock.release()
```

Only ONE thread inside the lock at a time.

**🧪 Exercises (DO THESE)**
**Exercise 1**

Break a program with race conditions

Then fix it using `Lock`

**Exercise 2**

Create a producer-consumer system using Queue

**❌ Common Mistakes**
* Locking too much code
* Forgetting lock order
* Using locks when Queue is better
* Assuming GIL prevents race conditions (it does NOT)


# ⚙️ PHASE 4: Real Threading Patterns & Thread Pools
## 1. Why Raw `threading.Thread` Is Not Enough

Problems with manual threads:
* Hard to manage many threads
* No built-in error handling
* Boilerplate code
* Easy to leak threads

👉 Solution: **Thread Pools**

## 2. ThreadPoolExecutor (MOST IMPORTANT)

Located in:
```Python
from concurrent.futures import ThreadPoolExecutor
```

A thread pool:
* Creates a fixed number of threads
* Reuses them
* Manages lifecycle automatically

## 3. Your First Thread Pool
```Python
from concurrent.futures import ThreadPoolExecutor
import time

def task(n):
    time.sleep(1)
    return f"Task {n} done"

with ThreadPoolExecutor(max_workers=3) as executor:
    futures = []
    for i in range(5):
        futures.append(executor.submit(task, i))

    for f in futures:
        print(f.result())
```

🧠 Key points:
* `submit()` schedules work
* `result()` blocks until done
* Pool shuts down automatically

## 4. `map()` — Cleaner & Faster
```Python
with ThreadPoolExecutor(max_workers=3) as executor:
    results = executor.map(task, range(5))

for r in results:
    print(r)
```

✅ Use `map()` when:
* Same function
* Many inputs

## 5. Handling Exceptions in Threads (CRITICAL)
```Python
def bad_task():
    raise ValueError("Oops")

with ThreadPoolExecutor() as executor:
    future = executor.submit(bad_task)
    try:
        future.result()
    except Exception as e:
        print("Caught:", e)
```

⚠️ Without `result()` → exception is lost!

## 6. Producer–Consumer Pattern (REAL WORLD)
**Producer:**
```Python
from queue import Queue
from threading import Thread
import time

q = Queue()

def producer():
    for i in range(5):
        q.put(i)
        time.sleep(0.5)

def consumer():
    while True:
        item = q.get()
        print("Consumed:", item)
        q.task_done()

Thread(target=consumer, daemon=True).start()
producer()
q.join()
```

Why this is powerful:
* Thread-safe
* Scales easily
* No locks

## 7. Daemon Threads (Background Workers)
```Python
t = threading.Thread(target=task, daemon=True)
t.start()
```
**Behavior:**
* Dies when main program exits
* Good for background logging, monitoring

❌ Not for critical work

## 8. Limiting Concurrency (Rate Control)
```Python
from concurrent.futures import ThreadPoolExecutor

with ThreadPoolExecutor(max_workers=5) as executor:
    executor.map(task, data)
```

Use cases:
* API rate limits
* DB connection limits

## 9. When Threading Is a BAD Idea

    ❌ CPU-heavy loops
    ❌ Tight numeric computations
    ❌ Image processing

👉 Use `multiprocessing` instead (next phase)

## 10. Real-World Use Cases
| Use Case         | Pattern            |
| ---------------- | ------------------ |
| Web scraping     | ThreadPool + Queue |
| API calls        | ThreadPoolExecutor |
| File downloads   | ThreadPool         |
| Background tasks | Daemon threads     |

**🧪 Exercises (Very Important)**
**Exercise 1**

Download multiple URLs concurrently using `ThreadPoolExecutor`

**Exercise 2**

Create:
* 2 producers
* 3 consumers
Using `Queue`

**🧠 Phase 4 Mental Model**
```mathematica
ThreadPool
 ├── Worker Thread 1
 ├── Worker Thread 2
 ├── Worker Thread 3
 └── Task Queue
```

------------------------------------



* These are powerful tools for **handling concurrancy**(doing multiple things at once) and **parallelism** (splitting work across CPU cores).

        Process = separate brain
        Thread  = hands of the same brain

* **Concurrency:** Managing multiple task taht might overlap (e.g., waiting for I/O like web requests). Like a chef juggling multiple dishes.
* **Parallelism:** Running tasks simultaneously on multiple cores (e.g., CPU-bound math). like multiple chef cooking together

*Python's **Global Interpreter Lock (GIL)** means thread can't truly parallelize CPU-bound word --- that's where multiprocessing shines.



## Step 1: Basics of Threading (Start here for Lightweight Concurrency)

Threading is gread I/O-bound tasks (e.g., downloading files, APIs) because thread share the same memory space.
### 1.1 What is Thread?
* A thread is a separate flow of execution within the same process. All threads share the same memory space.
* Analogy: Threads are like tabs in a browser -- same app, but handling different pages.

### 1.2 Creating FIrst Thread