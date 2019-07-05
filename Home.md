Welcome to the AwAI wiki!
The AwAI project is an implementation of the awale game (Abapapa version). It's goal is to be an application that's will be deployed on web platform. We focus here on the IA part and our goal is to create several versions of IAs that will be able to fight each other.
For now, we implemented a classical IA based on the minimax algorithm and we implemented the alpha beta IA.

The code has to be understood as three distinct part :
* the [engine](https://github.com/AwAICentrale/AwAI/wiki/Engine)
* the [IAs](https://github.com/AwAICentrale/AwAI/wiki/Player)
* the [GUI](https://github.com/AwAICentrale/AwAI/wiki/GUI)

# Get started

you can try :

``` python3
from tests import *
t = Test("alea", "alea", 10)
t.run()
print(t.stat)
```
# How to add AIs to the code

# How to add gains to minimax or alphabeta