## Introduction

The `Timer` class is a tool designed to measure the execution time of code blocks in Python, offering a practical and precise way to evaluate the performance of different parts of an application. It is particularly useful in development scenarios where efficiency and speed are critical, such as in high-performance systems or code optimization processes.

<br></br>

## Implementation and Initial Use

To implement the **Timer** class in your project, you should start by importing it from the PTymer module:

```python
from PTymer import Timer
```

With the class imported, you can create an instance of Timer:

```python
my_timer = Timer()
```

This instance is now ready to be started and used to measure the execution time of any code block.

<br></br>

## Objectives and Benefits

The purpose of the Timer class is to provide an intuitive interface for timing operations. This is essential for:

- Identifying performance bottlenecks.
- Comparing the efficiency of different algorithms.
- Monitoring API response times.
- Performing code benchmarking.

<br></br>

## Parameters and Customization

The Timer class accepts one parameter that allow customization according to the user's needs:

- `visibility`: A boolean flag for the Timer, defines whether there will be visible output from the class steps. It is set to `False` by default.

Example of use with these parameters:
```python
my_timer = Timer(visibility=True)
```

<br></br>

## Time Management and Marking Functions

The Timer class offers functions to start, stop, and mark specific times during execution:

- `start()`: Starts the Timer.
- `stop()`: Stops the Timer and returns the elapsed time.
- `restart():` It cleans Timer's marks and reset the starting time.
- `mark(str)`: Marks a specific point in time without stopping the Timer. Can include an optional observation string for that mark.
    - If visibility is enabled, mark method will print the elapsed time and the time diff since the last mark made

Example usage of the functions:

```python
my_timer = Timer(visibility=True)
my_timer.start()
# Code to be timed
my_timer.mark('First mark!')  # Marks a point in time
# More code
my_timer.stop()  # Stops the Timer and returns the total time
```

<br></br>

## Post-initialized Attributes
Once started, you can access these values:
- `status`: A boolean value representing the current mode. Returns True if active or False if inactive
- `current_time`: An object of type **timedelta** with the elapsed time since the Timer started
- `marks`: Returns a list with the marks made, containing the time and the note, if any ([**timedelta**, **str**])

<br></br>

## Context Managers and Decorators

One of the most powerful features of the Timer class is its flexibility and ability to also function as a context manager, allowing the use of the `with` syntax for automatic time management:

```python
with Timer() as t:
    # Code whose execution time will be measured
    pass
```

Additionally, the Timer class can be used as a decorator, allowing you to measure the execution time of functions with a simple annotation:

```python
@Timer(visibility=True)
def my_function():
    # Function whose execution time will be measured
    pass
```

When dealing with context managers or decorators, the use of the `start()` and `stop()` methods becomes unnecessary.

<br></br>

## Comparisons and Real-world Impact

The `Timer` class is a robust tool for runtime performance analysis. In a real development environment, it becomes indispensable for comparative evaluation of different approaches or implementations of the same process. This is particularly useful in situations where multiple solutions are possible and a decision must be made based on reliable performance metrics.

### Comparative Analysis with Timer

Imagine you're working on a data processing system and have several sorting functions. Each function has its own advantages and disadvantages depending on the type and size of the data. With the `Timer` class, you can perform performance tests for each function and collect accurate data on execution time, which is crucial for choosing the most efficient function for your specific case.

### Use of Markings

In addition to simply timing the total duration of a process, the `Timer` class offers the functionality of markings, which allows you to record multiple time points during the execution of a code block. This is extremely useful for understanding how time is distributed among different sections of a process.

### Practical Example with Timer and mark()

Let's look at a practical example of using the `Timer` class and the `mark()` function to compare two sorting functions:

```python
from ptymer import Timer
from random import randint

# Two hypothetical sorting functions
def quick_sort(lst):
    if len(lst) <= 1:
        return lst
    pivot = lst[len(lst) // 2]
    left = [x for x in lst if x < pivot]
    middle = [x for x in lst if x == pivot]
    right = [x for x in lst if x > pivot]
    return quick_sort(left) + middle + quick_sort(right)

def bubble_sort(lst):
    n = len(lst)
    for i in range(n):
        for j in range(0, n-i-1):
            if lst[j] > lst[j+1]:
                lst[j], lst[j+1] = lst[j+1], lst[j]
    return lst

# List of data to be sorted
data = [randint(1,1000000) for x in range(0,10000)]

# Instantiating the Timer
with Timer(visibility=True) as comparison_timer:
    # Testing quick sort
    quick_sort(data.copy())
    comparison_timer.mark(observ="QuickSort")

    # Testing bubble sort
    bubble_sort(data)
    comparison_timer.mark(observ="BubbleSort")
```

In this example, the `Timer` class is used to measure the execution time of two sorting functions. The `mark()` functions are used to record the time after the completion of each function, allowing for a direct comparison of execution times.

The use of the `Timer` class and `mark()` markings can have a significant impact on the development of real projects. By providing precise performance data, developers can make informed choices about which algorithms or methods are most suitable for their specific needs. This not only improves code efficiency but can also lead to a better user experience, with faster response times and more efficient use of system resources.