The `player.py` file defines the Player class and the attributes common to IAs and human players.
It's an abstract class.

The IA and Human class both inherit from the Player class.

# IA

When we setup the Game object, we create two players which type is determined by the constructor of the `IA` class.
This IAs should redefine the play method of the player.

For now this IAs are implemented :
* [Random](https://github.com/AwAICentrale/AwAI/wiki/Random)
* [Minimax](https://github.com/AwAICentrale/AwAI/wiki/Minimax)
* [Minimax Alpha Béta](https://github.com/AwAICentrale/AwAI/wiki/Minimax-Alpha-Beta)
