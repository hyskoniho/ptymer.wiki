## Introduction

The `HourGlass()` is a class that functions as a countdown timer, allowing users to create a timer that can be configured, controlled, and used to perform specific actions after a certain period of time. Its main feature is the use of parallelism for uninterrupted counting.

<br></br>

## Implementation and Initial Use

To implement the **HourGlass** class in your project, you should start by importing it from the PTymer module:

```python
from PTymer import HourGlass
```

With the class imported, you can create an instance of HourGlass:

```python
my_hg = HourGlass()
```

Before starting the countdown, you must pay attention to its parameters. 

<br></br>

## Parameters and Customization

The HourGlass class accepts a few parameters that allow customization according to the user's needs and preferences. The parameters are as follows:

- `visibility`: A **boolean** flag for the HourGlass, defines whether there will be visible output from the class steps. It is set to `False` by default.
- `seconds`: Can be int or float and defines the total time of the timer.
- `target`: Represents the function to be executed at the end of the countdown.
- `args`: If a function is to be executed at the end of the countdown, this parameter should contain a **tuple** with the arguments.
- `persist`: A **boolean** parameter that determines if the timer should continue running if the main code terminates (either expectedly or unexpectedly). By default, it is set to `False`.

Example of use with these parameters:
```python
my_hg = HourGlass(seconds=60, visibility=True, target=print, args=('Hello World!',), persist=True)
```

<br></br>

## Parallelism

Don't forget to protect the execution of your code when dealing with the parallel processing of the `multiprocessing`:
```python
def foo():
    print('foo')
if __name__ == '__main__':
    foo()
    # rest of your code here
```
You can read more about the effects of parallelism [here](https://github.com/hyskoniho/ptymer/wiki/Handling-Parallelism).

<br></br>

## Time Management and Exhibition Functions

The HourGlass class offers functions to start, stop, and mark specific times during execution:

- `start()`: Starts the HourGlass.
- `stop()`: Stops the HourGlass.
- `get_pid()`: Returns an int value related to the parallel process identifier.
- `remaining_time()`: Returns a string in the format HH:MM:SS.ms of the remaining time.
- `remaining_seconds()`: Returns an int with the remaining time converted to seconds.
- `is_active()`: Returns a boolean value according to its status.

Example usage of the functions:

```python
my_hg = HourGlass(seconds=60, visibility=True)
my_hg.start()
# Code to be timed
secs = my_hg.remaining_seconds()  # Time in seconds
time = my_hg.remaining_time()  # Time in datetime.time format
pid = my_hg.get_pid()  # PID of the parallel process for control
# More code
my_hg.stop()  # Stops the HourGlass and returns the total time
```

<br></br>

## Comparisons and Real-world Impact

The `HourGlass` class allows developers and project managers to monitor the duration of various operations, ensuring that each segment of work is completed within the allocated time frame. By providing a visual and programmable representation of time, it aids in optimizing workflows, enhancing productivity, and maintaining a disciplined schedule.

### When should I use HourGlass?
You can use HourGlass in the following situations:
- Limiting the execution time of certain functions or processes
- Controlling session or user access time
- Setting wait intervals in API requests or other interactions

### Practical Example with HourGlass

Let's take a look at a practical example of applying HourGlass:

```python
import multiprocessing
import psutil
from ptymer import HourGlass

def process_large_data():
    # Simulate a long-running data processing task
    limit = 10**100
    total_sum = 0
    for i in range(1, limit + 1):
        total_sum += i**2
    print(f"The sum of squares up to {limit} is {total_sum}")

def timeout_data(pid):
    # Kills data process
    print('Timeout on data processing! Aborting...')
    process = psutil.Process(pid)
    process.terminate()

if __name__ == "__main__":
    # Start the data processing in a separate process
    data_process = multiprocessing.Process(target=process_large_data)
    data_process.start()
    
    # Get the PID of the data process
    data_process_pid = data_process.pid

    # Initialize the HourGlass with 30 seconds
    hourglass = HourGlass(seconds=30, target=timeout_data, args=(data_process_pid,))
    
    # Start the HourGlass timer
    hourglass.start()
    
    # Wait for the data process to complete or be terminated by the HourGlass
    data_process.join()
```

In this example, the `HourGlass` class is used to limit the execution time of the data processing function to 30 seconds and, upon exceeding this limit, terminate it.
