# This is a list of the current EGP functions in the library.


### Why use them?
- Simpler to read code
- touch detection
- scaling previously "unscalable" objects

## Generic functions
### egpScaleOutline(ID,Scale)

Lets you scale outline objects without it breaking on outline circles, Parameters are the objectID and the scale.

### advTouching(Obj1,Obj2)

Advanced version of generic touch code, returns 1 if Obj1 and Obj2 are touching.

### simpleTouching(Obj1,Obj2)

Simple version of touch code for backwards compatibility, only detects it when the middle of Obj1 is inside the other object.

## Text Functions

### Number = egpBackShadowText(ID,String:string,Pos:vector2,ColourFG:vector4,ColourBG:vector4,Offset:vector2)

Creates a text object with a back shadow, Contains many parameters although all but ID, String and Pos can be ignored

**BEWARE CREATES 2 OBJECTS, MAKE SURE TO INCREASE ID FOR NEXT OBJECT BY 2**

Optional variables:
- ColourFG
- ColourBG
- Offset


### egpAdvTextAlign(ID,VertA,HorizA)

Allows text alignment for back shadow text objects, ID should be return value for the back shadow object

### egpAdvTextScale(ID,Size)

Allows scaling for back shadow text objects, ID should be return value for the back shadow object

### egpAdvTextRotate(ID,Angle)

Allows rotation for back shadow text objects, ID should be return value for the back shadow object
