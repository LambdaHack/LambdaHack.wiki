**LambdaHack** is a [Haskell] [1] game engine library 
for [roguelike] [2] games of arbitrary theme, size and complexity.
This wiki is for sharing [[design ideas]] and blueprints at any stage of implementation as well as arbitrarily vague [[wild ideas]]. Concrete feature requests and any bug reports are best submitted using the [[Issues interface| https://github.com/kosmikus/LambdaHack/issues]] or the bug tracker of the relevant game.

When completed, LambdaHack will let you specify content to be procedurally generated,
define the AI behaviour on top of the generic content-independent rules,
override any of the generic engine components and compile a ready-to-play
game binary, using either the supplied or a custom-made main loop.
Long-term goals for LambdaHack include support for tactical squad combat,
in-game content creation, auto-balancing and persistent content modification
based on player behaviour.

The engine comes with a sample code for a little dungeon crawler,
called LambdaHack and described in PLAYING.md. The engine and the example
game are bundled together in a single [Hackage] [3] package.
You are welcome to create your own game by modifying the sample game
and the engine code, but please consider eventually splitting your changes
into a separate Hackage package that depends on the upstream library,
to help us exchange ideas and share improvements to the common code.
There is at least one more game using the LambdaHack library on Hackage,
a near-future Sci-Fi game called [Allure of the Stars] [4].

*Legal small print: The game is released under [[BSD3|http://www.opensource.org/licenses/BSD-3-Clause]]. Please contribute to this wiki or the source code repository only if you irrevocably agree to release your contributions under the BSD3 license. If you don't agree, please use the Issues interface instead. All kinds of contributions are [[gratefully welcome|https://github.com/kosmikus/LambdaHack/blob/master/CREDITS]].*

[1]: http://www.haskell.org/
[2]: http://roguebasin.roguelikedevelopment.org/index.php?title=Berlin_Interpretation
[3]: http://hackage.haskell.org/package/LambdaHack
[4]: http://hackage.haskell.org/package/Allure
[5]: http://github.com/kosmikus/LambdaHack
