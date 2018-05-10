# Saturday, 5 May 2018, 16:09

Just started up this project after thinking of it, I think, last night? Very recently anyway. The premise of the game is to demake the first three _v r_ games in Bitsy as a way to play around with it as a tool and have an actual objective. I'm also just interested in this because all three of those games were really focused on the engine (Unity) and so to remake them in a new (incredibly limited) engine feels like a fun challenge that might help me learn something and raise some ideas about the original games back up to the surface.

My initial foray was just to make a title screen for the collection, which I managed okay. Found out you can have multiple palettes which makes life easier by a lot. So the title screen is just wall tiles in the shape of letters to spell out _v r 4_ and the "title" of the game is, for now, "Pippin Barr presents..." so that that comes up in the initial dialog and then the title of the game.

Next things:
- transition from the main title to the next thing.
- the question of whether there should be a menu system or just the sequence of the games (I think the latter since there's no particular reason why any of these will be all that long? Or... should there be?
- should this actually be called 'b r' (for "Bitsy Reality"?) and thus b r 1, b r 2, b r 3? That would be kind of funny. But then I also like the idea that this, too, is a _v_irtual reality and so constitutes _v r 4_? But perhaps a menu system is going to be appropriate...

An immediate problem:
- you can't hide things inside walls in this engine, which will make v r 2 really difficult to remake. Have to give some more thought to what it means for something to be inside something else and not visible/experienceable. The first option in my head right now would be that you could draw a wall tile that has the "real object" inside it, but then you would fill in the rest of the tile so it becomes a white square. So the drawing is sort of "in there" in the sense that it was drawn at one time (maybe I could even do that final filling process right at the end? Interestingly version control would then be available to uphold my claim the things are "really in there"? That's intriguing.)

---

# Sunday, 6 May 2018, 12:55

Performed the important task of actually making an initial sketch of the room from v r 1. It was (perhaps predictably) unsatisfying. It doesn't look remotely like the game (or the original).

I wrote about this in my commit message, but a key aspect of the project that became apparent is the question of whether I'm trying to recreate the games as they were when finished, or whether I'm trying to follow the same principles of developing those games, but in a new engine. It makes most sense to me that I'm doing the latter - making v r 1 again, but with the constraints and nature of Bitsy as a new set of formal constraints, distinct from those of Unity.

Bitsy makes some stuff really hard. If I want to make versions of the games that actually evoke the spirit of the original games, it's going to be a challenge. There's a huge amount loaded onto the visual possibility of low resolution sprites/tiles. The obvious temptation (perhaps necessity) is to make highly specialised sprites in order to get a little bit of detail and expressivity out of it all. Given that the grid is relatively small, and given that you only have one colour to paint any given sprite/tile in, you need to leverage the fact of the (still small) resolution of the tile/sprite itself to get some subtlety. I've seen other Bitsy games doing this so impressively, and the amount of work involved hadn't really registered until just now.

At the same time, I don't want to get too deep into the 'beauty' of these things, since that's not really the idea? The idea is still pretty utilitarian, but I need to evoke the original settings (u r 1, Marfa) and contexts (the bed, radiator, plinths, water, etc.). So it turns into a tile-based drawing challenge perhaps more than anything else, at least at the base level of evoking the scene. And _then_ the philosophical elements around the interactions, the reconfigurations, the representational possibilities (of water, of hiding) and so on come in.

So next task will be to draw myself a better version of v r 1. I'm starting to seriously think I should demake them individually, though, and then just create a menu for the package itself which constitutes v r 4. I think it could be hellish trying to manage three separate games in one? Biggish decision though? Or not? Unsure.

---

# Thursday, 10 May 2018, 12:06

Just wanting to list the configurations in the original v r 1 so I can think about them:

- Start (outside default room)
- Door down
- Door in floor (as in you fall down into the room)
- Door to door (gives us a spatial requirement)
- Floating objects (sounds impossible?)
- Floating room (oh boy)
- Hole in floor (hmmm)
- Intersection
- Lean (one leaning on another)
- Locked out
- No light
- Organised
- Pieces (in disorder)
- Sunken (into the ground, but oriented normally)
- Upside down (huh...)
- Window to window
- End (inside default room with the door closed and 'locked')

Also here is a picture of the default configuration of the room:

![](images/v-r-1-default-room.png)

12:12

A small addendum to this. There are 17 rooms including start and end in the game, numbered 1-17 and then displayed in random order except Start and End. The order of rooms in the Unity UI is like this:

- Intersection
- Door down
- Door in floor
- Door to door
- Floating objects
- Floating room
- Hole in floor
- Lean
- Locked out
- No light
- Organised
- Pieces
- Sunken
- Upside down
- Window to window

And then we have Start and End on either side. But it probably doesn't matter since the middle 15 are randomised at run time I believe?

---

# Thursday, 10 May 2018, 13:57

Having spent a little time trying to construct the initial v r 1 room in Bitsy I thought I'd write some notes about the thoughts and questions that has triggered. Here's what I came up with in that session alongside the Unity version:

![](images/v-r-1-default-room-bitsy-attempt-1.png)
![](images/v-r-1-default-room.png)

So first of all there are _questions of legibility_ at the outset, notably if we imagine someone playing this game who has no familiarity with either v r 1 or u r 1:

- Does the radiator look like it's meant to be a radiator?
- Does the bed look like a bed or a big weird tv?
- etc. Does anything look like the thing it's meant to evoke? And given that the original room (u r 1) is kind of _about_ the evocation of some sort of space that a human might be in and what kind of person and so on?

There are also something like _question of spatiality_?

- The door is currently bird's eye but ought to be in this kind of fake tilted perspective.
- Right now the window wall is a full tile higher than the opposite wall. Could this be forgiven as a trick of perspective? It's like this out of a kind of necessity: the window wall needs to fit both a window and the radiator below the window - that's non-negotiable and can't be done in a single tile I think. (Not to mention that the wall should be higher than the avatar!) The back wall is one tile out of nervousness about showing the bed, trunk, and tube... if I were obeying perspective they would be flush with the base of the wall and thus occluded - with a two-tile-high wall they would be completely invisible, which isn't okay.

And just to break out of that format, since I'm not sure it was helping, I think there's an overriding need (that overrides space and perspective) that you can definitely see all the items in the room. That means: window, radiator, bed, trunk, tube. That strikes me as non-negotiable.

I kind of like how this does somewhat relate to the underlying Schneider reference? His work is about spatiality and the seen and unseen and spatial composition. It's funny to grapple with it in this highly constraint way. It's in some ways a way of reaching for some of the ideas around the difficulties of craft that he works with? He struggles with imperfect materials to make things identical, perfect, I'm struggling with a perfect materials to make things legible, humanised, real.

I see a need to make the room one tile taller (at least) to allow for the door to have an extra tile for 3Dness, and to better represent the space between the bed and the window wall.

But that brings me to the other question, which is the _default room relative to reconfigurations/transformations_. It's one thing to successfully make a version of the default room, it's another to be able to then transform that room in the 'same' ways as the original game did. That's a whole other kettle of fish I'll write about separately, but for now just let me note that there are fundamentals like: can you fit two the rooms end to end on the screen in the first place? That's a hard limit, since it makes no sense to me to spread any given scene across two rooms. I mean, maybe if I have to, but I prefer the totality being on one screen.

So there's complexity going on here, quite a lot of it.
