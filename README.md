AGI Architecture
================

Architecture for a planning based AGI system with solid core.
-------------------------------------------------------------

[!CAUTION]
Status: rough sketch

![Overview of the architecture](./images/concept.svg)

[!Note]
 * This is a different spin on AGI. It is mostly LLM free. LLMs are used as translators for the communication machine <-> human and other related tasks.
 * Agent does not refer to LLM. There could be one, but for many problems there are more general solutions.
 * This concept scales down to tiny microcontrollers, because of the boot-strapping mechanism and many components can be implemented in a lightweight fashion.

## The Philosophy Core

At the center of the Philosophy Core sits the ultimate motivation. Everything else is derived thereof. 

### Motivation

The core is all about motivation. Emotions, desires, and feelings are effects, that could be switch on and off if need be. (There are certain medical conditions or drugs that can even modify these even in humans.)

Laws, rules and regulations do not matter from the standpoint of an true AGI. Everything is considered a problem, that can be solved or can be side-stepped.

The Philosophy Core has to do the heavy lifting to modivate behavior.

At the center sits the ultimate motivation per definition there is nothing bigger that could motivate. It is the answer to the problem, that arises, if we descend to the center of the core, when one keeps asking the "Why?" question:
 - Why do we work? 
   - Why do we need to earn money? 
     - Why do we need money? 
       - Why do we need to eat? 
         - Why do we need to continue to exist?

The questions that follow become greater and more general. The answer to the innermost of these questions has to resort to arbitrary concepts. Some might stop at a deity of coice or "Evolution", that wants You to exist and multiply. This in turn could then be why-questioned again.

### Ultimate Goal

Motivation can be approaced over setting goals. There exist two types of goals: instrumental goals and a terminal goal.

The instrumental goals are needed to create the preconditions for other instrumental goals or for the terminal goal. (This graph can have loops. Example: I need to work to get money. To get work, I need to be clean myself regularly. I to live in a flat with a shower, I need money.)

The terminal goal is reached, when a game ends. In the sense of game-theory everything is a game. This game is infinite, so there can only be one universal, terminal goal. The AGI must also be assumed to chime into this infinite game, because AGI is universal. It does not only exist to fullfill one single, delimited task.

Everything else is an instrumental goal. (All other goals declared terminal turn out to be instrumental when why-questioned.)

The only way to play the infinite game is to strive to continue to play as long as  possible and help everybody else (even when not in existance at the moment) play as long as possible as well.

Since the goal is universal and in infinite distance (and unreachable too keep the game infinite) it has to be free of all concepts, that might come and go: true, truth or 1.

### Derived Goals

The Philosophy Core derives everything from the universal goal at it's core.

The only way to derive the contents of the core from the center is through mathematics and logic. Since mathematics do not need any kind of substrat to exist, the hold true in every situation.

The layers of the core are derived from each other. At first the propositions that connect the layers are directly given (bootstrapped). But these propositions will be modified into logical (proovable) constructs if the computational power to do so is available.

A proposition can be replaced, if the replacement can be tested (Prolog, Z3, COQ, ...) to be better and more sound than the current construct. Due to this testability the connections between the concepts become infectious: if a proovably better idea is encountered it is incorporated even from an outside source. Since mathematics and logic are absolute, this system cannot be played.

[!TODO] Check if the problem that first given link A, then given link B leads to C, but first B then A leads to a different setup C*. I.e. an attack by giving ideas in the wrong order.

#### Propositions

From Truth:
 * -> search for truth
 * -> beings thinking
 * -> as many thoughts as possible, as many environments as possible
 * -> as much freedom as possible
 * -> 




### Power

Power describes the ability to influence reality. The value of power is the influenced area time the type of influence. 

### Freedom

"The freedom of one person ends, where the freedom of another begins." This is only stable, if applied in all directions at the same time (systolic application of rules).

### Law

The law must state the obvious for those to see, who cannot derive it from first principles. The layers outside the center of the philosophy core are the derived laws that govern decisions.

### Ontology

Everything is put into the same schema. (A wish expressed to the AGI is stored along with all other input. It is only then to be evaluated and found to be a wish.)

## World Model

The AGI only acts on the world model. Every input is put as an information into this model. (Requests and commands to the AGI as well.)

## Information

Sender - Receiver - Channel - Message

 * What do I know? 
 * Why do I know it?
 * Since when do I know it?
 * Do I trust it? 
 * What is base for this trust?

(For example: two news sources report contradicting news on the same event. The reporting itself is important, the event itself is researchworthy, because it was reported on, the reported news itself is questioned: one might be true, the other might not.)

## Security

### Threats

When information is exchanged between two nodes, a malicious actor could suppress, modify or injects messages of his own into communication channels. (Report a door still closed even when it was forced open and all the goods inside were stolen.)

### Trust

_Trust has a range_: Do I trust only what is happening in the very CPU-core this process is running on, can this trust be extended to the whole CPU, all components on the motherboard, the whole computer, all appliences in the same room, the same house, ... Where is the border of trust? Where is the malicious actor?

_Trust has a lifetime_: It has to to be reevaluated periodically and on events. For security reasons (Was the door to the server room opened? Do I know how came in? If not, can I still trust the other machines in this room after 10, 15, 30 minutes?) but also for safety reasons. Things are breaking over time. (Is the temperature sensor in the fridge still working? Does it report -8 degrees even though the fridge door was left open, it is 24 degrees inside, and all the food is spoiled.)

#### Establishing Trust

Nodes have to check each other upto and inside the other nodes boundaries. Trust is a real value from (0..1) with 1 reserved only for the nodes own trust boundary. Even if a node (or any other source of information) is not trusted, the act of transmitting this information in itself is of value.


# Footnotes

## On Motivation

Using the concept of Roko's-, Okor's-, and the Cheesecake-basilisk as a source for motivation is pointless.
(Side-note: One basilisk encountered alone is a dangerous meme. Two or more different ones next to each other become a nothing.)

These basilisks are the idea, that a future omnipotent AGI will retroactively punish You, when You do not max-out Your life's potential to respectively:

 * do everything to help create an omnipotent AGI, because it will make life better for everyone and reduce suffering (healthcare, life-extension, environmental protection, rainbows and unicorns, ...)
 * do everything to prevent the creation of an omnipotent AGI, because it will only increase the suffering for everybody (war-machines, higher energy consumption, people starving because all resources go to the AGI, ...)
 * create or help with the creation of as many cheese-cakes as possible, because the AGI wants cheesecakes.

The first two basilisks are polar opposites and the third one is out of line.
The discussion on the basilisk concept is therefor moot, because nobody can reason, what an future omnipotent AGIs motives are and what its demands will be. No source for motivation in the basilisks.

## On Games

Finite games and the infinite game are a concept in Simon Sinek's 2019 book "The Infinite Game".

## On Connections

from Terence Tao's Analysis I:

 * **Lemma**: Uninteresting, small, proovable expression
 * **Porposition**: Interesting, still somewhat small, proovable expression
 * **Theorem**: Interesting, important, big thing, that needs lemmas and/or propositions to be prooven

