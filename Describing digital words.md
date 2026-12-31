# Describing digital worlds

Imagine a designer comes to you with a backstory of a character he'd like to have in the game.

> **Bob's backstory**
>
> Bob, a young drow, one day found a magical flute. That event changed his life. He couldn't stop playing.
>
> His desire to become the best led him to join a Bards' College. Yet his talent wasn't enough to succeed. His desire was stronger and wouldn't let him stop.
>
> In an act of despair, he performed a ritual to summon an old devil. He hoped to become the best flute player in the world.
>
> He agreed to a pact, sold his soul and suffered ever since.

How would you represent such a character in your game?

## Composition over inheritance

One way to go about it would be to define a few classes. A Drow, a Bard and a Warlock. All three seem like useful abstractions. Somewhere else in the game we might meet a whole band of bards, each with a few details of their own.

Unfortunately, we run into some of the well-known issues with multiple inheritance.

<div>
<svg xmlns="http://www.w3.org/2000/svg" width="680" height="404" viewBox="0 0 340 202" font-family="Arial, sans-serif">
<rect x="110" y="5" width="120" height="30" rx="5" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<text x="170" y="24" font-size="12" font-weight="600" text-anchor="middle" fill="currentColor">Character</text>
<path d="M170 35 V49 H57 V64 M170 49 V64 M170 49 H283 V64" stroke="currentColor" stroke-opacity=".4" fill="none"/>
<rect x="5" y="64" width="104" height="32" rx="5" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<rect x="118" y="64" width="104" height="32" rx="5" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<rect x="231" y="64" width="104" height="32" rx="5" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<text x="57" y="84" font-size="12" text-anchor="middle" fill="currentColor">Drow</text>
<text x="170" y="84" font-size="12" text-anchor="middle" fill="currentColor">Bard</text>
<text x="283" y="84" font-size="12" text-anchor="middle" fill="currentColor">Warlock</text>
<path d="M57 96 V113 H170 M170 96 V140 M283 96 V113 H170" stroke="#d97706" stroke-width="1.5" fill="none"/>
<rect x="112" y="105" width="116" height="23" rx="4" fill="#d97706" fill-opacity=".12" stroke="#d97706"/>
<text x="170" y="120" font-size="10" text-anchor="middle" fill="currentColor">Multiple inheritance</text>
<rect x="110" y="140" width="120" height="34" rx="5" fill="#d97706" fill-opacity=".08" stroke="#d97706"/>
<text x="170" y="161" font-size="13" font-weight="600" text-anchor="middle" fill="currentColor">Bob</text>
<text x="170" y="192" font-size="10" text-anchor="middle" fill="currentColor" opacity=".65">Multiple paths to the same base abstraction.</text>
</svg>
</div>

A common approach to dealing with those is composition over inheritance. Instead of making Bob inherit from a bunch of classes, we could represent those things as components.

That works quite well as long as our components deal with different aspects of a character. A race and a profession, for example, might have little to do with one another.

<div>
<svg xmlns="http://www.w3.org/2000/svg" width="680" height="384" viewBox="0 0 340 192" font-family="Arial, sans-serif">
<rect x="5" y="5" width="330" height="164" rx="6" fill="#64748b" fill-opacity=".04" stroke="#64748b" stroke-opacity=".6"/>
<text x="170" y="24" font-size="13" font-weight="600" text-anchor="middle" fill="currentColor">Bob</text>
<rect x="16" y="37" width="148" height="34" rx="5" fill="#0d9488" fill-opacity=".08" stroke="#0d9488"/>
<rect x="176" y="37" width="148" height="34" rx="5" fill="#8b5cf6" fill-opacity=".08" stroke="#8b5cf6"/>
<text x="90" y="51" font-size="11" font-weight="600" text-anchor="middle" fill="currentColor">Drow component</text>
<text x="90" y="63" font-size="9" text-anchor="middle" fill="currentColor" opacity=".65">Race</text>
<text x="250" y="51" font-size="11" font-weight="600" text-anchor="middle" fill="currentColor">Bard component</text>
<text x="250" y="63" font-size="9" text-anchor="middle" fill="currentColor" opacity=".65">Profession</text>
<path d="M90 71 V86 H51 V101 M90 86 H129 V101" stroke="#0d9488" fill="none"/>
<path d="M250 71 V86 H211 V101 M250 86 H289 V101" stroke="#8b5cf6" fill="none"/>
<rect x="16" y="101" width="70" height="53" rx="4" fill="#0d9488" fill-opacity=".06" stroke="#0d9488"/>
<rect x="94" y="101" width="70" height="53" rx="4" fill="#0d9488" fill-opacity=".06" stroke="#0d9488"/>
<rect x="176" y="101" width="70" height="53" rx="4" fill="#8b5cf6" fill-opacity=".06" stroke="#8b5cf6"/>
<rect x="254" y="101" width="70" height="53" rx="4" fill="#8b5cf6" fill-opacity=".06" stroke="#8b5cf6"/>
<text x="51" y="123" font-size="11" text-anchor="middle" fill="currentColor">Body</text>
<text x="51" y="138" font-size="9" text-anchor="middle" fill="currentColor" opacity=".65">Appearance</text>
<text x="129" y="123" font-size="11" text-anchor="middle" fill="currentColor">Traits</text>
<text x="129" y="138" font-size="9" text-anchor="middle" fill="currentColor" opacity=".65">Racial traits</text>
<text x="211" y="123" font-size="11" text-anchor="middle" fill="currentColor">Skills</text>
<text x="211" y="138" font-size="9" text-anchor="middle" fill="currentColor" opacity=".65">Music</text>
<text x="289" y="123" font-size="11" text-anchor="middle" fill="currentColor">Equipment</text>
<text x="289" y="138" font-size="9" text-anchor="middle" fill="currentColor" opacity=".65">Instruments</text>
<text x="170" y="184" font-size="10" text-anchor="middle" fill="currentColor" opacity=".65">Independent components with separate responsibilities.</text>
</svg>
</div>

But if we had two components, a Human and an Elf, and wanted to compose them? Perhaps we needed a some kind of half-elf.

Now imagine how much there is to describing a character. There's a hierarchy of bones, meshes attached to them, a bunch of animation graphs, behaviors and so on. Both of our components might want to influence all of those things.

<div>
<svg xmlns="http://www.w3.org/2000/svg" width="680" height="532" viewBox="0 0 340 266" font-family="Arial, sans-serif">
<rect x="5" y="5" width="150" height="36" rx="5" fill="#0d9488" fill-opacity=".08" stroke="#0d9488"/>
<rect x="185" y="5" width="150" height="36" rx="5" fill="#8b5cf6" fill-opacity=".08" stroke="#8b5cf6"/>
<text x="80" y="27" font-size="12" font-weight="600" text-anchor="middle" fill="currentColor">Human component</text>
<text x="260" y="27" font-size="12" font-weight="600" text-anchor="middle" fill="currentColor">Elf component</text>
<rect x="49" y="56" width="242" height="185" rx="6" fill="#64748b" fill-opacity=".04" stroke="#64748b" stroke-opacity=".5"/>
<text x="170" y="72" font-size="12" font-weight="600" text-anchor="middle" fill="currentColor">Character hierarchy</text>
<path d="M80 41 V48 H23 V215 M23 102 H75 M23 139 H75 M23 177 H75 M23 215 H75" stroke="#0d9488" stroke-width="1.5" fill="none"/>
<path d="M260 41 V48 H317 V215 M317 102 H265 M317 139 H265 M317 177 H265 M317 215 H265" stroke="#8b5cf6" stroke-width="1.5" fill="none"/>
<rect x="75" y="87" width="190" height="30" rx="4" fill="#d97706" fill-opacity=".06" stroke="#d97706"/>
<rect x="75" y="124" width="190" height="30" rx="4" fill="#d97706" fill-opacity=".06" stroke="#d97706"/>
<rect x="75" y="162" width="190" height="30" rx="4" fill="#d97706" fill-opacity=".06" stroke="#d97706"/>
<rect x="75" y="200" width="190" height="30" rx="4" fill="#d97706" fill-opacity=".06" stroke="#d97706"/>
<text x="170" y="106" font-size="11" text-anchor="middle" fill="currentColor">Skeleton</text>
<text x="170" y="143" font-size="11" text-anchor="middle" fill="currentColor">Meshes and visuals</text>
<text x="170" y="181" font-size="11" text-anchor="middle" fill="currentColor">Animation graphs</text>
<text x="170" y="219" font-size="11" text-anchor="middle" fill="currentColor">Behavior</text>
<circle cx="75" cy="102" r="3" fill="#0d9488"/>
<circle cx="75" cy="139" r="3" fill="#0d9488"/>
<circle cx="75" cy="177" r="3" fill="#0d9488"/>
<circle cx="75" cy="215" r="3" fill="#0d9488"/>
<circle cx="265" cy="102" r="3" fill="#8b5cf6"/>
<circle cx="265" cy="139" r="3" fill="#8b5cf6"/>
<circle cx="265" cy="177" r="3" fill="#8b5cf6"/>
<circle cx="265" cy="215" r="3" fill="#8b5cf6"/>
<text x="170" y="257" font-size="10" text-anchor="middle" fill="currentColor" opacity=".65">Both components want to influence the same structure.</text>
</svg>
</div>

Which parts of a human skeleton should we keep? Which parts of an elven one? What about their animations and behavior?

We can obviously introduce some additional logic to deal with those cases. We could even define all the combinations we'd like to support.

Yet the whole reason we introduced any abstractions in the first place was to manage complexity.

In theory we could describe the behavior of any NPC using a bunch of nested ifs. We introduced state machines, behavior trees and other techniques because at some point it becomes very difficult to work that way.

I'd argue we have a similar problem with describing the NPC as a whole.

## Concepts

In a classic example multiple inheritance we could have a Vehicle, a Car and a Ship. We'd like to make an amphibious vehicle.

What's interesting is what we actually mean by that. We don't necessarily want our vehicle to be a car or a ship. We'd like it to be "like" a car and a ship.

There's a subtle difference between the two.

We'd like to have a way of describing qualities of a car that we could apply to something other than a car. Something like *carness* or *shipness*.

<div>
<svg xmlns="http://www.w3.org/2000/svg" width="680" height="410" viewBox="0 0 340 205" font-family="Arial, sans-serif">
<text x="82" y="14" font-size="12" font-weight="600" text-anchor="middle" fill="currentColor">Inheritance</text>
<text x="258" y="14" font-size="12" font-weight="600" text-anchor="middle" fill="currentColor">Composition of qualities</text>
<line x1="170" y1="5" x2="170" y2="200" stroke="currentColor" stroke-opacity=".15" stroke-dasharray="3 4"/>
<rect x="29" y="28" width="106" height="26" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<text x="82" y="45" font-size="11" text-anchor="middle" fill="currentColor">Vehicle</text>
<path d="M82 54 V65 H43 V76 M82 65 H121 V76" stroke="currentColor" stroke-opacity=".4" fill="none"/>
<rect x="6" y="76" width="74" height="28" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<rect x="84" y="76" width="74" height="28" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<text x="43" y="94" font-size="11" text-anchor="middle" fill="currentColor">Car</text>
<text x="121" y="94" font-size="11" text-anchor="middle" fill="currentColor">Ship</text>
<path d="M43 104 V138 H82 M121 104 V138 H82 V150" stroke="#d97706" fill="none"/>
<text x="29" y="125" font-size="10" fill="currentColor" opacity=".7">is a</text>
<text x="128" y="125" font-size="10" fill="currentColor" opacity=".7">is a</text>
<rect x="17" y="150" width="130" height="32" rx="5" fill="#d97706" fill-opacity=".08" stroke="#d97706"/>
<text x="82" y="170" font-size="11" font-weight="600" text-anchor="middle" fill="currentColor">Amphibious vehicle</text>
<rect x="180" y="76" width="74" height="28" rx="4" fill="#0d9488" fill-opacity=".08" stroke="#0d9488"/>
<rect x="262" y="76" width="74" height="28" rx="4" fill="#8b5cf6" fill-opacity=".08" stroke="#8b5cf6"/>
<text x="217" y="94" font-size="11" text-anchor="middle" fill="currentColor">Car-like</text>
<text x="299" y="94" font-size="11" text-anchor="middle" fill="currentColor">Ship-like</text>
<path d="M217 104 V138 H258" stroke="#0d9488" fill="none"/>
<path d="M299 104 V138 H258" stroke="#8b5cf6" fill="none"/>
<path d="M258 138 V150" stroke="currentColor" stroke-opacity=".5" fill="none"/>
<text x="184" y="125" font-size="10" fill="currentColor" opacity=".7">is like</text>
<text x="306" y="125" font-size="10" fill="currentColor" opacity=".7">is like</text>
<rect x="193" y="150" width="130" height="32" rx="5" fill="#0d9488" fill-opacity=".08" stroke="#0d9488"/>
<text x="258" y="170" font-size="11" font-weight="600" text-anchor="middle" fill="currentColor">Amphibious vehicle</text>
<text x="258" y="40" font-size="10" text-anchor="middle" fill="currentColor" opacity=".65">Qualities independent</text>
<text x="258" y="53" font-size="10" text-anchor="middle" fill="currentColor" opacity=".65">of object identity</text>
<text x="82" y="197" font-size="10" text-anchor="middle" fill="currentColor" opacity=".65">Classification</text>
<text x="258" y="197" font-size="10" text-anchor="middle" fill="currentColor" opacity=".65">Characterization</text>
</svg>
</div>

In a way, what we need are adjectives.

That's the intuition behind what I call a concept. A concept can contribute to multiple aspects of a character, including its hierarchy, without necessarily being a separate part of that character.

Given a few of those, we could describe Bob like this:

<div>
<svg xmlns="http://www.w3.org/2000/svg" width="680" height="530" viewBox="0 0 340 265" font-family="Arial, sans-serif">
<text x="170" y="14" font-size="12" font-weight="600" text-anchor="middle" fill="currentColor">Concepts describing Bob</text>
<rect x="5" y="26" width="78" height="27" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<rect x="89" y="26" width="78" height="27" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<rect x="173" y="26" width="78" height="27" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<rect x="257" y="26" width="78" height="27" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<text x="44" y="43" font-size="11" text-anchor="middle" fill="currentColor">Young</text>
<text x="128" y="43" font-size="11" text-anchor="middle" fill="currentColor">Male</text>
<text x="212" y="43" font-size="11" text-anchor="middle" fill="currentColor">Drow</text>
<text x="296" y="43" font-size="11" text-anchor="middle" fill="currentColor">Obsessive</text>
<rect x="5" y="62" width="78" height="27" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<rect x="89" y="62" width="78" height="27" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<rect x="173" y="62" width="78" height="27" rx="4" fill="#0d9488" fill-opacity=".08" stroke="#0d9488"/>
<rect x="257" y="62" width="78" height="27" rx="4" fill="#8b5cf6" fill-opacity=".08" stroke="#8b5cf6"/>
<text x="44" y="79" font-size="11" text-anchor="middle" fill="currentColor">Ambitious</text>
<text x="128" y="79" font-size="10" text-anchor="middle" fill="currentColor">Flute Owner</text>
<text x="212" y="79" font-size="11" text-anchor="middle" fill="currentColor">Bard</text>
<text x="296" y="79" font-size="11" text-anchor="middle" fill="currentColor">Warlock</text>
<path d="M5 98 V105 H335 V98 M170 105 V125" stroke="#0d9488" stroke-width="1.5" fill="none"/>
<path d="M166 120 L170 125 L174 120" stroke="#0d9488" fill="none"/>
<rect x="5" y="125" width="330" height="113" rx="6" fill="#64748b" fill-opacity=".04" stroke="#64748b" stroke-opacity=".6"/>
<text x="170" y="143" font-size="13" font-weight="600" text-anchor="middle" fill="currentColor">Bob</text>
<path d="M170 151 V163 H51 V177 M130 163 V177 M210 163 V177 M170 163 H289 V177" stroke="currentColor" stroke-opacity=".4" fill="none"/>
<rect x="15" y="177" width="72" height="48" rx="4" fill="#0d9488" fill-opacity=".06" stroke="#0d9488"/>
<rect x="94" y="177" width="72" height="48" rx="4" fill="#0d9488" fill-opacity=".06" stroke="#0d9488"/>
<rect x="174" y="177" width="72" height="48" rx="4" fill="#0d9488" fill-opacity=".06" stroke="#0d9488"/>
<rect x="253" y="177" width="72" height="48" rx="4" fill="#0d9488" fill-opacity=".06" stroke="#0d9488"/>
<text x="51" y="196" font-size="11" text-anchor="middle" fill="currentColor">Body</text>
<text x="51" y="210" font-size="9" text-anchor="middle" fill="currentColor" opacity=".65">Visuals</text>
<text x="130" y="196" font-size="11" text-anchor="middle" fill="currentColor">Equipment</text>
<text x="130" y="210" font-size="9" text-anchor="middle" fill="currentColor" opacity=".65">Items</text>
<text x="210" y="196" font-size="11" text-anchor="middle" fill="currentColor">Animation</text>
<text x="210" y="210" font-size="9" text-anchor="middle" fill="currentColor" opacity=".65">Graphs</text>
<text x="289" y="196" font-size="11" text-anchor="middle" fill="currentColor">Behavior</text>
<text x="289" y="210" font-size="9" text-anchor="middle" fill="currentColor" opacity=".65">Decisions</text>
<text x="170" y="255" font-size="10" text-anchor="middle" fill="currentColor" opacity=".65">Together, concepts describe the whole character.</text>
</svg>
</div>

Each of those concepts can be quite complex on its own. Yet from the perspective of a designer making Bob, it's not particularly important how a Bard is implemented.

What's nice about it is that Bob himself can be a concept. Somewhere else we could describe another character as being like Bob, just a bit older.

<div>
<svg xmlns="http://www.w3.org/2000/svg" width="680" height="464" viewBox="0 0 340 232" font-family="Arial, sans-serif">
<rect x="5" y="5" width="214" height="125" rx="6" fill="#64748b" fill-opacity=".04" stroke="#64748b"/>
<text x="112" y="22" font-size="12" font-weight="600" text-anchor="middle" fill="currentColor">Bob</text>
<rect x="14" y="32" width="62" height="25" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<rect x="81" y="32" width="62" height="25" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<rect x="148" y="32" width="62" height="25" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<text x="45" y="48" font-size="10" text-anchor="middle" fill="currentColor">Young</text>
<text x="112" y="48" font-size="10" text-anchor="middle" fill="currentColor">Male</text>
<text x="179" y="48" font-size="10" text-anchor="middle" fill="currentColor">Drow</text>
<rect x="14" y="63" width="95" height="25" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<rect x="115" y="63" width="95" height="25" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<text x="61" y="79" font-size="10" text-anchor="middle" fill="currentColor">Obsessive</text>
<text x="162" y="79" font-size="10" text-anchor="middle" fill="currentColor">Ambitious</text>
<rect x="14" y="94" width="82" height="25" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<rect x="102" y="94" width="46" height="25" rx="4" fill="#0d9488" fill-opacity=".08" stroke="#0d9488"/>
<rect x="154" y="94" width="56" height="25" rx="4" fill="#8b5cf6" fill-opacity=".08" stroke="#8b5cf6"/>
<text x="55" y="110" font-size="10" text-anchor="middle" fill="currentColor">Flute Owner</text>
<text x="125" y="110" font-size="10" text-anchor="middle" fill="currentColor">Bard</text>
<text x="182" y="110" font-size="10" text-anchor="middle" fill="currentColor">Warlock</text>
<rect x="232" y="47" width="103" height="41" rx="5" fill="#0d9488" fill-opacity=".08" stroke="#0d9488"/>
<text x="283" y="72" font-size="12" font-weight="600" text-anchor="middle" fill="currentColor">Older</text>
<path d="M112 130 V148 H170 M283 88 V148 H170 V166" stroke="#0d9488" fill="none"/>
<path d="M166 161 L170 166 L174 161" stroke="#0d9488" fill="none"/>
<rect x="85" y="166" width="170" height="39" rx="5" fill="#0d9488" fill-opacity=".08" stroke="#0d9488"/>
<text x="170" y="182" font-size="12" font-weight="600" text-anchor="middle" fill="currentColor">Another character</text>
<text x="170" y="195" font-size="10" text-anchor="middle" fill="currentColor" opacity=".7"> Bob, but older</text>
<text x="170" y="222" font-size="10" text-anchor="middle" fill="currentColor" opacity=".65">A composition can itself become a concept.</text>
</svg>
</div>

## How do concepts work?
Let's take a closer look at our Bard.

Somewhere we need to describe what a bard actually is. He might have a few additional animations, some preferences for clothing, an ability to play music and perhaps a few things he likes to do during the day.

We could describe all of that using a hierarchy, not much different from an ordinary prefab.

Now imagine we have two such hierarchies. One describing a Bard, the other a Warlock. Instead of placing both of them somewhere within Bob's hierarchy, we could try to layer them on top of each other.

<div>
<svg xmlns="http://www.w3.org/2000/svg" width="680" height="208" viewBox="0 0 340 104" font-family="Arial, sans-serif">
<text x="8" y="15" font-size="12" font-weight="600" fill="currentColor">Bard</text>
<text x="182" y="15" font-size="12" font-weight="600" fill="currentColor">Warlock</text>
<path d="M14 22 V34 H26" stroke="currentColor" stroke-opacity=".4" fill="none"/>
<rect x="26" y="24" width="132" height="20" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b" stroke-opacity=".5"/>
<text x="34" y="37" font-size="10" fill="currentColor">Behavior</text>
<path d="M34 44 V59 H46" stroke="currentColor" stroke-opacity=".4" fill="none"/>
<rect x="46" y="49" width="112" height="20" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b" stroke-opacity=".5"/>
<text x="54" y="62" font-size="10" fill="currentColor">Free Time</text>
<path d="M54 69 V84 H66" stroke="currentColor" stroke-opacity=".4" fill="none"/>
<rect x="66" y="74" width="92" height="20" rx="4" fill="#0d9488" fill-opacity=".09" stroke="#0d9488"/>
<text x="74" y="87" font-size="10" fill="currentColor">Play Music</text>
<path d="M188 22 V34 H200" stroke="currentColor" stroke-opacity=".4" fill="none"/>
<rect x="200" y="24" width="132" height="20" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b" stroke-opacity=".5"/>
<text x="208" y="37" font-size="10" fill="currentColor">Behavior</text>
<path d="M208 44 V59 H220" stroke="currentColor" stroke-opacity=".4" fill="none"/>
<rect x="220" y="49" width="112" height="20" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b" stroke-opacity=".5"/>
<text x="228" y="62" font-size="10" fill="currentColor">Free Time</text>
<path d="M228 69 V84 H240" stroke="currentColor" stroke-opacity=".4" fill="none"/>
<rect x="240" y="74" width="92" height="20" rx="4" fill="#8b5cf6" fill-opacity=".09" stroke="#8b5cf6"/>
<text x="248" y="87" font-size="10" fill="currentColor">Study Magic</text>
</svg>
</div>

Whenever we encounter two nodes of the same name within the same part of the hierarchy, we can merge their contents. If we encounter two hierarchies, we can do the same thing recursively.

That would leave us with something like this:

<div>
<svg xmlns="http://www.w3.org/2000/svg" width="680" height="280" viewBox="0 0 340 140" font-family="Arial, sans-serif">
<rect x="76" y="4" width="188" height="130" rx="6" fill="#64748b" fill-opacity=".04" stroke="#64748b" stroke-opacity=".4"/>
<text x="88" y="21" font-size="12" font-weight="600" fill="currentColor">Bob</text>
<path d="M94 28 V40 H106" stroke="currentColor" stroke-opacity=".4" fill="none"/>
<rect x="106" y="30" width="146" height="20" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b" stroke-opacity=".5"/>
<text x="114" y="43" font-size="10" fill="currentColor">Behavior</text>
<path d="M114 50 V65 H126" stroke="currentColor" stroke-opacity=".4" fill="none"/>
<rect x="126" y="55" width="126" height="20" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b" stroke-opacity=".5"/>
<text x="134" y="68" font-size="10" fill="currentColor">Free Time</text>
<path d="M134 75 V115 M134 90 H146 M134 115 H146" stroke="currentColor" stroke-opacity=".4" fill="none"/>
<rect x="146" y="80" width="106" height="20" rx="4" fill="#0d9488" fill-opacity=".09" stroke="#0d9488"/>
<text x="154" y="93" font-size="10" fill="currentColor">Play Music</text>
<rect x="146" y="105" width="106" height="20" rx="4" fill="#8b5cf6" fill-opacity=".09" stroke="#8b5cf6"/>
<text x="154" y="118" font-size="10" fill="currentColor">Study Magic</text>
</svg>
</div>

When Bob has a free time he can play music, study magic or some combination of those. Either is fine.

That on its own is already quite useful. We can describe different aspects of a character independently, even if they happen to influence the same part of its hierarchy.

### Owning a flute
Let's see what happens if we make our Bob a Flute Owner.

A Bard needs some instrument to play. 
Most Bards, for example play a Lute. But Bob would like to be different.

We might be tempted to put a lute somewhere within Bards hierarchy and behaviors related to playing it. That way we're commiting to a concrete version of a bard. And most notably we'd make our Bob unhappy.

What if instead of placing a lute there we just say it's some instrument?

<div>
<svg xmlns="http://www.w3.org/2000/svg" width="680" height="320" viewBox="0 0 340 160" font-family="Arial, sans-serif">
<text x="8" y="13" font-size="12" font-weight="600" fill="currentColor">Conventional prefab</text>
<text x="178" y="13" font-size="12" font-weight="600" fill="currentColor">Deferred resolution</text>
<line x1="169" y1="5" x2="169" y2="155" stroke="currentColor" stroke-opacity=".15" stroke-dasharray="3 4"/>
<text x="8" y="37" font-size="11" font-weight="600" fill="currentColor">Bard</text>
<text x="178" y="37" font-size="11" font-weight="600" fill="currentColor">Bard</text>
<path d="M14 43 V136 M14 62 H26 M14 99 H26 M14 136 H26" stroke="currentColor" stroke-opacity=".4" fill="none"/>
<path d="M184 43 V136 M184 62 H196 M184 99 H196 M184 136 H196" stroke="currentColor" stroke-opacity=".4" fill="none"/>
<rect x="26" y="49" width="130" height="26" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<rect x="26" y="86" width="130" height="26" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<rect x="26" y="123" width="130" height="26" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<text x="36" y="65" font-size="10" fill="currentColor">Lute</text>
<text x="36" y="102" font-size="10" fill="currentColor">Lute animations</text>
<text x="36" y="139" font-size="10" fill="currentColor">Play lute</text>
<rect x="196" y="49" width="136" height="26" rx="4" fill="#d97706" fill-opacity=".06" stroke="#d97706" stroke-dasharray="4 3"/>
<rect x="196" y="86" width="136" height="26" rx="4" fill="#d97706" fill-opacity=".06" stroke="#d97706" stroke-dasharray="4 3"/>
<rect x="196" y="123" width="136" height="26" rx="4" fill="#d97706" fill-opacity=".06" stroke="#d97706" stroke-dasharray="4 3"/>
<text x="206" y="65" font-size="10" fill="currentColor">Some instrument</text>
<text x="206" y="102" font-size="10" fill="currentColor">Instrument animations</text>
<text x="206" y="139" font-size="10" fill="currentColor">Play instrument</text>
</svg>
</div>

We could describe a what an instrument *might* be, deffering a decision. Perhaps a lute or a flute, or maybe something completely different. 

<div>
<svg xmlns="http://www.w3.org/2000/svg" width="680" height="368" viewBox="0 0 340 184" font-family="Arial, sans-serif">
<text x="170" y="14" font-size="12" font-weight="600" text-anchor="middle" fill="currentColor">A variable with multiple interpretations</text>
<rect x="100" y="27" width="140" height="67" rx="5" fill="#d97706" fill-opacity=".06" stroke="#d97706"/>
<text x="170" y="44" font-size="11" font-weight="600" text-anchor="middle" fill="currentColor">Instrument</text>
<rect x="108" y="55" width="58" height="27" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<rect x="174" y="55" width="58" height="27" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<text x="137" y="72" font-size="10" text-anchor="middle" fill="currentColor">Lute</text>
<text x="203" y="72" font-size="10" text-anchor="middle" fill="currentColor">Flute</text>
<path d="M170 94 V112 H57 V133 M170 112 V133 M170 112 H283 V133" stroke="#d97706" stroke-dasharray="4 3" fill="none"/>
<path d="M53 128 L57 133 L61 128 M166 128 L170 133 L174 128 M279 128 L283 133 L287 128" stroke="#d97706" fill="none"/>
<rect x="5" y="133" width="104" height="30" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<rect x="118" y="133" width="104" height="30" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<rect x="231" y="133" width="104" height="30" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<text x="57" y="152" font-size="11" text-anchor="middle" fill="currentColor">Equipment</text>
<text x="170" y="152" font-size="11" text-anchor="middle" fill="currentColor">Animations</text>
<text x="283" y="152" font-size="11" text-anchor="middle" fill="currentColor">Behavior</text>
<text x="170" y="178" font-size="10" text-anchor="middle" fill="currentColor" opacity=".65">Multiple parts of the hierarchy reference the same variable.</text>
</svg>
</div>

We don't really need to choose one yet. We can wait and let everyone to affect what instrument is approirate.

But Bob, our Flute Owner, is not an ordinary bard. We know in fact the instrument he is using. The choice should then reflect that reality. 

A concept called "Flute Owner" changes what instrument Bob can have.

<div>
<svg xmlns="http://www.w3.org/2000/svg" width="680" height="460" viewBox="0 0 340 230" font-family="Arial, sans-serif">
<rect x="5" y="5" width="158" height="76" rx="5" fill="#0d9488" fill-opacity=".07" stroke="#0d9488"/>
<text x="84" y="22" font-size="12" font-weight="600" text-anchor="middle" fill="currentColor">Bard</text>
<text x="84" y="39" font-size="10" text-anchor="middle" fill="currentColor">Instrument possibilities</text>
<rect x="14" y="48" width="66" height="24" rx="3" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<rect x="88" y="48" width="66" height="24" rx="3" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<text x="47" y="63" font-size="10" text-anchor="middle" fill="currentColor">Lute</text>
<text x="121" y="63" font-size="10" text-anchor="middle" fill="currentColor">Flute</text>
<rect x="177" y="5" width="158" height="76" rx="5" fill="#8b5cf6" fill-opacity=".07" stroke="#8b5cf6"/>
<text x="256" y="22" font-size="12" font-weight="600" text-anchor="middle" fill="currentColor">Flute Owner</text>
<text x="256" y="39" font-size="10" text-anchor="middle" fill="currentColor">Replace possibilities</text>
<rect x="191" y="48" width="130" height="24" rx="3" fill="#8b5cf6" fill-opacity=".08" stroke="#8b5cf6"/>
<text x="256" y="63" font-size="10" text-anchor="middle" fill="currentColor">Instrument := Flute</text>
<path d="M84 81 V98 H170 M256 81 V98 H170 V113" stroke="currentColor" stroke-opacity=".4" fill="none"/>
<path d="M166 108 L170 113 L174 108" stroke="currentColor" stroke-opacity=".5" fill="none"/>
<rect x="91" y="113" width="158" height="42" rx="5" fill="#d97706" fill-opacity=".07" stroke="#d97706"/>
<text x="170" y="129" font-size="10" font-weight="600" text-anchor="middle" fill="currentColor">Bob's Instrument</text>
<text x="170" y="145" font-size="12" text-anchor="middle" fill="currentColor">Flute</text>
<path d="M170 155 V174 H57 V188 M170 174 V188 M170 174 H283 V188" stroke="#0d9488" fill="none"/>
<rect x="5" y="188" width="104" height="35" rx="4" fill="#0d9488" fill-opacity=".08" stroke="#0d9488"/>
<rect x="118" y="188" width="104" height="35" rx="4" fill="#0d9488" fill-opacity=".08" stroke="#0d9488"/>
<rect x="231" y="188" width="104" height="35" rx="4" fill="#0d9488" fill-opacity=".08" stroke="#0d9488"/>
<text x="57" y="209" font-size="11" text-anchor="middle" fill="currentColor">Flute equipment</text>
<text x="170" y="209" font-size="10" text-anchor="middle" fill="currentColor">Flute animations</text>
<text x="283" y="209" font-size="11" text-anchor="middle" fill="currentColor">Play flute</text>
</svg>
</div>

We didn't have to change anything within the Bard concept. We haven't even resolved most of Bob's hierarchy yet.

We could introduce another concept somewhere else describing a musician who prefers unusual instruments. It could add a few more possibilities to Instrument, including ones we didn't even forsee when we originally made our Bard.

<div>
<svg xmlns="http://www.w3.org/2000/svg" width="680" height="354" viewBox="0 0 340 177" font-family="Arial, sans-serif">
<rect x="5" y="5" width="158" height="62" rx="5" fill="#0d9488" fill-opacity=".07" stroke="#0d9488"/>
<text x="84" y="22" font-size="12" font-weight="600" text-anchor="middle" fill="currentColor">Bard</text>
<rect x="14" y="34" width="66" height="24" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<rect x="88" y="34" width="66" height="24" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<text x="47" y="49" font-size="10" text-anchor="middle" fill="currentColor">Lute</text>
<text x="121" y="49" font-size="10" text-anchor="middle" fill="currentColor">Flute</text>
<rect x="177" y="5" width="158" height="62" rx="5" fill="#8b5cf6" fill-opacity=".07" stroke="#8b5cf6"/>
<text x="256" y="22" font-size="11" font-weight="600" text-anchor="middle" fill="currentColor">Unusual Musician</text>
<rect x="186" y="34" width="66" height="24" rx="4" fill="#8b5cf6" fill-opacity=".08" stroke="#8b5cf6"/>
<rect x="260" y="34" width="66" height="24" rx="4" fill="#8b5cf6" fill-opacity=".08" stroke="#8b5cf6"/>
<text x="219" y="49" font-size="10" text-anchor="middle" fill="currentColor">Glass harp</text>
<text x="293" y="49" font-size="10" text-anchor="middle" fill="currentColor">Bone flute</text>
<path d="M84 67 V82 H170 M256 67 V82 H170 V101" stroke="currentColor" stroke-opacity=".4" fill="none"/>
<path d="M166 96 L170 101 L174 96" stroke="currentColor" stroke-opacity=".5" fill="none"/>
<rect x="5" y="101" width="330" height="54" rx="5" fill="#d97706" fill-opacity=".06" stroke="#d97706"/>
<text x="170" y="116" font-size="11" font-weight="600" text-anchor="middle" fill="currentColor">Instrument</text>
<rect x="13" y="123" width="72" height="23" rx="3" fill="#0d9488" fill-opacity=".07" stroke="#0d9488"/>
<rect x="93" y="123" width="72" height="23" rx="3" fill="#0d9488" fill-opacity=".07" stroke="#0d9488"/>
<rect x="173" y="123" width="72" height="23" rx="3" fill="#8b5cf6" fill-opacity=".07" stroke="#8b5cf6"/>
<rect x="253" y="123" width="72" height="23" rx="3" fill="#8b5cf6" fill-opacity=".07" stroke="#8b5cf6"/>
<text x="49" y="138" font-size="10" text-anchor="middle" fill="currentColor">Lute</text>
<text x="129" y="138" font-size="10" text-anchor="middle" fill="currentColor">Flute</text>
<text x="209" y="138" font-size="10" text-anchor="middle" fill="currentColor">Glass harp</text>
<text x="289" y="138" font-size="10" text-anchor="middle" fill="currentColor">Bone flute</text>
<text x="170" y="170" font-size="10" text-anchor="middle" fill="currentColor" opacity=".65">New possibilities without modifying the original Bard.</text>
</svg>
</div>

Every part of the hierarchy has access to variables defined above it and can introduce its own local changes. That way even a seemingly arbitrary decision made somewhere deep within a hierarchy can be influenced from outside of it.

<div>
<svg xmlns="http://www.w3.org/2000/svg" width="680" height="436" viewBox="0 0 340 218" font-family="Arial, sans-serif">
<rect x="5" y="5" width="330" height="208" rx="6" fill="#64748b" fill-opacity=".03" stroke="#64748b" stroke-opacity=".5"/>
<text x="15" y="22" font-size="12" font-weight="600" fill="currentColor">Bob</text>
<rect x="15" y="32" width="310" height="29" rx="4" fill="#d97706" fill-opacity=".07" stroke="#d97706"/>
<text x="25" y="50" font-size="11" fill="currentColor">Instrument: Lute, Flute</text>
<rect x="15" y="75" width="310" height="128" rx="5" fill="#64748b" fill-opacity=".04" stroke="#64748b" stroke-opacity=".5"/>
<text x="25" y="92" font-size="11" font-weight="600" fill="currentColor">Behavior</text>
<rect x="25" y="102" width="300" height="91" rx="5" fill="#64748b" fill-opacity=".04" stroke="#64748b" stroke-opacity=".5"/>
<text x="35" y="119" font-size="11" font-weight="600" fill="currentColor">Free Time</text>
<rect x="35" y="129" width="280" height="54" rx="5" fill="#64748b" fill-opacity=".04" stroke="#64748b" stroke-opacity=".5"/>
<text x="45" y="145" font-size="11" font-weight="600" fill="currentColor">Play Music</text>
<rect x="45" y="153" width="158" height="23" rx="3" fill="#d97706" fill-opacity=".06" stroke="#d97706" stroke-dasharray="4 3"/>
<text x="55" y="168" font-size="10" fill="currentColor">Uses Instrument</text>
<path d="M300 61 V164 H203" stroke="#d97706" stroke-dasharray="4 3" fill="none"/>
<path d="M208 160 L203 164 L208 168" stroke="#d97706" fill="none"/>
<rect x="235" y="100" width="74" height="26" rx="3" fill="#d97706" fill-opacity=".08"/>
<text x="272" y="110" font-size="9" text-anchor="middle" fill="currentColor">Inherited</text>
<text x="272" y="121" font-size="9" text-anchor="middle" fill="currentColor">variable</text>
</svg>
</div>

In essence a concept is a collection operations changing what a variable (e.g. an instrument) can be replaced with.

Once we've applied all the concepts describing Bob, we can produce a concrete hierarchy a game engine expects. It could be a perfectly ordinary hierarchy of game objects, components, animation graphs and so on.

<div>
<svg xmlns="http://www.w3.org/2000/svg" width="680" height="564" viewBox="0 0 340 282" font-family="Arial, sans-serif">
<rect x="5" y="5" width="104" height="29" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<rect x="118" y="5" width="104" height="29" rx="4" fill="#0d9488" fill-opacity=".08" stroke="#0d9488"/>
<rect x="231" y="5" width="104" height="29" rx="4" fill="#8b5cf6" fill-opacity=".08" stroke="#8b5cf6"/>
<text x="57" y="23" font-size="11" font-weight="600" text-anchor="middle" fill="currentColor">Drow</text>
<text x="170" y="23" font-size="11" font-weight="600" text-anchor="middle" fill="currentColor">Bard</text>
<text x="283" y="23" font-size="11" font-weight="600" text-anchor="middle" fill="currentColor">Warlock</text>
<path d="M57 34 V48 H170 M170 34 V61 M283 34 V48 H170" stroke="currentColor" stroke-opacity=".4" fill="none"/>
<rect x="35" y="61" width="270" height="83" rx="6" fill="#d97706" fill-opacity=".06" stroke="#d97706"/>
<text x="170" y="78" font-size="12" font-weight="600" text-anchor="middle" fill="currentColor">Composed description</text>
<text x="170" y="92" font-size="10" text-anchor="middle" fill="currentColor" opacity=".7">Hierarchy with unresolved variables</text>
<rect x="43" y="103" width="80" height="30" rx="4" stroke="#d97706" stroke-dasharray="4 3" fill="none"/>
<rect x="130" y="103" width="80" height="30" rx="4" stroke="#d97706" stroke-dasharray="4 3" fill="none"/>
<rect x="217" y="103" width="80" height="30" rx="4" stroke="#d97706" stroke-dasharray="4 3" fill="none"/>
<text x="83" y="121" font-size="10" text-anchor="middle" fill="currentColor">Some body</text>
<text x="170" y="121" font-size="10" text-anchor="middle" fill="currentColor">Some clothes</text>
<text x="257" y="121" font-size="10" text-anchor="middle" fill="currentColor">Some behavior</text>
<path d="M170 144 V157" stroke="currentColor" stroke-opacity=".4" fill="none"/>
<rect x="109" y="157" width="122" height="29" rx="4" fill="#0d9488" fill-opacity=".1" stroke="#0d9488"/>
<text x="170" y="175" font-size="11" font-weight="600" text-anchor="middle" fill="currentColor">Resolution</text>
<path d="M170 186 V203 M166 198 L170 203 L174 198" stroke="currentColor" stroke-opacity=".5" fill="none"/>
<rect x="5" y="203" width="330" height="73" rx="6" fill="#64748b" fill-opacity=".06" stroke="#64748b"/>
<text x="170" y="219" font-size="12" font-weight="600" text-anchor="middle" fill="currentColor">Concrete engine resources</text>
<rect x="13" y="231" width="98" height="35" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<rect x="121" y="231" width="98" height="35" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<rect x="229" y="231" width="98" height="35" rx="4" fill="#64748b" fill-opacity=".08" stroke="#64748b"/>
<text x="62" y="246" font-size="10" text-anchor="middle" fill="currentColor">Game objects</text>
<text x="62" y="257" font-size="9" text-anchor="middle" fill="currentColor" opacity=".65">Meshes, skeleton</text>
<text x="170" y="246" font-size="10" text-anchor="middle" fill="currentColor">Components</text>
<text x="170" y="257" font-size="9" text-anchor="middle" fill="currentColor" opacity=".65">Properties, state</text>
<text x="278" y="246" font-size="10" text-anchor="middle" fill="currentColor">Graphs</text>
<text x="278" y="257" font-size="9" text-anchor="middle" fill="currentColor" opacity=".65">Animation, AI</text>
</svg>
</div>

What's interesting is that the individual concepts don't necessarily describe a piece of that final hierarchy. A concept might not introduce a single node of its own, yet substantially change what gets produced.

And since Bob is just a composition of those operations, there is nothing particularly special about him either.

He's a concept.

## Bards in general

It's fairly easy to represent a particular bard like Bob using prefabs. It's considerably harder to make an asset describing bards in general. What would we even put into such an asset?

Our Bard concept is full of indirections. We describe things related to playing an instrument without really knowing what that instrument is. We describe things a bard might do without necessarily knowing what kind of entity is going to be doing them.

We could ask for an exemplar of a bard and see what we get. Most likely we'd end up with a character, simply because that's what we'd normally expect a bard to be. We can make that assumption a part of Bard itself.

On the other hand we could use the very same concept to make something a bard.

There might be an animated knife somewhere in our game that became a bard. Perhaps it found a way of making melodies by cutting through the air.

<div>
<svg xmlns="http://www.w3.org/2000/svg" width="680" height="468" viewBox="0 0 340 234" font-family="Arial, sans-serif">
<text x="5" y="14" font-size="12" font-weight="600" fill="currentColor">Classification</text>
<rect x="5" y="30" width="93" height="67" rx="5" fill="#64748b" fill-opacity=".06" stroke="#64748b"/>
<path d="M45 73 L58 42 L61 60 L50 76 Z" fill="#64748b" fill-opacity=".35" stroke="#64748b"/>
<path d="M41 72 L53 79 M47 76 L42 84" stroke="#64748b" stroke-width="3" stroke-linecap="round"/>
<text x="51" y="91" font-size="9" text-anchor="middle" fill="currentColor">Animated knife</text>
<path d="M98 64 H119 M114 60 L119 64 L114 68" stroke="currentColor" stroke-opacity=".4" fill="none"/>
<rect x="119" y="45" width="102" height="38" rx="5" fill="#64748b" fill-opacity=".06" stroke="#64748b"/>
<text x="170" y="68" font-size="11" text-anchor="middle" fill="currentColor">Are you a bard?</text>
<path d="M221 64 H242 M237 60 L242 64 L237 68" stroke="currentColor" stroke-opacity=".4" fill="none"/>
<rect x="242" y="45" width="93" height="38" rx="5" fill="#64748b" fill-opacity=".06" stroke="#64748b"/>
<text x="288" y="68" font-size="11" text-anchor="middle" fill="currentColor">Yes / No</text>
<text x="170" y="112" font-size="10" text-anchor="middle" fill="currentColor" opacity=".65">Determine what is true.</text>
<line x1="5" y1="124" x2="335" y2="124" stroke="currentColor" stroke-opacity=".15"/>
<text x="5" y="142" font-size="12" font-weight="600" fill="currentColor">Concept application</text>
<rect x="5" y="153" width="93" height="67" rx="5" fill="#64748b" fill-opacity=".06" stroke="#64748b"/>
<path d="M45 196 L58 165 L61 183 L50 199 Z" fill="#64748b" fill-opacity=".35" stroke="#64748b"/>
<path d="M41 195 L53 202 M47 199 L42 207" stroke="#64748b" stroke-width="3" stroke-linecap="round"/>
<text x="51" y="214" font-size="9" text-anchor="middle" fill="currentColor">Animated knife</text>
<path d="M98 187 H119 M114 183 L119 187 L114 191" stroke="#0d9488" fill="none"/>
<rect x="119" y="168" width="102" height="38" rx="5" fill="#0d9488" fill-opacity=".08" stroke="#0d9488"/>
<text x="170" y="183" font-size="11" text-anchor="middle" fill="currentColor">You're a bard.</text>
<text x="170" y="196" font-size="10" text-anchor="middle" fill="currentColor">Deal with it.</text>
<path d="M221 187 H242 M237 183 L242 187 L237 191" stroke="#0d9488" fill="none"/>
<rect x="242" y="153" width="93" height="67" rx="5" fill="#0d9488" fill-opacity=".06" stroke="#0d9488"/>
<path d="M278 196 L291 165 L294 183 L283 199 Z" fill="#64748b" fill-opacity=".35" stroke="#64748b"/>
<path d="M274 195 L286 202 M280 199 L275 207" stroke="#64748b" stroke-width="3" stroke-linecap="round"/>
<path d="M264 172 Q249 184 266 193 M300 162 Q320 178 305 192" stroke="#0d9488" stroke-opacity=".6" fill="none"/>
<circle cx="310" cy="176" r="2.8" fill="#0d9488"/>
<path d="M312.5 176 V163 L318 165" stroke="#0d9488" stroke-width="1.5" fill="none"/>
<circle cx="266" cy="169" r="2.8" fill="#0d9488"/>
<path d="M268.5 169 V157 L274 159" stroke="#0d9488" stroke-width="1.5" fill="none"/>
<text x="288" y="214" font-size="9" text-anchor="middle" fill="currentColor">Knife bard</text>
<text x="170" y="232" font-size="10" text-anchor="middle" fill="currentColor" opacity=".65">Change what is true.</text>
</svg>
</div>

While making Bard we probably didn't anticipate the existence of that knife. Yet a fair amount of what we've described might still be applicable to it. Things we've left unspecified could take on quite different forms from what we had in mind while making Bard.

We don't really know what a concept is going to give us until we ask. What's nice about all those indirections is that until that point we can still influence what there is to obtain. We can even introduce possibilities that didn't exist when the concept was made.

## Words
There is one thing that bothers me about our description of Bob.

He owns a flute. More precisely, he owns a magical flute.

We could introduce another concept called Magical Flute Owner. But if we already know how to describe something as magical, why would we need a separate concept for someone owning a magical thing?

We'd much rather say something along the lines of:

```
Bob Owns a Magical Flute.
```

We have two somewhat different uses of concepts here. Magical describes the flute, while Owns describes a relationship between the flute and Bob.

In fact, we've already been using concepts in a few different ways.

Young acts like an adjective. Bob acts like a noun. Owns acts like a verb. It's not particularly difficult to imagine a concept that describes how some action is performed either. Something acting like an adverb.

At this point we have something resembling the four major parts of speech.

I found that a bit suspicious.

What if instead of trying to describe a character with a bunch of adjectives, we tried to describe him using sentences?

```
Bob is a Young Drow.
He Found a Magical Flute.
He Joined a Bards' College.
He Made a Pact with an Old Devil.
He Lost his Soul.
```

Each of those words could be a concept. Some of them might be quite complex, others might barely do anything. Each could be expressed in terms of simpler concepts until we get down to things the engine understands.

It's becoming remarkably similar to telling someone a story and asking them to imagine it.

What's interesting is that if we tell the same story to two different people, most likely they'll imagine somewhat different things. Perhaps they imagine Bob wearing different clothes, holding his flute differently or even behaving a bit differently.

And we wouldn't necessarily consider either of them wrong.

We never said what clothes Bob wears. Apparently it wasn't that important to the story we wanted to tell.

Yet when making Bob in our game, at some point we have to make all of those decisions.

The question is how many of them actually need to be made by the person describing Bob.

