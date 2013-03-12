### In-game time

Time is discrete, but has enough granularity for any practical
purpose and then some more. The smallest unit of time is Clip.
This is the minimal time that passes between screen frames,
all actions begin at a Clip's start and dungeon time is incremented
clip by clip.

A few clips make a Turn, which represents half a second of real time
and is enough for an ordinary actor to move one tile. UI communicates
time to the player in Turns or real time units, never in Clips.

The dungeon as a whole has a time counter and each level has a totally
independent time counter (but Clips and Turns have the same length
everywhere). If the the time of a level is not incremented while
the dungeon time is, the level is called a frozen level.

### Frozen levels

Each Clip, the server determines which factions are still in the game
and which of them have elected leaders. (A faction can be in the game,
but have no actors alive, e.g., a monster faction, before the first
monster is spawned. However, an invariant holds that a faction with
any actors alive cannot be leaderless.) Each level that has no leader
on it is a frozen level.

No actions happen on a frozen level, but it can be displayed and inspected.
A frozen level can be thawed at any time, according to the game rules,
and then the time starts to flow from the point it stopped flowing
previously (it's not rewound in any way). Common causes of a level thaw
are a leader ascending or descending to the level, an actor of an actor-less
faction spawned on the level or a leader change to an actor on the level.

### Move sequence

For each non-frozen level, that is one with at least one leader on it,
the server independently initiates a move sequence involving all actors
on the level (regardless if their faction has a leader on the level or not).
Such a move sequence is performed each Clip for as long as the level
remains not frozen. Each move sequence is ended with incrementing
the time of the level by one Clip. When move sequences are completed
for all non-frozen levels, the time of the dungeon is incremented by one Clip.

All actors on a level with their age less or equal to the level time
move in a sequence. If an actor is out of hit point, he dies.
Otherwise, if an actor belongs to a faction controlled by a human player
and the actor takes orders directly from the player (this is the case
only for the faction leader, most of the time), server queries
the human player client for an order to perform. Otherwise, the server
queries the human player or computer player AI client for an order.

### Server and clients

The game server knows the full game state, but does not know
the extent of this knowledge accumulated by the clients.
Clients are free to remember or forget game information in whichever
way they like, e.g., to remember last seen actor position or not,
or to guess item identity based on their best knowledge or wait
until the identity is fully confirmed by the server (WIP).
However, the server knows the Field of View of each client
and uses the knowledge (together with other factors) to decided
if a client notices a game state change or not.

A faction controlled by a human player needs two clients to operate.
One is the UI client that takes order for the faction leader from the
human behind the wheel. The other is an AI client that gives orders
to the other faction's actors (including missiles). The AI client
is started and operated by the server, so that the human player can't
cheat and micromanage his actors. A faction controlled by a computer
player has only the AI client, which controls all actors, including
the leader.

Clients never communicate between themselves. All conversations
are initiated the server and involve on client at a time. In the future
clients will be allowed to send their orders in advance within
the same Clip (or possibly within some larger time period),
to reduce the time spent waiting for other players (WIP).

### Single move protocol

The server asks a client (AI client or UI client) to send it an order
for a given actor, by sending an appropriate client command.
The client sends back a server command, that is, a description
of the desired move. The server interprets that order in the context
of the current game state. E.g., moving north may imply attacking an actor,
if there's any in the path, which may be unknown to the client, e.g.,
if the moving actor is blind or the attacked actor is invisible.

The server generates a list of atomic commands that represent the effects
of the move on the game state. The server sends each command to the clients
that perceive it (which may or may not include the client that sent
the original order). In the process of determining where to send
the atomic command, the server (most of the time) executes the atomic
command on its own copy of the game state, potentially changing
the Field of View of actors or otherwise affecting their ability
to perceive the command.

Each client that receives an atomic command performs it (most of the time)
on its own copy of the game state and analyzes the outcome (for future
use of the AI algorithm or to present it via UI). The client may also
store the received atomic command to enable undo/redo/replay (WIP).

### Atomic commands and undo

The atomic commands that the server uses to communicate game state changes
to the clients are more or less just a notation for (a subset of)
compressed (minimal or close to) difference sets between game states.
Additionally they carry some intentional information, that is who and how
made the state change. The intentional aspect can be used by UI and game logic
(e.g., to hide some state changes from the players that were not
directly involved and so wouldn't know where to look).

Just as the text patch files produces by the diff utility, atomic commands
are reversible. Consequently, if all atomic commands are preserved,
the game has unlimited undo. Similarly to text patches, an atomic command
can be applied in many contexts, though sometimes with a degree of 'fuzz',
which can be used to detect internal inconsistencies.
There is plenty of uses for he ability to rewind game state back
and forth at will (WIP), but even unused, the feature constitutes
a powerful constraint, guiding the design of the engine and of new commands.






