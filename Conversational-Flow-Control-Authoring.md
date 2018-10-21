I am in the process of developing a syntax for authoring conversational games. I have a workable system based on XML (SIML) in combination with the platform and some extension tags can produce a game. But there needs to be an easier format for content authors to use and an authoring system that allows play through and testing. I will start to layout a proposed syntax here. 

In the previous abstract I identified several elements defining the conversation:
* Scenes which contain collections of exchanges.
* Intents (single exchanges) containing a collection of possible utterances and a single response.
* Topics which filter what exchanges are active within a scene.
* Facts which represent knowledge acquired through a discussion.
* Coverage which is the need for facts to be know before a scene can proceed. 

In the text below I will be experimenting with a format to express these elements in a way that an author might find more manageable than writing in XML. Comments will be denoted with "//". "..." indicates omitted dialogue.  

Here is an "in work" sample: 
```
// Start of the first scene
// "Scene:" will always start a new scene and will 
// remain in effect until the next Scene: is encountered. 
// FIRSTCONTACT is the name of a special scene that marks 
// the beginning of the conversation. There is no real 
// player input for this scene. 
// The player input will be forced to "FIRSTCONTACT".
// The NPC: tag or N: for short will indicate the result 
// of the exchange. This can contain a combination of text, commands 
// such as Sequential: and directions noted in []. 
// The following NPC: line returns the text response, activates scenes 
// General and Intro, and activates the topic "Drone". 
// In "adds scenes" or "adds topics" the words scene and scenes would
// be interchangeable as would the words topic and topics. 
// One could also remove scenes and topics. 

Scene: FIRSTCONTACT
NPC: Hey, Jailer! That wasn't me! It looked like something hit your drone. [adds scenes General, Intro; adds topic Drone]

// A new scene starts.
// Player: and P: are interchangeable and start every 
// Intent or exchange in the conversation. These represent sample 
// utterances that a player might make. They don't 
// need to be exact matches.   
// The use of the Sequential: tag indicates that the following
// responses would be chosen in sequence each time the input is 
// matched. So if the player asked "who are you" and 
// then "who is this", the first response would be 
// "the same person..." and the last3Days topic would be activated, 
// the second response would be "As in ..." and the theRealMe topic
// would be activated. Other commands like Random, Select, and other 
// conditionals are available in the XML and will need to be 
// specified in the authoring system. 
Scene: Intro 
Player: who is this? | who are you?
NPC:
Sequential: 
The same person I've been for the last 3 days [adds topic last3Days]
As in who is the real me? [adds topic theRealMe]

// this starts a new Intent within the Intro scene.
// The "|" character is a list separator. 
// Multiple P: clauses would also be acceptable.
// Two facts are added if this intent is triggered.
// The fact that the NPC is a prisoner and the 
// fact that their prisonerID is 82938434. This highlights
// the concept that facts have meaning both with their existence
// and by containing a value. A fact could be NPCMerit(good) or NPCMerit(bad). 
// This will require some formalizing of syntax around 
// adding, removing, or setting facts and their values.
Player: what is your name | tell me your name
NPC: you know who I am. I'm prisoner 82938434 [adds topic Prisoner; adds fact prisoner, prisonerID(82938434)]

Player: why did you contact me
NPC: look, i told you i didn't do anything. Banishment is bad enough, I'm certainly not looking for summary execution! [adds topics Banishment,Execution]

Player: I don't know anything about a drone 
Topic: Drone
NPC: that's ridiculous. It's not like I can just dial anyone I want. I type in the communicator, it relays to the drone, and the drone contacts its operator - you. 

P: tell me about the drone | what drone
Topic: Drone
NPC: The surveillance drone that's been circling over my head. my Escort. Your damn killer drone.

Player: why are you a prisoner?
Topic: Prisoner
...

// The Requires: tags below, indicate that two facts would need to exist, 
// prisoner and survivalPack with a value of raft. 
// If prisoner fails, then the CrossRiver~prisoner would 
// be activated (since it was explicitly defined).
// If survivalPack(raft) fails, then an automatically 
// created scene with the P: clauses of CrossRiver and 
// merged with whatever follows "survivalPack(Raft):" as
// the result or NPC: clause.
scene: CrossRiver
requires: prisoner 
requires: survivalPack(Raft):shouldn't we check the survival kit first?
P: You must swim across the river. | cross river
N: The current is too strong.
... 

scene: CrossRiver~prisoner
P: You must swim across the river. | cross river
N: Who made you the boss of me?
p: what's your name
n: Prisoner 82938434. Okay, so what do you want me to do? [adds topic Prisoner; adds fact prisoner, prisonerID(82938434)]


...

```
