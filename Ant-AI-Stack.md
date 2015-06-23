This is the formal document describing, as close to the real code structure as one can get in natural language, how ant behavior should work in Formicidae.

Ants are fundamentally simple animals, but their behaviors are anything but simple. To simulate ants properly in a computer program, it must be understood that a relatively simple AI stack must result in sophisticated emergent behaviors. Not all of the behaviors we want to see from our ants will be specifically coded into the AI stack; much should ideally only become evident in the interactions of many, many ants running this stack simultaneously, interacting with each other. Crucially, ants, though often thought of as a superorganism, are fundamentally disconnected from each other! They do not "know" what other ants are thinking at any point in time during the entirety of their little lives; as near as science can tell, there is nothing that it is "like" to be an ant; they have zero internal experience. They are, for all intents and purposes, little machines.

Like all animals, adult ants respond to stimuli in their environment. The purpose of their central nervous systems is to process the stimuli they receive from their various sensors and translate that reception into appropriate actions. To that end, it is productive to enumerate the types of sensors available to real ants, and their uses, even if we are only going to approximate these sensors within the game.

Ant Sensors:

1. Olfactory cells: Ants have a good sense of smell, allowing them to sense the presence of nearby food and moisture. They are especially attuned to pheromones - chemicals secreted by ants in their own colonies, which have profound effects on the behaviors of ants which smell them. 

2. Antennae: Almost all ant species make use of a pair of limbs growing from their heads. These fine-tuned limbs are used to feel the environment around the ant, especially in front of them, and are used to stridulate (rub and tap) the antennae of other ants, to communicate between the two ants. Commonly this is used to determine friend from foe, request trophallaxis (ants can regurgitate the contents of their crops for other ants to consume), or find a body part to latch onto (if in combat).

3. Eyes: Most (but not all) species of ants have eyes - two sets, actually. The first set is the compound eye, which is usually attuned to the visible spectrum of light. Like most other insect compound eyes, it is not capable of strong focus, but rather provides a 360 degree view of objects relatively near the ant. Ants generally do not use these eyes very much; if scent or touch indicates otherwise, they will readily ignore what they see. The primary purpose of their compound eyes is to warn them of imminent danger, although there is some research that indicates they may be used for astrogation and navigation using the position of the sun! They also posses a smaller set of eyes that detect light and dark in a variety of spectra. These are used to help the ant understand whether it is above or underground, whether it is day or night, and to help regulate their circadian rhythm.  

4. Hairs: Ants possess a thin covering of hairs on their carapaces, which are used to communicate a sense of touch on their bodies. These usually serve the purpose of helping an ant navigate in tight areas and evading predators and parasites. 

5. Orientation: Ants do seem to have a sense of gravitational pull; they know if they are on a ceiling vs. a floor, for example. Ants will cling tightly and move more carefully on surfaces where gravity and/or wind, etc. would pull them off, if they have a particular reason to be there (following a scent, for example). Since their terminal velocity is so far below their fatal velocity, however, sometimes ants will willingly let themselves be stripped from their surface by gravity or wind, in order to distribute themselves more widely in foraging efforts.

6. Pedometer: Some ant species keep track of the distance they have traveled (they count their steps away from the colony entrance), which can help them regulate their foraging behaviors. 

7. Magnetism: Some ant species orientate themselves using the magnetic field of the earth, like homing pigeons. 

8. Temperature: Some ant species forage less on hot days to avoid dessication (dying by drying up; ants cannot regulate their body's moisture very well due to the fact that they breathe through a stomata that is always open). It is not clear whether this is emergent behavior or individual. Pheromone trails may evaporate more quickly on hot days, leading to decreases in foraging, but as many foragers do not use pheromones except when returning from a successful expedition, this does not entirely explain the behavior. 

Ant Needs:

On the other end of the equation, ants also have biological needs (internal stimuli). They require food and water (although this is usually obtained by metabolizing moisture from food), rest, and air. All of these may affect an individual ant's reaction to an external stimulus - for example, if an ant finds food and is hungry, it will consume it, but if an ant finds food and is not hungry, it will try to carry it back to the nest externally. 

Colony Needs:

The colony itself doesn't have needs because it is not a thing - it is a unitary system we humans use to conceptualize ant behaviors, but in the context of a game we can think of the colony as being a real thing with real needs, for the purposes of simulation. To survive a colony must maintain its own homeostasis, which consists of the following:

1. Having at least one reproducing queen: Many ant species' non-reproductive castes restrict their allegiance to only one queen (the one which birthed them), but others will sometimes allow multiple queens to coexist in a single nest. The queen creates all other castes through a combination of selective genetic expression and epigenetic factors (how the larvae are treated helps determine the morphology of their genes - their caste, if you will). 

2. Nest: Except for army ants, all ants are sedentary and require a nest. This is usually constructed by worker castes excavating tunnels and chambers into various strata, such as wood, dirt, sand, agar gel, etc. This construct varies in size according to the number of ants comprising the colony that inhabits it - more ants digging means the nest gets bigger faster - but 