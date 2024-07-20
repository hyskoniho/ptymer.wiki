## Introduction

The `Alarm()` is a class that functions as an alarm, allowing the user to define a collection of times at which specific actions will be executed, also operating in parallelism.

<br></br>

## Implementation and Initial Use

To implement the **Alarm** class in your project, you should start by importing it from the PTymer module:

```python
from PTymer import Alarm
```

With the class imported, you can create an instance of Alarm:

```python
my_alarm = Alarm()
```

This instance is now ready to be started and used to execute its target in expected schedules

<br></br>

## Objectives and Benefits

The purpose of the Alarm class is to provide an intuitive interface for time-based operations and scheduling. This is essential for:

- Scheduling the execution of functions or tasks.
- Automating tests or other recurring operations.
- Executing actions at specific times.
- Managing tasks that need to be executed at specific times.

<br></br>

## Parameters and Customization

The Alarm class receives the following parameters:

- `visibility`: A boolean flag for the Alarm, defines whether there will be visible output from the class steps. It is set to `False` by default.
- `schedules`: A **list** containing the times, as **strings** or **datetime** objects, when the alarm will be triggered.
- `target`: The function to be executed when the alarm is triggered.
- `args`: A **tuple** containing arguments for the alarm function.
- `keep_schedules`: A **boolean** parameter that determines whether the alarm will remove the times from the list after action or persistently keep them.

Example of use with these parameters:
```python
my_timer = Alarm(schedules=['10:00:00', '12:30:00'], target=print, args=('Hello World!',), visibility=True)
```

<br></br>

## Functions and Usage

The Alarm class only offers functions to start and stop:

- `start()`: Starts the Alarm.
- `stop()`: Stops the Alarm.
- `wait()`: Freezes the main process while waiting for the Alarm process to terminate.


Simple usage of the functions:

```python
my_alarm = Alarm(schedules=['10:00:00'], visibility=True)
my_alarm.start(visibility=True)
# Your code here
my_timer.stop()  # Stops the Alarm
```

Additionally, your code can be kept on standby to only perform scheduled actions. The main process will remain active as long as there are alarms in the list, although it acts asynchronously with the Alarm.

<br></br>

## Post-initialized Attributes
Once started, you can access these values:

- `status`: Returns a **boolean** value according to its status.
- `pid`: Returns an **int** value related to the parallel process identifier.

<br></br>

## Parallelism
Don't forget to protect the execution of your code when dealing with the parallel processing of the multiprocessing:

```python
def foo():
    print('foo')
if __name__ == '__main__':
    foo()
    # instantiate Alarm here
    # rest of your code
```
You can read more about the effects of parallelism [here](https://github.com/hyskoniho/ptymer/wiki/Handling-Parallelism).

<br></br>

## Real-world Impact

The `Alarm` class is an effective tool for time-based scheduling and scheduled execution of functions. In a real development environment, it becomes crucial for scheduling tests or executing functions at specific times. This is particularly useful in situations where multiple tasks need to be executed at different times and decisions need to be made based on reliable timing.

### Uses and Analysis with Alarm

The `Alarm` class has a wide range of practical applications and can have a significant impact in various real-world scenarios. Here are some examples:

- Automated Testing: In software development environments, the `Alarm` class can be used to schedule the execution of automated tests. This can help ensure that code is regularly tested, aiding in identifying and fixing bugs more quickly.
- Scheduled Function Execution: Suppose you are developing a home automation system to turn on the lights in your house every day at 6 PM. With the `Alarm` class, you can easily schedule this task. Simply set an alarm for 6 PM and associate it with a function that turns on the lights.
- Resource Management: In high-performance computing systems, the `Alarm` class can be used to manage resource usage. For example, it can be used to schedule the execution of resource-intensive tasks during periods of low demand, helping to optimize resource usage.

### Practical Example with Alarm and mark()

Let's look at a practical example of using the `Alarm` class: 

```python
import smtplib
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
from ptymer import Alarm
import datetime

def send_email():
    # Email server configuration
    server = smtplib.SMTP('smtp.gmail.com', 587)
    server.starttls()

    # Login credentials for the email server
    server.login("your_email@example.com", "your_password")

    # Creating the message
    msg = MIMEMultipart()
    msg['From'] = "your_email@example.com"
    msg['To'] = "recipient@example.com"
    msg['Subject'] = "Subject line"
    body = "Email body text"
    msg.attach(MIMEText(body, 'plain'))

    # Sending the email
    text = msg.as_string()
    server.sendmail("your_email@example.com", "recipient@example.com", text)
    server.quit()

# Creating an instance of the Alarm class
alarm_time = datetime.time(18, 0)  # Sets the alarm for 6:00 PM
my_alarm = Alarm(schedules=[alarm_time], target=send_email, persist=True)

# Starting the alarm
my_alarm.start()
```

This example sets up an alarm using the `Alarm` class to send an email at a specified time (in this case, 6:00 PM). Adjust the email server configuration, credentials and additional info.