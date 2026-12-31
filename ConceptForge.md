# Concept Forge
*Make imagination computational.*

We can imagine a world from a few sentences and fundamentally change it with a few more. In game development, the more of a world we've built, the harder it becomes to change it.

Concept Forge is a research project aimed at bringing the flexibility of human imagination to the way we create and work with digital worlds.

# Overview

## Motivation

<div>
<svg xmlns="http://www.w3.org/2000/svg" width="680" height="428" viewBox="0 0 340 214" font-family="Arial, sans-serif">
<text x="12" y="15" font-size="11" font-weight="600" fill="currentColor">Remaining design freedom</text>
<path d="M30 30 V172 H325" stroke="currentColor" stroke-opacity=".4" fill="none"/>
<path d="M30 60 H325" stroke="currentColor" stroke-opacity=".08" stroke-dasharray="3 4"/>
<path d="M30 95 H325" stroke="currentColor" stroke-opacity=".08" stroke-dasharray="3 4"/>
<path d="M30 130 H325" stroke="currentColor" stroke-opacity=".08" stroke-dasharray="3 4"/>
<path d="M30 37 C95 38 135 50 190 58 S271 79 319 104" stroke="#0d9488" stroke-width="2.5" fill="none"/>
<path d="M30 37 C78 62 100 104 154 129 S250 156 319 164" stroke="#d97706" stroke-width="2.5" fill="none"/>
<text x="188" y="46" font-size="11" fill="#0d9488">Deferred commitment</text>
<text x="159" y="122" font-size="11" fill="#d97706">Early commitment</text>
<text x="30" y="188" font-size="10" fill="currentColor" opacity=".7">Prototype</text>
<text x="325" y="188" font-size="10" fill="currentColor" text-anchor="end" opacity=".7">Mature project</text>
<text x="178" y="207" font-size="10" fill="currentColor" text-anchor="middle" opacity=".7">Development over time</text>
</svg>
</div>

- **The scale of games has outgrown our content pipelines.** Years ago, we could hand-tune nearly every detail of a game. Over the years, the amount and complexity of content grew drastically, yet the way we produce it hasn't changed nearly as much.

- **The control we wanted becomes largely theoretical.** A seemingly simple change to a massive animation graph might require days of work just to understand why things are there, what assumptions they rely on and what might break when changed.

- **We keep accumulating content while losing design freedom.** Every decision introduces assumptions that subsequent work builds upon. At some point, the amount of existing content becomes a reason not to make fundamental changes to the game.

- **It matters what we store in our data.** A mesh describes *what* something looks like. A procedural graph describes *how* it was made. Neither necessarily tells us what *caused* it to be that way. The original intention often remains implicit and has to be reconstructed whenever we want to change something.

- **The goal is to make creative work accumulate rather than restrict us.** Introducing new content should increase the possibilities of existing content. We'd like to retain control over the details without requiring developers to understand and manage all of them at once.

## Concepts

<div>
<svg xmlns="http://www.w3.org/2000/svg" width="800" height="340" viewBox="0 0 800 340" font-family="Arial, sans-serif">
<text x="120" y="27" font-size="16" font-weight="bold" text-anchor="middle" fill="currentColor">Starting point</text>
<text x="365" y="27" font-size="16" font-weight="bold" text-anchor="middle" fill="currentColor">Same concept</text>
<text x="635" y="27" font-size="16" font-weight="bold" text-anchor="middle" fill="currentColor">Different interpretations</text>
<rect x="20" y="45" width="200" height="120" rx="8" fill="currentColor" fill-opacity="0.025" stroke="currentColor" stroke-opacity="0.2"/>
<rect x="20" y="180" width="200" height="120" rx="8" fill="currentColor" fill-opacity="0.025" stroke="currentColor" stroke-opacity="0.2"/>
<rect x="490" y="45" width="290" height="120" rx="8" fill="#50A58B" fill-opacity="0.05" stroke="#50A58B" stroke-opacity="0.5"/>
<rect x="490" y="180" width="290" height="120" rx="8" fill="#50A58B" fill-opacity="0.05" stroke="#50A58B" stroke-opacity="0.5"/>
<circle cx="120" cy="79" r="19" fill="#D8B49A"/>
<path d="M101 77 Q97 58 116 57 Q141 55 139 78 L129 68 L107 69 Z" fill="#82664D"/>
<path d="M110 97 L110 104 L130 104 L130 97" fill="#D8B49A"/>
<path d="M82 130 Q84 105 109 102 L120 110 L131 102 Q156 105 158 130 Z" fill="#8291A3"/>
<circle cx="113" cy="80" r="1.7" fill="#454545"/>
<circle cx="127" cy="80" r="1.7" fill="#454545"/>
<text x="120" y="150" font-size="14" font-weight="bold" text-anchor="middle" fill="currentColor">Human</text>
<path d="M100 244 L148 196 Q158 225 112 256 Z" fill="#C6CED7" stroke="#8795A5" stroke-width="1.5" stroke-linejoin="round"/>
<path d="M104 248 L148 196 L140 221 L112 256 Z" fill="#EDF1F5"/>
<path d="M93 239 L117 263" fill="none" stroke="#B99565" stroke-width="6" stroke-linecap="round"/>
<path d="M101 252 L83 270" fill="none" stroke="#795B47" stroke-width="12" stroke-linecap="round"/>
<line x1="96" y1="252" x2="105" y2="261" stroke="#C0A188" stroke-width="2"/>
<line x1="90" y1="258" x2="99" y2="267" stroke="#C0A188" stroke-width="2"/>
<path d="M79 213 Q64 230 75 246" fill="none" stroke="#648FC0" stroke-width="2" stroke-linecap="round"/>
<path d="M163 240 Q174 224 166 211" fill="none" stroke="#648FC0" stroke-width="2" stroke-linecap="round"/>
<text x="120" y="285" font-size="14" font-weight="bold" text-anchor="middle" fill="currentColor">Animated knife</text>
<line x1="220" y1="105" x2="287" y2="105" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5"/>
<path d="M280 99 L287 105 L280 111" fill="none" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5"/>
<line x1="220" y1="240" x2="287" y2="240" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5"/>
<path d="M280 234 L287 240 L280 246" fill="none" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5"/>
<rect x="295" y="77" width="140" height="56" rx="7" fill="#648FC0" fill-opacity="0.15" stroke="#648FC0" stroke-width="1.5"/>
<text x="365" y="111" font-size="20" font-weight="bold" text-anchor="middle" fill="currentColor">Bard</text>
<rect x="295" y="212" width="140" height="56" rx="7" fill="#648FC0" fill-opacity="0.15" stroke="#648FC0" stroke-width="1.5"/>
<text x="365" y="246" font-size="20" font-weight="bold" text-anchor="middle" fill="currentColor">Bard</text>
<line x1="365" y1="133" x2="365" y2="212" stroke="#648FC0" stroke-width="1.5" stroke-dasharray="4 5"/>
<circle cx="365" cy="172.5" r="13" fill="#648FC0" fill-opacity="0.15" stroke="#648FC0"/>
<text x="365" y="177" font-size="16" font-weight="bold" text-anchor="middle" fill="currentColor">=</text>
<line x1="435" y1="105" x2="482" y2="105" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5"/>
<path d="M475 99 L482 105 L475 111" fill="none" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5"/>
<line x1="435" y1="240" x2="482" y2="240" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5"/>
<path d="M475 234 L482 240 L475 246" fill="none" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.5"/>
<circle cx="555" cy="80" r="19" fill="#D8B49A"/>
<path d="M536 78 Q532 59 551 58 Q576 56 574 79 L564 69 L542 70 Z" fill="#82664D"/>
<path d="M530 69 L548 49 L575 65 L579 72 Z" fill="#648E76"/>
<path d="M562 62 Q574 42 585 44 Q580 61 567 67 Z" fill="#C99D59"/>
<path d="M545 98 L545 105 L565 105 L565 98" fill="#D8B49A"/>
<path d="M517 140 Q519 106 544 103 L555 113 L566 103 Q591 106 593 140 Z" fill="#648E76"/>
<path d="M544 103 L555 120 L566 103 Z" fill="#D6C7AB"/>
<circle cx="548" cy="81" r="1.7" fill="#454545"/>
<circle cx="562" cy="81" r="1.7" fill="#454545"/>
<path d="M529 118 Q516 126 526 139 Q537 151 551 139 Q564 130 552 120 Q543 114 529 118 Z" fill="#B99565" stroke="#795B47" stroke-width="1.5"/>
<path d="M545 123 L589 96 L594 103 L550 130 Z" fill="#916841"/>
<circle cx="540" cy="130" r="5" fill="#614832"/>
<line x1="534" y1="135" x2="591" y2="98" stroke="#F0DBB5" stroke-width="0.8"/>
<line x1="537" y1="138" x2="593" y2="101" stroke="#F0DBB5" stroke-width="0.8"/>
<circle cx="557" cy="124" r="5" fill="#D8B49A"/>
<circle cx="578" cy="109" r="5" fill="#D8B49A"/>
<circle cx="604" cy="81" r="3.5" fill="#B99565"/>
<path d="M607 81 V67 L617 70" fill="none" stroke="#B99565" stroke-width="2" stroke-linecap="round"/>
<circle cx="617" cy="104" r="3.5" fill="#B99565"/>
<path d="M620 104 V90 L630 93" fill="none" stroke="#B99565" stroke-width="2" stroke-linecap="round"/>
<text x="697" y="91" font-size="15" font-weight="bold" text-anchor="middle" fill="currentColor">Human bard</text>
<text x="697" y="113" font-size="12" text-anchor="middle" fill="currentColor" opacity="0.75">Makes music</text>
<text x="697" y="130" font-size="12" text-anchor="middle" fill="currentColor" opacity="0.75">by playing a lute.</text>
<path d="M541 249 L590 200 Q600 229 553 261 Z" fill="#C6CED7" stroke="#8795A5" stroke-width="1.5" stroke-linejoin="round"/>
<path d="M545 253 L590 200 L582 225 L553 261 Z" fill="#EDF1F5"/>
<path d="M534 244 L558 268" fill="none" stroke="#B99565" stroke-width="6" stroke-linecap="round"/>
<path d="M542 257 L524 275" fill="none" stroke="#795B47" stroke-width="12" stroke-linecap="round"/>
<line x1="537" y1="257" x2="546" y2="266" stroke="#C0A188" stroke-width="2"/>
<line x1="531" y1="263" x2="540" y2="272" stroke="#C0A188" stroke-width="2"/>
<path d="M522 214 Q498 232 509 254" fill="none" stroke="#648FC0" stroke-width="2" stroke-linecap="round"/>
<path d="M516 205 Q486 226 497 250" fill="none" stroke="#648FC0" stroke-opacity="0.4" stroke-width="1.5" stroke-linecap="round"/>
<path d="M575 273 Q609 259 612 229" fill="none" stroke="#648FC0" stroke-width="2" stroke-linecap="round"/>
<path d="M582 282 Q623 266 624 234" fill="none" stroke="#648FC0" stroke-opacity="0.4" stroke-width="1.5" stroke-linecap="round"/>
<circle cx="608" cy="202" r="3.5" fill="#B99565"/>
<path d="M611 202 V188 L621 191" fill="none" stroke="#B99565" stroke-width="2" stroke-linecap="round"/>
<circle cx="631" cy="223" r="3.5" fill="#B99565"/>
<path d="M634 223 V209 L644 212" fill="none" stroke="#B99565" stroke-width="2" stroke-linecap="round"/>
<circle cx="614" cy="282" r="3.5" fill="#B99565"/>
<path d="M617 282 V268 L627 271" fill="none" stroke="#B99565" stroke-width="2" stroke-linecap="round"/>
<text x="707" y="221" font-size="15" font-weight="bold" text-anchor="middle" fill="currentColor">Knife bard</text>
<text x="707" y="243" font-size="12" text-anchor="middle" fill="currentColor" opacity="0.75">Makes music</text>
<text x="707" y="260" font-size="12" text-anchor="middle" fill="currentColor" opacity="0.75">by cutting through</text>
<text x="707" y="277" font-size="12" text-anchor="middle" fill="currentColor" opacity="0.75">the air.</text>
<text x="360" y="326" font-size="14" text-anchor="middle" fill="currentColor" opacity="0.8">Describe how to make someone a bard.</text>
</svg>
</div>

- **We need a way of describing qualities.** Imagine we'd like to describe a character who's a Drow, a Bard and a Warlock. Each of those things influences many aspects of the character, often overlapping with one another. Being a bard isn't a part of a character in the same sense his arm is.

- **A concept describes how something can become something else.** A concept called Bard might introduce particular skills, animations, preferences for clothing and things a character likes to do during the day. Applying that concept makes something a bard.

- **Several concepts can influence the same structure.** Both Bard and Warlock might introduce things a character likes to do during his free time. Each describes a particular aspect of the character while contributing to the same hierarchy.

- **Concepts describe things in general.** A prefab usually describes a particular bard. A concept describes bards in general, leaving room for many different appearances, instruments, skills and behaviors.

- **A composition of concepts is itself a concept.** We can describe a character called Bob by composing Drow, Bard, Warlock and a few other concepts. Bob himself becomes a concept. Somewhere else we could describe another character who's essentially Bob, just a bit older.

## Possibilities

- **We can leave decisions open.** A bard needs an instrument, but there is no particular reason why we need to decide which one while making Bard. We can describe a pool of available instruments and select one when producing a particular character.

- **Each possibility can have further possibilities of its own.** A flute might come in different shapes, be made of different materials and produce different sounds. Selecting a flute still leaves plenty of decisions open.

- **Selections influence one another.** Selecting a flute as the bard's instrument affects what animations, behaviors and other equipment are available to him. Each selection contributes to the description from which subsequent selections are made.

- **Concepts change what things can be.** If Bob happens to own a flute, we can apply a concept that makes the flute his instrument. Another concept might expand the pool of available instruments or make certain ones more common. Concepts operate on the possibilities available to other concepts.

- **Content can be extended independently.** We can introduce an entirely new kind of instrument without changing the original description of Bard. Its author only needed to establish that a bard plays some instrument. The actual possibilities can come from elsewhere.

- **A concept describes a space of possible outcomes.** Composing concepts progressively changes that space, introducing, removing and transforming possibilities and their distribution. We refer to such a possibility space as a domain.

- **Concepts are responsible for making things work.** There's a difference between asking something *"Are you a tree?"* and telling it *"You're a tree. Deal with it."* A concept is responsible for making the necessary transformations, preserving the correctness of the description it operates on.

## Composition and intention

- **Concepts transform possibilities, while sampling produces exemplars.** We first apply the concepts describing something, shaping what can be produced. We can then sample those possibilities to obtain a particular character, object, behavior graph or any other structure the engine expects.

- **Sampling is a constructive process.** Selecting one possibility can introduce new concepts, which in turn influence the remaining possibilities. Every concept is responsible for leaving us with a correct description from which subsequent selections can be made.

- **We control how much freedom to retain.** We can specify every detail of one part of a character while leaving another largely unspecified. We can also sample some parts of the description while leaving others open to further changes.

- **Concepts are applied in order.** A character who was healed and subsequently damaged ends up in a different state from one who was damaged and subsequently healed. The order of transformations is part of what we're describing.

- **Intention is communicated through a story.** Bob was born a drow, became a bard, made a pact with a devil and eventually lost his soul. Each event influences what Bob becomes. The sequence of those events communicates the intention behind his description.

- **A story can describe many possible outcomes.** Just as we can leave Bob's appearance unspecified, we can leave parts of his history unspecified. We can describe what happened to him without deciding every detail of how it happened.

## Context and hierarchy

- **We describe what's normal and what's special.** A game establishes what's normal in its world. A town describes what's normal within that town, while a character's description primarily tells us what's special about that character.

- **Context determines the available possibilities.** A game might have a large pool of weapons available to its characters. A town might introduce its own weapons, while being a bard could change what a character considers a suitable weapon, perhaps making it a musical instrument. Each level contributes to what we can eventually obtain.

- **Descriptions form hierarchies.** A game contains towns, a town contains characters, and a character has arms, belongings and other things of his own. Each of those can be described through concepts and establish possibilities for the things within it.

- **Concepts can influence content at different levels.** A musical tradition introduced at the town level can influence the instruments and activities of its inhabitants. We can change the context in which characters are produced without changing their individual descriptions.

- **An entire game can be described as a concept.** The same approach we used to describe Bob can establish the rules, content and available interpretations of things throughout a game. Given that description and an appropriate engine, we can produce the game itself.

## Modding

- **Mods extend the description from which a game is produced.** Applying additional concepts to a game can introduce new items, change how its inhabitants behave or introduce entirely new gameplay systems. The existing content is produced within that modified context.

- **Mods can be developed independently of the content they influence.** A mod introducing new instruments can influence existing musicians through the possibilities available to them. It operates on their descriptions rather than individually modifying every character.

- **Mods can be applied locally.** A mod introducing an elaborate system of needs and social interactions could govern an entire game, a particular village or just a single character. All of those are described through the same mechanism.

- **Game-independent modding might be possible.** Different games can have different implementations of things like ownership, hunger or magic. Concepts operating on those shared notions could influence several games without relying on the same underlying implementation.

## Worlds that evolve

- **Descriptions remain useful after content has been produced.** Once we've generated a village, we can retain the concepts describing it alongside the generated objects. Those concepts provide information about the village that would otherwise be lost during generation.

- **Worlds can evolve by continuing their stories.** A village might become fortified, then flooded, eventually abandoned and many years later inhabited by something else. Each event can influence its buildings, roads, inhabitants, activities and economy.

- **Procedural generation can become a continuous process.** Instead of generating an unrelated map every time, we can keep developing the description of the same world. By preserving important decisions already made, the aim is to make the world change substantially while remaining recognizable.

- **Gameplay can continue the process of describing the world.** Events happening during the game can introduce further concepts. A character becoming injured, acquiring an item or learning magic becomes another part of his story.

- **The rules of a game can themselves remain open to interpretation.** A pool of possibilities can describe something as simple as the material of a flute or something as complex as an entire economic system. We can produce content for a game while retaining freedom over some of the rules governing it.

## A common abstraction

- **The alternatives within a variable can themselves be concepts.** Selecting a flute from a pool of instruments introduces a description of a flute, together with all its further possibilities and the ways it influences the rest of the character.

- **Concepts can describe entire spaces of possibilities.** Bard describes many possible bards, just as Instrument describes many possible instruments. Both can introduce further choices and influence the choices available elsewhere.

- **Concepts, variables and domains appear to share much of their nature.** A variable describes available alternatives, each alternative can describe a domain of its own, and selecting it can introduce transformations in the same way applying a concept does.

- **My current research revolves around unifying those three notions.** The goal is to arrive at a common computational abstraction out of which composition, hierarchies, variants, procedural generation and modding emerge.

- **A concept could modify another concept.** If concepts and domains share the same representation, we can apply a concept to another concept and change the way it operates. Imagine a concept that changes what it means to become a bard rather than changing a particular character. In programming terms, it's somewhat like a function rewriting another function. We can extend not only the content we produce but also the operations through which we produce it.

## Storytelling and language

- **Language allows us to describe remarkably complex things.** In a few sentences we can describe a character, his personality, his relationships and much of his history. Translating that description into game content usually requires making thousands of additional decisions.

- **Telling a story progressively shapes what we imagine.** When someone describes a character and then tells us what happened to him, each sentence changes our understanding of that character. We build upon what has already been described.

- **A story leaves much of its interpretation open.** Two people hearing the same story about Bob might imagine different clothes, gestures or facial features. Both can understand the story perfectly well despite imagining different versions of it.

- **Concepts exhibit a similar behavior.** Each concept changes the space of possibilities established by the ones preceding it. Sampling that space produces one particular interpretation of what has been described.

- **Different kinds of words resemble different uses of concepts.** A noun can introduce or refer to something, an adjective can describe its qualities, a verb can describe what happens to it, and an adverb can describe how it happens. All of those contribute to the description being constructed.

- **Grammar organizes those contributions.** Consider the sentence *Bob owns a magical flute.* Magical describes the flute, while Owns establishes a relationship between Bob and the flute. The grammatical structure tells us how those concepts are supposed to be composed, even if they share the same underlying computational representation.

- **The research focuses on the constructive nature of storytelling.** I'm interested in a particular use of language: someone tells us a story and we try to imagine it. The goal is to understand the relationship between that process and the way concepts behave, and to use it as a basis for describing digital worlds.

Ultimately, Concept Forge aims to bring the way we produce digital worlds closer to the way we describe them. We establish what's normal, describe what's special, tell what happened and retain the freedom to interpret everything we haven't specified.


# 