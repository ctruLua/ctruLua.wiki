# Thread API
**Table name:** thread<br>
**Related to:** threads managing.

Note
----

Threads are not coroutines. Threads run simultaneously, coroutines don't.

Main functions
--------------

```thread:thread = thread.create(coroutine:entryPoint)```: create a new thread with the coroutine ```entryPoint```.

```thread``` object functions
-----------------------

```:exit()```: terminate the thread.

```:sleep(number:time)```: sleep the thread for ```time``` nano seconds.