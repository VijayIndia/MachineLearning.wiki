Modular Programming:<br>
&emsp;&emsp; i)Its more like util ,where python itself will provide lot of utils to us.<br> 
&emsp;&emsp; ii)If any user-defined util is required , we can create a python file with user-defined functions and reuse those functions in other parts<br>

We needed to have the files created in any of the following locations<br>

File locations|Usage
--|--
Current Directory (In our case Jupiters Current Directory) |
$PYTHONPATH | $PYTHONPATH is a terminal command , but to check the same in python code <br> &emsp;import sys <br> &emsp;print(sys.path) <br>If required folder is not found,To add a file's System path using command <br> &emsp;sys.insert(1,"/Users/vijay/userdefinedlocation")


**Different ways to refer modules :** <br>

Modular Programming|Usage
--|--
import numpy as np<br> import pandas as pd | We use 'as' operator to refer one package for the other
from math import * | All functions in math can be referred without using math.* Ex: sqrt(),... 
userdefinedName = math.sqrt<br> userdefined(10) | Assigning a math.sqrt function with a userdefined name and using it

