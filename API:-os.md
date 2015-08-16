# OS API
**Table name:** os<br>
**Related to:**<br>

Note
----

```os.clock()```, ```os.execute()```, ```os.getenv()```, ```os.setenv()``` and ```os.setlocale()``` are not present, because they can't be used on a N3DS.

Main functions
--------------

```os.exit([boolean:code [, boolean:close]])```: Terminate the program and return to the home menu. ```code``` and ```close``` are dummy arguments.

```number:version = os.getFirmVersion()```: Return the version of the firmware.

```number:version = os.getKernelVersion()```: Return the version of the kernel.

News
----

```os.news.init()```: Initialize the news system.

```os.news.notification(string:title, string:message, string:imagedata [, boolean:jpeg])```: Send a notification to the user via the notification system. It ```jpeg``` is ```true```, ```imagedata```  should be the content of a jpeg file; otherwise, it should be raw GPU image data. Please, don't spam it. That's bad. Really.

```os.news.shutdown()```: Disable the news system.

User (NYI by ctrulib)
---------------------

```string:username = os.user.getUsername()```: Return the user name.