# Welcome to the Kanoodle Extreme Solver wiki!

Kanoodle Extreme, cousin to the original Kanoodle and Kanoodle Genius releases, is a fun portable puzzle game that consists of 12 unique puzzle pieces (or molecules) that may be arranged in a 2D (like a table-top puzzle) or 3D (pyramid) fashion to solve over 300 puzzles provided in the Kanoodle instruction book.  The pieces and puzzle booklet store conveniently in a plastic box, that also serves as the board for laying out puzzles, making it a great game for traveling and playing on-the-go.

![Kanoodle puzzle game](./img/2021-07-27_15-12-01_061.jpeg)

[insert image of sliding and 2d games?]

In Kanoodle Extreme, there are three types of puzzle games to choose from:

1. "Sliding" 2D puzzles, which prescribe 5 specific pieces that must be laid out to fill a small 2D space and then incrementally gets harder by adding one piece to the mix and sliding the board out to reveal a slightly larger space to solve.  Each puzzle progresses to 9 total pieces.
2. 2D puzzles, where a full 12-piece board is prompted with a few starting pieces in place, and you must complete the puzzle by placing the remaining pieces to fill the board.  Games get progressively harder with fewer prompting pieces in place to begin more advanced games.
3. 3D puzzles, where all 12 pieces are used to build a 6x6x6 pyramid.  Games get progressively harder, with beginner games (level 1) starting with 10 pieces in place, and you must solve the remaining 2 - all the way to level 100 where you may be prompted with 2 pieces in place, and you must successfully place the remaining 10 to complete the pyramid.  3D puzzles are much more difficult, relative to the 2D, because each piece must be oriented in 3 dimensions to interlock with other pieces on different levels of the pyramid.

## Background on why I undertook this project

In June of 2020 my son Will  received Kanoodle Extreme as a birthday gift.  We love playing games as a family, and Will especially likes fast paced interactive games that we can all play together.  He tinkered with the Kanoodle puzzles for a few days, but seemed to quickly lose interest as the puzzles became more difficult (and frustrating), and probably due to the individual nature of the game.  The pieces and board sat on our kitchen table for days, unused, and at some point over the summer I decided, rather than spend my breakfast time thumbing through news and social media on my phone, I would start at the very beginning of the puzzle book and work my way through the increasingly difficult 2D puzzles. Mind you, this was during the peak of the pandemic, and I was working fully remote, so what would normally be the morning commute hours offered me the time to become consumed in the puzzles before I started (and admittedly, sometimes during) the work day.

![Kanoodle puzzle game](./img/2021-07-27_15-12-22_912.jpeg)

After a few weeks, I had successfully completed ALL of the 2D and sliding 2D puzzles and, with some trepidation, I proceeded on to the 3D pyramid puzzles.  I worked my way through puzzles 1-10 probably in a single morning - fitting only two or three pieces was very easy.  Levels 11-20 became a bit harder as you need to consider more alternatives for how certain pieces can fit, and you begin to realize that some pieces, like light green, dark blue, are more restrictive in the possible ways to fit them on the board, and therefore can help provide a clue if you can figure out how they should be placed first.  Progressing into the 20s and 30s things got much more challenging, and I was finding that it would take me 15-20m to solve one puzzle.  By the time I hit the mid 40s, I was failing to solve the puzzles during my morning's coffee, and would have to leave the partially solved puzzle on the table and obsess over it until the next day, or lunch break.

Eventually, I realized that the time it was taking me to solve each individual puzzle in the 45-50 range was becoming unsustainable - and knowing my own obsessive personality, this would become a huge time sink and unhealthy added stressor, if I were committed to finishing the remaining 50 3D puzzles.  Coming to terms with this means I know enough about myself to know when it's the right time to put something down - but what I also know about my self is that I wouldn't be able to do so, until all of the puzzles were solved.  And that's when the engineer inside kicked in - I needed to solve all the puzzles... at once.  IF I could find a way to solve the "meta" puzzle, I then would have the solution to every one of the remaining 50 puzzles in the Kanoodle book, plus ANY possible puzzle prompt that could be devised even beyond the 100 published puzzle prompts.

And so, Kanoodle for me went from solving a puzzle, to solving an engineering problem.

## How do you automate solving a 3D puzzle?  

The easiest approach, from a logic standpoint, would be to brute force a solution.  Figure out all the possible ways that a given piece can fit on the board, and iteratively add and remove pieces into valid positions until you have a solution.

In order to test this approach and attempt to create a "Kanoodle Solver", I would need to define a few important things about the construct of the Game - i.e. the Domain model.  What is the Domain Language that I would use to describe the Kanoodle game?  We have a board, puzzle pieces, each piece is a distinct Color and Shape, pieces may be Placed on the board, pieces can Rotate and have a Position on the board.  The board itself would need some kind of coordinate system to define specific points or locations on the board.  Thinking through this a bit more, I quickly realized that I would eventually end up creating a form of pyramid-coordinate system and an associated algebra for how the molecule/pieces can turn, rotate, and orient in three dimensions, and ultimately develop an algorithm for placing, testing in-bounds fit, detecting collisions until all pieces are on the board.  It would be quite an undertaking - but in my mind, it seemed feasible and likely to take much less time than solving 50 more puzzles by hand.

![Kanoodle puzzle game](./img/2021-07-27_15-17-39_371.jpeg)

## A 3D Pyramid Coordinate System

One of the first things that I needed to define was a coordinate system to describe the various points or "locations" on the pyramid.  The most logical system that I could think of is a simple 3-dimension X, Y, Z system.  Assuming the board is always oriented such that you are always looking at a face of the pyramid (as is the case with the Kanoodle board layout), the X axis runs left-to-right, Y axis runs front-to-back, and the Z axis runs from bottom-to-top of the pyramid.

![Kanoodle puzzle game](./img/coordinates.PNG)

Locations are described as [X, Y, Z].  Therefore the lower left corner of the pyramid would be represented as [0, 0, 0], lower right would be [5, 0, 0], the rear base is [0, 5, 0], and the tip of the pyramid is [0, 0, 5].  Here are some more examples of how the coordinate system applies to the visual representation of the pyramid used in the Kanoodle Extreme instructions.

![Kanoodle puzzle game](./img/coordinates2.PNG)

## Defining Pieces
Pieces can be thought of as molecules made up of atoms. Each molecule is unique in shape and color.  Some contain four atoms, and others contain five.  The domain language I used was that Pieces are composed of Nodes.

When we consider how Pieces fit onto the board, we need to acknowledge a few things:

### Piece Shape definition
In order to place a piece on the board, we need to specify "where" or which location that piece is being placed - however, pieces based on their shape will have four or five distinct locations that they will occupy on the board.  Therefore, the notion of placing a piece on the board will require two things - a) the concept of a Root Position for the piece which will represent the location where the piece is placed, and b) a specification of the location of the other Atoms in the Molecule relative to the Root.

![Kanoodle puzzle game](./img/offset.PNG)

### Piece rotation and orientation

When we think about how pieces can rotate and be oriented in different ways for a given root location, we need to define a way to represent that rotation behavior.

If we start with the assumption that a given piece has a default starting Orientation, with a root position and Nodes offset from the root in a pre-defined direction, we can define a system of Rotation based on that default starting position.  Wrapping my head around how rotation occurs in a 3D honeycomb system proved to be much harder than I expected.  My first approach was to think about rotation occurring on each of the three axes - just like how we describe rotation of an airplane in terms of X, Y, and Z as pitch, roll, and yaw.  

![Kanoodle puzzle game](./img/PitchRollYaw.png)

Unfortunately, in the honeycomb/pyramid paradigm this construct doesn't work well, because the concepts of pitch and roll start to break down.  It even becomes more complex when you consider how a piece could rotate across two or more axes at the same time - e.g. if I begin with a piece laying flat, and pitch it up slightly, and roll it over another axis - is that even a valid position?  The answer turned out to be _No_ - under the three-axes of rotation model, there are orientations you could arrive at that are not valid placements on the game board.  For example...

![Kanoodle puzzle game](./img/2021-07-28_14-02-16_555.jpeg)

The image above shows a placement of the Gray piece that appears at first glance to be valid, but in fact it is an invalid placement.

![Kanoodle puzzle game](./img/2021-07-28_14-05-24_934.jpeg)

Another view of the same placement shows that the Gray nodes are sitting directly atop the light-blue nodes on the lower level of the pyramid.

![Kanoodle puzzle game](./img/2021-07-28_14-02-32_071.jpeg)

Leaning the Gray piece in the opposite direction, parallel to the right face of the pyramid, leads to a valid placment and you can see how the Orange piece is able to fit nicely (validly) in the space provided.

![Kanoodle puzzle game](./img/2021-07-28_14-05-41_173.jpeg)

Another view of the Orange piece placement shows that the nodes fit _in between_ the light-blue nodes on the level below.

This required me to go back to the drawing board to redefine a new model for how pieces may rotate for orientation on the board.  I blocked out of my mind any notion of axes of rotation, and tried to look at the problem from a clean slate.  How is it that there are some valid rotations, and some invalid?

Eventually, I noticed a couple things:

1. All rotations of flat pieces (i.e. in 2D space along the base of the pyramid) were valid.  I can turn a flat piece into five distinct positions and they always work as valid orientations.
2. When I tilt a flat piece up into a leaning position - sometimes, it is a valid orientation, and sometimes when I lean the piece in the opposite direction, it is invalid - as we saw with the example of the Gray piece above.
3. The valid orientations were always leaning parallel with the nearest face of the pyramid.

Which logically made sense! The reason point #1 above is true is because flat pieces are always parallel with the bottom face of the pyramid.  If I transpose that same piece to any of the three other faces (or simply rotate the entire pyramid) I can perform the same valid rotation of the piece.  The concept of leaning is simply orienting the piece to be parallel to a given face of the pyramid.

Therefore, I decided to redefine the model for piece positioning in terms of 

1. A default orientation of a given color piece, which is defined by a root node and a pre-defined layout of nodes offset from the root to define Shape
2. Placement of the root node onto a location on the board defined by the coordinate system
3. A concept of Rotation along a single planar dimension (i.e. flat rotation) to define different possible orientations of the starting position.  In the Rool/Pitch/Yaw paradigm, the type of rotation I am describing is Yaw
4. Transposing the rotated piece onto one of the four planes of the pyramid
5. Describing whether the piece is oriented parallel to the plane or not (i.e. is it leaning relative to the side of the pyramid)

## A System for Piece Placement
Placing a piece on the board is simply the concept of defining where the root node of a given piece resides.

![Kanoodle puzzle game](./img/actual.PNG)

In the image above, the Yellow piece has been positioned with the root node sitting at [1,0,0].  Therefore, the location of each node in the Yellow piece can be calculated using some simple coordinate algebra.

```
[Actual Node Position] = [Root Node Position] + [Node offset from Root]
``` 

You can see the calculated actual positions in the example above.

### Rotation
I defined Rotation as the counter-clockwise turn of a piece on the flat plane, i.e. as though the piece is sitting flat on the table.  Given the honeycomb layout of the Kanoodle board, there are 5 distinct orientations of a piece as you rotate from the root position - the 6th rotation returns you to the starting position.  Therefore, when describing the orientation of a piece on the board, I assume there is a starting default orientation and then assign a value 1-5 to describe the counter clockwise rotation of that layout, keeping the root node in place.

![Kanoodle puzzle game](./img/2021-07-27_15-13-07_652.jpeg)
![Kanoodle puzzle game](./img/2021-07-27_15-13-40_658.jpeg)
![Kanoodle puzzle game](./img/2021-07-27_15-13-45_846.jpeg)
![Kanoodle puzzle game](./img/2021-07-27_15-13-50_079.jpeg)
![Kanoodle puzzle game](./img/2021-07-27_15-13-55_942.jpeg)
![Kanoodle puzzle game](./img/2021-07-27_15-13-59_778.jpeg)

The five images above depict the five rotation positions of the Gray piece, the sixth rotation returning the piece to the original position.

### Relative Plane
Assigning a relative plane solves the problem of rotating along multiple axes.  If we specify that a piece is placed relative to one of the pyramid faces, it implies a roll or pitch of the piece such that it is always sitting parallel to that face.  This will always result in a valid "lean" of the piece, stacking the Atoms in the proper pyramid structure.

![Kanoodle puzzle game](./img/planes.PNG)

### Lean
The concept of Lean is a binary condition of whether the piece is lying parallel to the base of the pyramid, or if the piece is tilted up parallel to the relative Plane.  Lean is always performed relative to the X axis, which should align the piece parallel to the front face of the pyramid. If `Lean == true`, then the piece is rotated by keeping the root node and any other nodes on the same row in place and rotating the remaining pieces up to a parallel alignment with the face of the pyramid.

### Order of Operations
To place a piece on the board, the following sequence of steps are performed

1. Start with the default starting layout for a given shape and set the location of the root node
2. Apply Rotation to rotate the shape relative to the root node in the flat/base plane
3. Apply Lean to tilt the shape up from the flat position to the leaning position, relative to Plane 0 (the front face of the pyramid).
4. Transpose the shape onto the relative plane

The following example help bring these steps to life. In this example we will assume the following:

1. We are starting with the default layout of the Red piece
2. We will rotate to position 2
3. We are assuming `Lean == true`
4. We will transpose to Plane 2 (Left face)

![Kanoodle puzzle game](./img/2021-07-27_15-16-31_357.jpeg)

In this first image (above) you can see how the Red piece is initially placed with the root node at location [4,1,0] in our coordinate system.  Notice that the piece itself extends out of bounds, off of the board.  This is ok for the initial placement, and is even necessary to achieve some valid positions after the following steps are applied.

![Kanoodle puzzle game](./img/2021-07-27_15-16-37_601.jpeg)

In this second figure, we've rotated the starting position 2 steps - again, rotations are counter-clockwise.

![Kanoodle puzzle game](./img/2021-07-27_15-16-47_747.jpeg)

The next step is to lean the piece. Lean is always performed relative to the X axis or parallel to the front face of the pyramid.  In the image above, I've used the Gray piece to hold the leaning Red piece in valid position.

![Kanoodle puzzle game](./img/2021-07-27_15-16-58_332.jpeg)

And, in the final step, we transpose the leaned piece onto the desired plane.  In this example we are transposing onto plane number 1, the left face of the pyramid. The result of this transpose step is the same as if you rotated the entire board 1/3rd of a full rotation counter-clockwise.  

The end result of this sequence is how you would achieve the starting position for the Red piece in Puzzle #82 in the Kanoodle instruction book.

![Kanoodle puzzle game](./img/2021-07-28_16-47-46_638.jpeg)

Each of the steps above can be represented as Coordinate Algebra formulas (which I will dive into more below), and the net result can be described as a final Actual Location of each Node of the piece.  In this example, the actual location would be described as follows:

![Kanoodle puzzle game](./img/final_placement.PNG)


## Codifying the Placement System - Honeycomb Pyramid Coordinate Algebra

The following functions are part of the `Piece.cs` class. Check here for the latest code - https://github.com/benelder/Kanoodle/blob/master/Kanoodle.Core/Piece.cs

### Rotation Algebra
Rotating a piece in the flat X-Y plane assumes you start with the default piece orientation, which is equivalent to `Rotation == 0`.  The algebra for calculating the net effect on a given Node of rotating to a value of 0-5 is as follows:


```csharp
private Location Rotate(Location location) 
{
     if (Rotation == 0)
         return location;

     if (Rotation == 1)
         return new Location { X = -location.Y, Y = location.X + location.Y, Z = location.Z };

     if (Rotation == 2)
         return new Location { X = -(location.X + location.Y + location.Z), Y = location.X, Z = location.Z };

     if (Rotation == 3)
         return new Location { X = -location.X, Y = -(location.Y + location.Z), Z = location.Z };

     if (Rotation == 4)
         return new Location { X = location.Y, Y = -(location.X + location.Y + location.Z), Z = location.Z };

     if (Rotation == 5)
         return new Location { X = location.X + location.Y, Y = -(location.X + location.Z), Z = location.Z };

     throw new Exception("invalid Rotation");
}
```

### Lean Algebra
Applying lean is always calculated relative to the X-Z plane, or the front face of the pyramid, and occurs in the positioning order-of-operations prior to transposing onto another plane.  This makes the lean calculation very simple.  If no-lean, return the flat orientation which we are starting with.  If `Lean == true`, then X is unchanged, `Y = 0` always and `Z = offset.Y` always.  Important to note, the coordinates referenced here are the *relative-to-root offset* values, not absolute positional coordinates of the piece placement.

```csharp
private Location ApplyLean(Location offset)
{
     if (Lean)
     {
          return new Location { A = offset.A, B = 0, G = offset.B };
     }
     else
     {
          return offset;
     }
}
```

### Transposing to Relative Plane
Transposing to a plane is always done from the default position which is relative to the X-Z plane (Plane 0) or the front face of the pyramid.  Therefore, there are two other planes that we can transpose to, 1 and 2 (right face and left face respectively).

Again, this calculation returns the relative offset of a given node relative to the root, not the final placement coordinates.

```csharp
private Location TransposeToPlane(Location origin)
{
     if (Plane == 0)
     {
          return origin; // transposition is based on Plane 0, so no change if Plane == 0
     }

     else if (Plane == 1)
     {
          return new Location { X = 5 - (origin.X + origin.Y + origin.Z), Y = origin.X, Z = origin.Z };
     }

     else if (Plane == 2)
     {
          return new Location { X = origin.Y, Y = 5 - (origin.X + origin.Y + origin.Z), Z = origin.Z };
     }

     throw new Exception("Plane must be between 0 and 2");
}

```

## Brute Forcing a Solution
The approach I took to brute forcing a solution for a given Kanoodle puzzle prompt is the following logical steps:

1. Build an in-state collection of all possible valid positions for each puzzle piece
2. Load a game state onto the board
3. Recursively, place a piece on the board and check for validity. If not a valid placement (out of bounds, or colliding with another piece) remove the piece and try another. If valid, keep the piece there and move to the next color piece and repeat.  If all possible positions of a given color piece have been tried unsuccessfully, bubble up and continue.

Step 1 above is accomplished by looping through..
- for all color pieces
 - for all possible root positions
  - for all possible rotations
   - for each plane
    - for both Leaning and Not-Leaning...
record the absolute position of the resulting location of the piece.

There will certainly be many duplications of the same absolute position for a given color piece, so we only add unique positions to the collection.

Based on this approach, here are the total number of unique valid positions for each color:

Lime 336

Yellow 480

Dark Blue 96

Light Blue 336

Red 360

Pink 168

Green 480

White 288

Orange 480

Peach 240

Gray 240

Purple 720







