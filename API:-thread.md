# Thread API
**Table name:** thread<br>
**Related to:** threads managing.

Note
----

Threads are not coroutines. Threads run simultaneously, coroutines don't.

Main functions
--------------

```thread:thread = thread.create(coroutine:entryPoint)```: Create a new thread with the coroutine ```entryPoint```.

```thread``` object
-------------------

```thread:exit()```: Terminate the thread.

```thread:sleep(number:time)```: Sleep the thread for ```time``` nano seconds.

```number:priority = thread:getPriority()```: Get the priority of the thread.

```thread:setPriority(number:priority)```: Set the priority of the thread.

```number:id = thread:getId()```: Return the ID of the thread.

CPU time managing
-----------------

```number:percentage = thread.getApplicationCpuTimeLimit()```: Return the maximum CPU time of the system core usable by the application. Default is ```0```, until you set it with the function below.

```thread.setApplicationCpuTimeLimit(number:percentage)```: Define the maximum CPU time of the system core usable by the application. ```percentage``` must be between ```5``` and ```80```.