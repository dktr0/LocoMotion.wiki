dancer;

dancer { url = "raccoon.glb"  };

x = { url="raccoon.glb" } ;


y = { nonExistentProperty = 7 }

dancer { x = this.nonExistentProperty } y;

dancer x;

y = dancer x;

dancer y { x = this.x + 2 }; // instantiate a second copy of model always 2 to the right

dancer x { x = this.x + 2 }; // this would also do the same thing, in this case

{ x = 7 } // this, by itself, is a Modifier

{ x: }

we could allow modifiers to be applied in any order?
dancer { x = 7 };
{x = 7} dancer;
{ x= this.x + 2 } dancer { x=7}; // x will be 9
-- two identical ways of doing the same thing:
-- dancer { x = this.x+2 } { x=7 }
-- {x = this.x+2 } { x=7} dancer

// the above is right associative, then, right?

{x=this.x+2} (dancer { x=7 })

Modifier
Dancer
Camera
Floor


do modifiers have a SuperCollider/Punctual-esque multi-channel notation in them? I like that idea...

{ x = [-2,0,2] } dancer; // makes 3 copies of the model!

what about compound objects ("accessorizing")?

{ url="raccoon.glb" } + { url="hat.glb", y=2 }

is that a kind of multi-channel idea?

{ x+=osc 1, y+=2 } dancer [{url="raccoon.glb",animation=3},{url="hat.glb",y=2}]

raccoon = { url="raccoon.glb", animation = 3};
hat = { url="hat.glb", y += 2 };
dancer { x+=osc 1, y+=2 } [racoon,hat];

or is the += unnecessary (in favour of simple =) because of the intervening "dancer"?.... probably still necessary.

pairwise operations:
[1,2,3] +: [4,5,6] ... [5,7,9]

combinatorial operations:
[1,2,3] + [4,5,6] [5,6,7,6,7,8,7,8,9]

data Statement =
  Assignment String Value |
  Dancer Modifiers |
  Camera Modifiers |
  Floor Modifiers

data Value =
  DancerValue Dancer |
  ModifiersValue Modifiers |
  StringValue String |
  IntValue Int |
  NumberValue Number

