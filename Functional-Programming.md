Functional Programming:<br>

Functional Programming| Example
--|--
|Original Data is separate from the mutation(changes) | Ex: x=5<br> x2=2*x<br> Here whenever value is changed we are assigning to a new variable, not changing the oiriginal value <br>
Immutable | Treating variables as immutable Ex: <br>
Functions (first class citizens) are given more privileges than datastructures<br>| Ex: f = lambda x:2x // Sample function which returns variable <br> def foo(bar):<br> &emsp;&emsp;return lambda x: bar(x)*2 // Function which gets function as parameter and returns function back