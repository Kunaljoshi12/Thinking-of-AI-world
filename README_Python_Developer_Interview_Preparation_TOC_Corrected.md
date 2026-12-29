# Python Developer Interview Preparation

This section covers Python concurrency, asynchronous programming, type
hints, and code-quality practices. It is designed for developer
interview preparation, with definitions, practical examples, common
mistakes, tool commands, and interview questions.

## Table of Contents

1. [Python Concurrency and Asynchronous Programming](#1-python-concurrency-and-asynchronous-programming)
   - [1.1 What is Concurrency?](#11-what-is-concurrency)
   - [1.2 What is Threading?](#12-what-is-threading)
   - [1.3 What is Multiprocessing?](#13-what-is-multiprocessing)
   - [1.4 Threading vs Multiprocessing](#14-threading-vs-multiprocessing)
   - [1.5 What is Asynchronous Programming?](#15-what-is-asynchronous-programming)
   - [1.6 async and await](#16-async-and-await)
   - [1.7 What is the asyncio Module?](#17-what-is-the-asyncio-module)
   - [1.8 What is an Event Loop?](#18-what-is-an-event-loop)
   - [1.9 Synchronous vs Asynchronous Programming](#19-synchronous-vs-asynchronous-programming)
   - [1.10 What is a Race Condition?](#110-what-is-a-race-condition)
   - [1.11 What is a Lock?](#111-what-is-a-lock)
   - [1.12 Locks and Synchronization Tools](#112-locks-and-synchronization-tools)
   - [1.13 What is a Deadlock?](#113-what-is-a-deadlock)
   - [1.14 What is Thread-Safe Programming?](#114-what-is-thread-safe-programming)
   - [1.15 What is the GIL?](#115-what-is-the-gil)
   - [1.16 Concurrency Interview Questions](#116-concurrency-interview-questions)

2. [Python Type Hints and Code Quality](#2-python-type-hints-and-code-quality)
   - [2.1 What are Type Hints?](#21-what-are-type-hints)
   - [2.2 What is the typing Module?](#22-what-is-the-typing-module)
   - [2.3 What is Optional?](#23-what-is-optional)
   - [2.4 What is Union?](#24-what-is-union)
   - [2.5 What are Any and None?](#25-what-are-any-and-none)
   - [2.6 Generic Collection Type Hints](#26-generic-collection-type-hints-listint-and-dictstr-int)
   - [2.7 What is TypedDict?](#27-what-is-typeddict)
   - [2.8 What is Protocol?](#28-what-is-protocol)
   - [2.9 Generic Types and TypeVar](#29-what-are-generic-types-and-typevar)
   - [2.10 Any vs Generic](#210-any-vs-generic)
   - [2.11 What is Static Type Checking?](#211-what-is-static-type-checking)
   - [2.12 What is PEP 8?](#212-what-is-pep-8)
   - [2.13 Code Formatting Using Black](#213-code-formatting-using-black)
   - [2.14 Linting Using Ruff](#214-linting-using-ruff)
   - [2.15 Clean Code Principles](#215-clean-code-principles)
   - [2.16 Refactoring Techniques](#216-refactoring-techniques)
   - [2.17 Practical Python Code-Quality Workflow](#217-practical-python-code-quality-workflow)
   - [2.18 Type Hints and Code Quality Interview Questions](#218-type-hints-and-code-quality-interview-questions)
------------------------------------------------------------------------

## 1. Python Concurrency and Asynchronous Programming

Concurrency concepts help developers choose the right way to handle
multiple tasks, especially when an application performs network
requests, database operations, file handling, or CPU-intensive
calculations.

### 1.1 What is Concurrency?

Concurrency means structuring a program so that multiple tasks can make
progress during overlapping periods. Tasks may take turns rather than
literally execute at the same instant.

**Example use cases:**

-   Sending several API requests.
-   Handling multiple client connections.
-   Downloading files while other work continues.
-   Waiting for database or file operations.

Concurrency is a way of managing multiple tasks; it does not necessarily
require multiple CPU cores.

### 1.2 What is Threading?

A thread is a unit of execution within a process. Threads in the same
process share memory and resources.

Python's `threading` module allows a program to run multiple threads.
Threading is commonly useful for I/O-bound work, where threads spend
time waiting for network, file, or other I/O operations.

``` python
import threading
import time

def api_request(name: str) -> None:
    print(f"{name}: request started")
    time.sleep(2)  # Simulate waiting for an API response
    print(f"{name}: response received")

threads = []

for number in range(3):
    thread = threading.Thread(
        target=api_request,
        args=(f"Request {number + 1}",)
    )
    threads.append(thread)
    thread.start()

for thread in threads:
    thread.join()

print("All requests completed")
```

**Important methods:**

  Method         Purpose
  -------------- ------------------------------------------
  `Thread()`     Creates a thread
  `start()`      Starts execution in a new thread
  `join()`       Waits for a thread to finish
  `is_alive()`   Checks whether a thread is still running

**Interview point:** Threads share the same process memory. Shared
mutable data must be protected when multiple threads can access it.

### 1.3 What is Multiprocessing?

Multiprocessing uses multiple processes. Each process has its own Python
interpreter and memory space. It is useful for CPU-bound work that can
be divided into independent tasks.

``` python
import multiprocessing
import os

def calculate(number: int) -> None:
    total = sum(range(1, 1_000_000))
    print(f"Process {os.getpid()} completed task {number}: {total}")

if __name__ == "__main__":
    processes = []

    for number in range(2):
        process = multiprocessing.Process(
            target=calculate,
            args=(number + 1,)
        )
        processes.append(process)
        process.start()

    for process in processes:
        process.join()

    print("All processes completed")
```

**Important methods:**

  Method         Purpose
  -------------- ---------------------------------------
  `Process()`    Creates a process
  `start()`      Starts the process
  `join()`       Waits for the process to finish
  `is_alive()`   Checks whether the process is running

The `if __name__ == "__main__":` guard is especially important for
portable multiprocessing code on platforms that use process spawning,
including Windows.

**Trade-offs:**

-   Processes have separate memory spaces.
-   Communication between processes needs mechanisms such as queues,
    pipes, or shared memory.
-   Creating processes has more overhead than creating threads.
-   Processes can execute Python code in parallel on multiple CPU cores.

### 1.4 Threading vs Multiprocessing

  -----------------------------------------------------------------------
  Feature                 Threading               Multiprocessing
  ----------------------- ----------------------- -----------------------
  Execution unit          Thread                  Process

  Memory                  Shared within process   Separate process memory
                                                  by default

  Typical use             I/O-bound work          CPU-bound work

  Creation overhead       Usually lower           Usually higher

  Communication           Shared objects;         IPC, queues, pipes,
                          synchronization needed  shared memory

  GIL                     Threads share an        Each process has its
                          interpreter's GIL in    own interpreter
                          traditional GIL-enabled 
                          CPython                 
  -----------------------------------------------------------------------

**Rule of thumb:** Consider threading for I/O-bound work and
multiprocessing for CPU-bound work. Measure performance; the best choice
depends on the workload and libraries used.

### 1.5 What is Asynchronous Programming?

Asynchronous programming allows a task to pause while it waits for an
operation, so other tasks can run in the meantime. It is especially
useful for applications that handle many concurrent I/O operations.

Python commonly uses `asyncio` for asynchronous programming.

Unlike ordinary synchronous code, an asynchronous function can suspend
at an `await` expression and let the event loop run another ready task.

### 1.6 `async` and `await`

-   `async def` defines a coroutine function.
-   Calling an `async def` function creates a coroutine object; it does
    not by itself run the coroutine to completion.
-   `await` suspends the current coroutine until the awaited operation
    completes, allowing other tasks to progress.

``` python
import asyncio

async def fetch_data() -> str:
    print("Fetching data...")
    await asyncio.sleep(2)  # Simulates non-blocking I/O wait
    print("Data received")
    return "Success"

async def main() -> None:
    result = await fetch_data()
    print(result)

asyncio.run(main())
```

Expected output:

``` text
Fetching data...
Data received
Success
```

**Common interview mistake:** `await` does not automatically make a
blocking function asynchronous. Calling `time.sleep()` inside an async
function blocks the event-loop thread. Use `await asyncio.sleep()` for
an asynchronous delay.

### 1.7 What is the `asyncio` Module?

`asyncio` is Python's standard-library framework for concurrent code
using `async` and `await`. It is commonly used for network clients and
servers, asynchronous I/O, and coordinating many waiting tasks.

Useful functions:

  ---------------------------------------------------------------------
  Function                           Purpose
  ---------------------------------- ----------------------------------
  `asyncio.run()`                    Runs a top-level coroutine and
                                     manages the event loop

  `asyncio.sleep()`                  Suspends a coroutine without
                                     blocking the event-loop thread

  `asyncio.create_task()`            Schedules a coroutine to run as a
                                     task

  `asyncio.gather()`                 Runs awaitables concurrently and
                                     collects their results

  `asyncio.wait()`                   Waits for a collection of tasks or
                                     futures

  `asyncio.wait_for()`               Waits with a timeout
  ---------------------------------------------------------------------

Example: run several independent tasks concurrently.

``` python
import asyncio

async def fetch_data(name: str, delay: int) -> str:
    print(f"{name} started")
    await asyncio.sleep(delay)
    print(f"{name} completed")
    return f"{name} result"

async def main() -> None:
    results = await asyncio.gather(
        fetch_data("API 1", 2),
        fetch_data("API 2", 1),
        fetch_data("API 3", 3),
    )
    print(results)

asyncio.run(main())
```

The tasks overlap while waiting. Total time is approximately the longest
delay, plus overhead, rather than the sum of all delays.

### 1.8 What is an Event Loop?

An event loop is the scheduler that manages asynchronous tasks, checks
which tasks are ready to proceed, and resumes them when awaited
operations complete.

A simplified lifecycle:

1.  An event loop starts.
2.  A coroutine is scheduled as a task.
3.  The task runs until it reaches an `await` that cannot complete
    immediately.
4.  The task suspends, allowing another ready task to run.
5.  When the awaited operation completes, the suspended task becomes
    ready again.
6.  The event loop continues until the scheduled work is complete.

In ordinary application code, use `asyncio.run(main())` to run the
top-level coroutine rather than manually managing the event loop.

### 1.9 Synchronous vs Asynchronous Programming

  ---------------------------------------------------------------------
  Synchronous                        Asynchronous
  ---------------------------------- ----------------------------------
  Operations normally proceed in     A coroutine can suspend while
  sequence                           waiting

  A blocking wait holds up the       Other tasks can progress during
  current thread                     asynchronous waits

  Straightforward control flow       Requires understanding coroutines
                                     and event-loop scheduling

  Useful for simple sequential work  Useful for many concurrent I/O
                                     operations
  ---------------------------------------------------------------------

Asynchronous programming is not automatically faster. It is most useful
when the application spends substantial time waiting for I/O and the
libraries being used support asynchronous operations.

### 1.10 What is a Race Condition?

A race condition occurs when the correctness of a result depends on the
timing or interleaving of concurrent operations accessing shared state.

Example: two threads update the same counter.

``` python
import threading

counter = 0

def update_counter() -> None:
    global counter
    for _ in range(100_000):
        counter += 1

thread_one = threading.Thread(target=update_counter)
thread_two = threading.Thread(target=update_counter)

thread_one.start()
thread_two.start()

thread_one.join()
thread_two.join()

print(counter)
```

Do not assume this unsynchronized program is safe. The update is a
read-modify-write operation and concurrent access can cause lost
updates. Exact behaviour can depend on the Python implementation and
runtime.

**Common causes:**

-   Multiple threads modify shared mutable data.
-   A check and a later update are not protected as one operation.
-   Operations occur in an unexpected order.

**Ways to prevent race conditions:**

-   Protect critical sections with locks.
-   Minimize shared mutable state.
-   Use thread-safe communication mechanisms such as `queue.Queue`.
-   Design work so that each thread owns separate data where practical.

### 1.11 What is a Lock?

A lock is a synchronization primitive that controls access to a shared
resource. A thread must acquire the lock before entering the protected
critical section.

``` python
import threading

counter = 0
counter_lock = threading.Lock()

def update_counter() -> None:
    global counter

    for _ in range(100_000):
        with counter_lock:
            counter += 1

thread_one = threading.Thread(target=update_counter)
thread_two = threading.Thread(target=update_counter)

thread_one.start()
thread_two.start()

thread_one.join()
thread_two.join()

print(counter)  # 200000
```

Using `with counter_lock:` ensures the lock is released even if an
exception occurs inside the block.

### 1.12 Locks and Synchronization Tools

Synchronization coordinates concurrent operations and protects shared
resources.

  ---------------------------------------------------------------------
  Tool                               Purpose
  ---------------------------------- ----------------------------------
  `Lock`                             Allows one thread at a time into a
                                     critical section

  `RLock`                            Re-entrant lock; the owning thread
                                     can acquire it more than once

  `Semaphore`                        Limits concurrent access to a
                                     resource

  `Event`                            Signals that a condition or event
                                     has occurred

  `Condition`                        Allows threads to wait for and
                                     notify about a condition

  `Barrier`                          Makes a group of threads wait
                                     until all reach a synchronization
                                     point

  `queue.Queue`                      Provides thread-safe communication
                                     between threads
  ---------------------------------------------------------------------

**Critical section:** The part of code that accesses shared state and
must be protected from conflicting concurrent access.

### 1.13 What is a Deadlock?

A deadlock occurs when two or more threads or processes wait
indefinitely for resources held by one another, so none can proceed.

Example scenario:

-   Thread A acquires Lock 1 and waits for Lock 2.
-   Thread B acquires Lock 2 and waits for Lock 1.
-   Neither thread can continue.

**Common prevention techniques:**

-   Acquire multiple locks in a consistent global order.
-   Keep critical sections short.
-   Avoid acquiring unnecessary locks.
-   Use timeouts where appropriate.
-   Prefer higher-level concurrency primitives when they simplify
    coordination.

### 1.14 What is Thread-Safe Programming?

Thread-safe code behaves correctly when accessed by multiple threads at
the same time.

A program is not automatically thread-safe just because it uses Python.
Shared mutable state needs a deliberate synchronization strategy.

Examples:

-   Protecting a shared account balance during updates.
-   Preventing inventory counts from being corrupted by simultaneous
    purchases.
-   Protecting shared application metrics.
-   Using a thread-safe queue to pass work between producer and consumer
    threads.

**Interview answer:** Thread safety means that code remains correct when
multiple threads access it concurrently. It is commonly achieved through
locks, thread-safe data structures, and reducing shared mutable state.

### 1.15 What is the GIL?

GIL stands for **Global Interpreter Lock**.

In traditional GIL-enabled CPython builds, the GIL allows only one
thread at a time to execute Python bytecode within a given interpreter.
This limits CPU-bound parallel execution by threads in that interpreter.

**Why did CPython historically use the GIL?**

The GIL simplified interpreter-level coordination, including aspects of
memory management and access to Python objects.

**GIL and I/O-bound work:**

When a thread performs certain blocking I/O operations, the interpreter
can release the GIL. Another thread can then run. This is one reason
threading can be useful for I/O-bound work even in traditional CPython.

**GIL and CPU-bound work:**

For pure Python CPU-bound work, threads in a traditional GIL-enabled
interpreter generally do not provide true parallel execution of Python
bytecode. Multiprocessing is often a better option when the workload can
be divided across processes.

**Modern Python note:** Starting with Python 3.13, CPython provides
optional free-threaded builds that can run without the traditional GIL.
These builds are not the default in most installations, and
extension-module compatibility and workload performance must be
considered.

  ---------------------------------------------------------------------
  Workload                           Common approach
  ---------------------------------- ----------------------------------
  Multiple network/API waits         `asyncio` or threading

  Blocking file or database I/O      Threading, or async libraries
                                     where available

  Pure Python CPU-intensive work     Multiprocessing

  Many concurrent network            Often `asyncio`
  connections                        

  Shared state between threads       Synchronization such as locks or
                                     queues
  ---------------------------------------------------------------------

### 1.16 Concurrency Interview Questions

1.  What is concurrency?
2.  What is the difference between concurrency and parallelism?
3.  What is a process, and what is a thread?
4.  What is the difference between threading and multiprocessing?
5.  When would you use threading instead of multiprocessing?
6.  What is asynchronous programming?
7.  What are coroutines?
8.  What do `async` and `await` do?
9.  What is the `asyncio` module?
10. What is an event loop?
11. What is the difference between `asyncio.sleep()` and `time.sleep()`?
12. What is a race condition, and how can you prevent it?
13. What is a critical section?
14. What is a lock? Explain `Lock` vs `RLock`.
15. What is a deadlock, and how can it be prevented?
16. What does thread-safe mean?
17. What is the GIL?
18. How does the GIL affect CPU-bound and I/O-bound tasks?
19. Does multiprocessing share memory in the same way as threading?
20. Does asynchronous programming always make a program faster?

------------------------------------------------------------------------

## 2. Python Type Hints and Code Quality

Type hints and code-quality practices make Python code easier to
understand, maintain, test, and collaborate on. Static type checkers,
linters, and formatters help detect issues before code is deployed.

### 2.1 What are Type Hints?

Type hints are annotations that describe the expected types of
variables, function parameters, and return values.

``` python
def calculate_total(price: float, tax: float) -> float:
    return price + tax

quantity: int = 5
is_active: bool = True
user_name: str = "Kunal"
```

Common built-in types:

  Type      Example
  --------- --------------------------
  `int`     `quantity: int = 10`
  `str`     `name: str = "Kunal"`
  `float`   `price: float = 99.5`
  `bool`    `is_active: bool = True`

**Benefits:**

-   Makes expected inputs and outputs clearer.
-   Improves editor autocomplete and navigation.
-   Helps static type checkers identify potential mistakes.
-   Makes APIs and function contracts easier to understand.

**Important:** Python generally does not enforce type hints at runtime.
Use runtime validation when data must be checked at runtime.

**Interview answer:** Type hints are annotations that describe expected
types for variables, parameters, and return values. They improve
readability and support static analysis, but they do not automatically
enforce types at runtime.

### 2.2 What is the `typing` Module?

The standard-library `typing` module provides tools for describing more
complex types, including `Any`, `Optional`, `Union`, `TypedDict`,
`Protocol`, and generics.

``` python
from typing import Optional

def find_user(user_id: int) -> Optional[str]:
    users = {1: "Kunal", 2: "Amit"}
    return users.get(user_id)
```

Modern Python also supports many built-in annotation forms directly,
such as `list[int]` and `str | None`.

### 2.3 What is `Optional`?

`Optional[T]` means that a value can be either type `T` or `None`. It is
equivalent to `T | None`.

``` python
from typing import Optional

def get_exchange_order(order_id: str) -> Optional[str]:
    orders = {
        "ORD101": "NSE123456",
        "ORD102": "NSE123457",
    }
    return orders.get(order_id)

result = get_exchange_order("ORD101")

if result is None:
    print("Order not found")
else:
    print(result)
```

Use `Optional` when a function may legitimately have no result, such as
a lookup that may not find a record.

### 2.4 What is `Union`?

`Union` means a value can be one of several specified types.

``` python
from typing import Union

def normalize_order_id(order_id: Union[int, str]) -> str:
    return str(order_id)
```

In Python 3.10 and later, use the union operator:

``` python
def normalize_order_id(order_id: int | str) -> str:
    return str(order_id)
```

**Optional vs Union:**

-   `Optional[str]` is equivalent to `str | None`.
-   `Union[int, str]` means either an integer or a string.
-   `Any` is broader and weakens static type checking.

### 2.5 What are `Any` and `None`?

**`Any`:**

`Any` tells static type checkers to permit a value to be treated as any
type. It is useful when the type is genuinely unknown or intentionally
dynamic.

``` python
from typing import Any

response: Any = {"status": "success"}
response = "Unexpected response shape"
```

Using `Any` widely can hide type errors. Prefer a specific type or a
generic type when possible.

**`None`:**

`None` represents the absence of a value. Its type is `NoneType`.

``` python
result = None

if result is None:
    print("No result available")
```

Use `is None` for the standard check. A function annotated with
`-> None` is intended not to return a useful value.

**Interview distinction:** `Any` is a typing construct that relaxes
static checking; `None` is an actual Python value representing no value.

### 2.6 Generic Collection Type Hints: `list[int]` and `dict[str, int]`

Python supports type annotations for collections.

``` python
scores: list[int] = [10, 20, 30]
user_ages: dict[str, int] = {
    "Kunal": 23,
    "Amit": 25,
}
unique_ids: set[int] = {101, 102, 103}
coordinates: tuple[float, float] = (19.07, 72.87)
```

Meaning:

-   `list[int]`: list elements are expected to be integers.
-   `dict[str, int]`: keys are expected to be strings and values
    integers.
-   `set[int]`: set elements are expected to be integers.
-   `tuple[float, float]`: a tuple with two float elements.

Built-in generic syntax such as `list[int]` is supported from Python
3.9. Type annotations do not automatically validate collection contents
at runtime.

### 2.7 What is `TypedDict`?

The correct name is **`TypedDict`**, not `TypeDict`.

`TypedDict` describes the expected keys and value types of a dictionary.
It is useful for dictionaries with a known structure.

``` python
from typing import TypedDict

class Order(TypedDict):
    order_id: str
    quantity: int
    price: float
    status: str

order: Order = {
    "order_id": "ORD101",
    "quantity": 10,
    "price": 125.50,
    "status": "OPEN",
}
```

A static type checker can detect missing required keys and incompatible
value types.

**Important:** `TypedDict` is not runtime validation. Validate untrusted
API or user input separately.

**Interview answer:** `TypedDict` defines the expected structure of a
dictionary by specifying its keys and value types. It helps static type
checkers catch mistakes in structured dictionary data.

### 2.8 What is `Protocol`?

A `Protocol` defines methods or properties that an object is expected to
provide. A class can satisfy a protocol without explicitly inheriting
from it. This is called structural typing.

``` python
from typing import Protocol

class PaymentGateway(Protocol):
    def make_payment(self, amount: float) -> bool:
        ...

class Razorpay:
    def make_payment(self, amount: float) -> bool:
        return True

class PayPal:
    def make_payment(self, amount: float) -> bool:
        return True

def process_payment(
    gateway: PaymentGateway,
    amount: float
) -> bool:
    return gateway.make_payment(amount)

process_payment(Razorpay(), 1000.0)
process_payment(PayPal(), 2000.0)
```

`Razorpay` and `PayPal` do not need to inherit from `PaymentGateway`.
They are compatible because they implement the required method with a
compatible signature.

**Inheritance vs Protocol:**

  ---------------------------------------------------------------------
  Inheritance                        Protocol
  ---------------------------------- ----------------------------------
  Explicit parent-child relationship Describes expected methods and
                                     properties

  Uses nominal typing                Supports structural typing

  Can reuse parent implementation    Primarily specifies an interface

  Requires declared inheritance for  Compatible classes need not
  that relationship                  inherit
  ---------------------------------------------------------------------

A class may explicitly inherit from a Protocol, but it is not required
to do so.

**Interview answer:** Protocol supports structural typing. It allows a
function to accept different objects as long as they provide the
required methods or properties, without requiring a shared parent class.

### 2.9 What are Generic Types and `TypeVar`?

Generics allow functions and classes to work with different data types
while preserving type information.

`TypeVar` creates a type variable that connects related types in an
annotation.

``` python
from typing import TypeVar

T = TypeVar("T")

def get_value(value: T) -> T:
    return value

number = get_value(100)      # inferred as int
message = get_value("Hello") # inferred as str
```

A generic class:

``` python
from typing import Generic, TypeVar

T = TypeVar("T")

class APIResponse(Generic[T]):
    def __init__(self, data: T) -> None:
        self.data = data

number_response = APIResponse[int](200)
text_response = APIResponse[str]("Success")
```

**Interview answer:** Generics allow reusable functions and classes to
support multiple types while preserving relationships between input and
output types. This provides flexibility without discarding static type
safety.

### 2.10 `Any` vs `Generic`

  -----------------------------------------------------------------------
  Feature                 `Any`                   `Generic`
  ----------------------- ----------------------- -----------------------
  Purpose                 Allows effectively      Reuses code across
                          unrestricted typing     types while preserving
                                                  type relationships

  Type information        Weakens useful static   Preserves type
                          checking                information

  Static checking         Many operations are     Type relationships can
                          allowed without         be checked
                          meaningful checks       

  Typical use             Unknown or              Reusable typed
                          intentionally dynamic   functions and classes
                          data                    
  -----------------------------------------------------------------------

**Rule:** Prefer specific types or generics when possible. Use `Any`
only when the type is genuinely unknown or intentionally unrestricted.

### 2.11 What is Static Type Checking?

Static type checking analyses code for type inconsistencies without
executing the program.

Common tools:

-   **MyPy:** Static type checker for Python.
-   **Pyright:** Static type checker developed by Microsoft; commonly
    integrated with editors such as VS Code.

Example:

``` python
quantity: int = 10
quantity = "ten"
```

A static type checker can report that a string is being assigned where
an integer is expected.

**MyPy installation and use:**

``` powershell
py -m pip install mypy
py -m mypy main.py
```

**Pyright:** Install and configure it according to the project's
environment, then run:

``` powershell
pyright
```

**Important distinction:**

-   Python runtime executes the program.
-   Static type checkers analyse type consistency.
-   Type annotations alone do not validate external data at runtime.

### 2.12 What is PEP 8?

PEP stands for **Python Enhancement Proposal**. PEP 8 is the Python
style guide. It defines conventions for writing readable and consistent
Python code.

Common rules:

**1. Indentation:** Use four spaces per indentation level.

``` python
def login():
    username = "Kunal"
    print(username)
```

**2. Variable and function names:** Use `snake_case`.

``` python
user_name = "Kunal"

def calculate_balance():
    pass
```

**3. Class names:** Use `PascalCase`.

``` python
class BankAccount:
    pass
```

**4. Constants:** Use uppercase letters with underscores.

``` python
MAX_RETRY_COUNT = 3
API_TIMEOUT = 30
```

**5. Line length:** PEP 8 recommends a maximum of 79 characters for code
lines and 72 characters for comments and docstrings.

**6. Spacing:** Use spaces around operators and after commas.

``` python
total = price + tax
```

**7. Blank lines:** Use two blank lines around top-level functions and
classes, and one blank line between methods where appropriate.

**8. Imports:** Group imports in this order:

1.  Standard-library imports.
2.  Third-party imports.
3.  Local application imports.

``` python
import datetime

import requests

from my_project.login import LoginPage
```

**Interview answer:** PEP 8 is Python's official style guide. It defines
conventions such as indentation, naming, spacing, imports, and line
length to improve consistency and readability.

### 2.13 Code Formatting Using Black

Black is an opinionated automatic Python code formatter. It standardizes
whitespace, indentation, and line wrapping.

Before formatting:

``` python
def calculate_total(price,tax):
  total=price+tax
  print(  total )
  return total
```

After formatting:

``` python
def calculate_total(price, tax):
    total = price + tax
    print(total)
    return total
```

Install and run:

``` powershell
py -m pip install black

# Format a file
py -m black main.py

# Check formatting without modifying the file
py -m black --check main.py
```

Black formats code; it does not fix logical bugs or prove that a program
is correct.

**Interview answer:** Black is an opinionated Python formatter that
automatically applies a consistent style and reduces manual formatting
work.

### 2.14 Linting Using Ruff

Linting means analysing source code to identify potential mistakes and
code-quality issues, such as unused imports, unused variables, and
problematic patterns.

Ruff is a fast Python linter and formatter.

Install:

``` powershell
py -m pip install ruff
```

Useful commands:

``` powershell
# Find linting issues
py -m ruff check main.py

# Automatically fix supported issues
py -m ruff check --fix main.py

# Format code
py -m ruff format main.py
```

Ruff cannot automatically fix every issue. Review its output and run
tests after applying automatic fixes.

**Black vs Ruff vs Flake8:**

  Tool     Main purpose
  -------- ---------------------------
  Black    Automatic code formatting
  Ruff     Linting and formatting
  Flake8   Linting and style checks

**Interview answer:** Ruff is a fast Python linter that detects
code-quality issues and can automatically fix some of them. It also
provides code formatting.

### 2.15 Clean Code Principles

Clean Code is code that is easy to read, understand, test, debug, and
maintain.

**1. Meaningful names**

Avoid vague names:

``` python
x = 100
```

Prefer:

``` python
stock_price = 100
```

**2. Single Responsibility Principle (SRP)**

A function or class should have one clear responsibility.

``` python
def validate_order(order):
    pass

def calculate_margin(order):
    pass

def place_order(order):
    pass
```

Separate responsibilities instead of putting unrelated operations into
one large function.

**3. Don't Repeat Yourself (DRY)**

Avoid duplicating logic. Extract repeated behaviour into reusable
functions.

``` python
def calculate_tax(price: float) -> float:
    return price * 0.18

tax_one = calculate_tax(100)
tax_two = calculate_tax(200)
```

**4. Keep functions focused**

A function should perform a clear task. Smaller, focused functions are
generally easier to test and maintain.

**5. Handle exceptions specifically**

Prefer catching the exception you expect rather than using a broad,
unexplained `except`.

``` python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero")
```

**6. Avoid unnecessary complexity**

Prefer:

``` python
if is_logged_in:
    print("Welcome")
```

Instead of:

``` python
if is_logged_in == True:
    print("Welcome")
```

**Interview answer:** Clean Code principles include meaningful naming,
small focused functions, DRY, single responsibility, and clear exception
handling. They make software easier to understand, test, and maintain.

### 2.16 Refactoring Techniques

Refactoring means improving the internal structure of existing code
without changing its externally observable behaviour.

**Before refactoring:**

``` python
def calculate_order(price, quantity, tax_rate):
    subtotal = price * quantity
    tax_amount = subtotal * tax_rate / 100
    final_amount = subtotal + tax_amount

    print("Subtotal:", subtotal)
    print("Tax:", tax_amount)
    print("Final amount:", final_amount)

    return final_amount
```

**After refactoring:**

``` python
def calculate_subtotal(price, quantity):
    return price * quantity

def calculate_tax(subtotal, tax_rate):
    return subtotal * tax_rate / 100

def calculate_order(price, quantity, tax_rate):
    subtotal = calculate_subtotal(price, quantity)
    tax_amount = calculate_tax(subtotal, tax_rate)
    return subtotal + tax_amount

def display_order(total):
    print("Final amount:", total)

final_amount = calculate_order(100, 5, 18)
display_order(final_amount)
```

Both versions calculate the same final amount: `590`. The refactored
version separates calculation from display and makes the calculation
functions easier to test.

**Common refactoring techniques:**

  ---------------------------------------------------------------------
  Technique                          Meaning
  ---------------------------------- ----------------------------------
  Extract Method                     Move a block of logic into a
                                     separate function

  Rename Variable                    Replace unclear names with
                                     meaningful names

  Remove Duplication                 Extract repeated logic into
                                     reusable code

  Simplify Conditional               Make complex conditional logic
                                     easier to understand

  Extract Class                      Move related responsibilities into
                                     a separate class

  Replace Magic Numbers              Use named constants instead of
                                     unexplained numeric values
  ---------------------------------------------------------------------

**Interview answer:** Refactoring improves code structure, readability,
and maintainability without changing external behaviour. Tests help
verify that behaviour remains unchanged.

### 2.17 Practical Python Code-Quality Workflow

A practical workflow for a Python project:

1.  Write the required functionality.
2.  Run automated tests using pytest.
3.  Run Ruff lint checks.
4.  Format code using Ruff or Black.
5.  Run static type checking using MyPy or Pyright.
6.  Review the code for clean-code principles.
7.  Refactor duplicated or overly complex logic.
8.  Run tests again to confirm behaviour has not changed.

Example commands:

``` powershell
# Run tests
py -m pytest

# Check linting
py -m ruff check .

# Format code
py -m ruff format .

# Check type annotations
py -m mypy .
```

Use project configuration so the team follows consistent rules. Avoid
running multiple formatters with conflicting configurations.

### 2.18 Type Hints and Code Quality Interview Questions

1.  What are type hints in Python?
2.  Are type hints enforced at runtime?
3.  What is the purpose of the `typing` module?
4.  What is the difference between `Any` and `object`?
5.  What is `None`, and what is its type?
6.  What does `Optional[str]` mean?
7.  What is the difference between `Optional` and `Union`?
8.  What do `list[int]` and `dict[str, int]` represent?
9.  What is `TypedDict`, and does it validate data at runtime?
10. What is a Protocol?
11. What is structural typing?
12. What is the difference between inheritance and Protocol?
13. What are `Generic` and `TypeVar`?
14. What is the difference between `Any` and `Generic`?
15. What is static type checking?
16. What is the difference between MyPy and Pyright?
17. What is PEP 8?
18. What is Black, and why is it used?
19. What is linting?
20. How is Ruff different from Black?
21. What are the DRY and Single Responsibility principles?
22. What is refactoring?
23. How do you verify that refactoring has not changed program
    behaviour?

------------------------------------------------------------------------

## Final Interview Preparation Checklist

### Python Concurrency and Asynchronous Programming

-   [ ] Explain threading and multiprocessing with examples.
-   [ ] Explain concurrency vs parallelism.
-   [ ] Explain asynchronous programming, `async`, and `await`.
-   [ ] Explain `asyncio` and the event loop.
-   [ ] Explain race conditions and deadlocks.
-   [ ] Demonstrate locks and synchronization.
-   [ ] Explain thread-safe programming.
-   [ ] Explain the GIL and its impact on CPU-bound and I/O-bound tasks.

### Python Type Hints and Code Quality

-   [ ] Write function annotations for parameters and return values.
-   [ ] Use `Optional`, `Union`, `Any`, and `None` correctly.
-   [ ] Annotate lists, dictionaries, sets, and tuples.
-   [ ] Define a structured dictionary using `TypedDict`.
-   [ ] Create and use a `Protocol`.
-   [ ] Write a generic function using `TypeVar`.
-   [ ] Run MyPy or Pyright on a Python file.
-   [ ] Apply PEP 8 naming and formatting conventions.
-   [ ] Format code using Black or Ruff.
-   [ ] Run Ruff lint checks and understand its findings.
-   [ ] Refactor a function while preserving its behaviour.
-   [ ] Apply DRY and Single Responsibility principles.

------------------------------------------------------------------------

This repository documents my continuous learning journey in programming,
software development, and Artificial Intelligence. I will keep adding
notes, code examples, and practical projects as I progress.

**Learning by building, experimenting, testing, and solving real-world
problems.**
