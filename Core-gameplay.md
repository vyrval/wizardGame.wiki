It is a 2D casting spells game. Enemies are coming from both side.  

To cast spells you draw runes. Runes are predefined (you cannot invent new runes within the game).  
A spell is composed of multiple runes:
* Effect rune (0 or N runes)
* Elemental rune (0 or 1 rune)
* spell rune (1) (not final name)

# What is a rune
A rune is drawn on a circle with 9 dots (labeled from 1 to 9). The drawing must be done following a specific order.
1-9-5 is not the same as 5-9-1.  
![empty runic circle](https://raw.githubusercontent.com/vyrval/wizardGame/master/images/Circle-empty.png)

## Effect rune
Add some effects to your spell.  
Possible effects:
* Poison
* Slow
Those effects can be stacked.

## Elemental rune
Add an element to your spell.
Possible elements:
* lightning
* fire
Some enemies would absorb a particular element.

## Spell rune
Indicates what kind of spell you are casting.  
Possible kinds:
* Strike
  An offensive spell going in strait line.  
  Strike right: 1-9-5
  Strike left: 5-9-1
* Shield
  A defensive spell that creates a barrier absorbing an amount of damage.  
  Shield on left side: 3-2-1-8  
  Shield on right side: 3-4-5-6
* AOE
  An close contact offensive spell.  
  8-1-2-3-4-5-6
* Invocation/Transformation (?)
  Turn you into a golem (elemental or not) for a time. In this state you have no control on your character.  
  3-8-5-9-1-6-3