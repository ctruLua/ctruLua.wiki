# OS API
**Table name:** os<br>
**Related to:**<br>

Note
----

```os.clock()```, ```os.execute()```, ```os.getenv()```, ```os.setenv()``` and ```os.setlocale()``` are not present, because they can't be used on a N3DS.

Main functions
--------------

```os.exit([boolean:code [, boolean:close]])```: Terminate the program and return to the home menu. ```code``` and ```close``` are dummy arguments.

`boolean:run = os.run()`: return whether or not the program should continue (`false` if it should exit).