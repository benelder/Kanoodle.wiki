# Welcome to the Kanoodle wiki!

Kanoodle is a fun portable puzzle game that consists of 12 unique puzzle pieces (or molecules) that may be arranged in a 2D (like a table-top puzzle) or 3D (pyramid) fashion to solve over 300 puzzles provided in the Kanoodle instruction book.  The pieces and puzzle booklet store conveniently in a plastic box, that also serves as the board for laying out puzzles, making it a great game for traveling and playing on-the-go.

In Kanoodle, there are three types of puzzle games to choose from:

1. "Sliding" 2D puzzles, which prescribe 5 specific pieces that must be laid out to fill a small 2D space and then incrementally gets harder by adding one piece to the mix and sliding the board out to reveal a slightly larger space to solve.  Each puzzle progresses to 9 total pieces.
2. 2D puzzles, where a full 12-piece board is prompted with a few starting pieces in place, and you must complete the puzzle by placing the remaining pieces to fill the board.  Games get progressively harder with fewer prompting pieces in place to begin more advanced games.
3. 3D puzzles, where all 12 pieces are used to build a 6x6x6 pyramid.  Games get progressively harder, with beginner games (level 1) starting with 10 pieces in place, and you must solve the remaining 2 - all the way to level 100 where you may be prompted with 2 pieces in place, and you must successfully place the remaining 10 to complete the pyramid.  3D puzzles are much more difficult, relative to the 2D, because each piece must be oriented in 3 dimensions to interlock with other pieces on different levels of the pyramid.

In June of 2020 my son Will  received the Kanoodle Extreme version game as a birthday gift.  We love playing games as a family, and Will especially like fast paced interactive games that we can all play together.  He tinkered with the Kanoodle puzzles for a few days, but seemed to quickly lose interest as the puzzles became more difficult (and frustrating), and probably due to the individual nature of the game.  The pieces and board sat on our kitchen table for days, unused, and at some point over the summer I decided to start at the very beginning of the puzzle book and work my way through the increasingly difficult 2D puzzles during my morning coffee at the breakfast table. Mind you, this was the pandemic, and I no longer had a commute or plane flight to get to the office, so the morning commute hours offered me the time to become consumed in the puzzles before I started (and admittedly, sometimes during) the work day.

After a few weeks, I had successfully completed ALL of the 2D and sliding 2D puzzles and, with some trepidation, I proceeded on to the 3D pyramid puzzles.  I worked my way through puzzles 1-10 probably in a single morning - fitting only two or three pieces was very easy.  Levels 11-20 became a bit harder as you need to consider more alternatives for how certain pieces can fit, and you begin to realize that some pieces, like light green, dark blue, are more restrictive in the possible ways to fit them on the board, and therefore can help provide a clue if you can figure out how they should be placed first.  Progressing into the 20s and 30s things got much more challenging, and I was finding that it would take me 15-20m to solve one puzzle.  By the time I hit the mid 40s, I was failing to solve the puzzles during my morning's coffee, and would have to leave the partially solved puzzle on the table and obsess over it until the next day, or lunch break.

Eventually, I realized that the time it was taking me to solve each individual puzzle in the 45-50 range was becoming unsustainable - and knowing my own obsessive personality, this would become a huge time sink and unhealthy added stressor, if I were committed to finishing the remaining 50 3D puzzles.  Coming to terms with this means I know enough about myself to know when it's the right time to put something down - but what I also know about my self is that I wouldn't be able to do so, until all of the puzzles were solved.  And that's when the engineer inside kicked in - I needed to solve all the puzzles... at once.  IF I could find a way to solve the "meta" puzzle, I then would have the solution to every one of the remaining 50 puzzles in the Kanoodle book, plus ANY possible puzzle prompt that could be devised even beyond the 100 published puzzle prompts.

And so, Kanoodle for me went from solving a puzzle, to solving an engineering problem.

## How do you automate solving a 3D puzzle?  

The easiest approach, from a logic standpoint, would be to brute force a solution.  Figure out all the possible ways that a given piece can fit on the board, and iteratively add and remove pieces into valid positions until you have a solution.

In order to test this approach and attempt to create a "Kanoodle Solver", I would need to define a few important things about the construct of the Game - i.e. the Domain model.  What is the Domain Language that I would use to describe the Kanoodle game?  We have a board, puzzle pieces, each piece is a distinct Color and Shape, pieces may be Placed on the board, pieces can Rotate and have a Position on the board.  The board itself would need some kind of coordinate system to define specific points or locations on the board.  Thinking through this a bit more, I quickly realized that I would eventually end up creating a form of pyramid-coordinate system and an associated algebra for how the molecule/pieces can turn, rotate, and orient in three dimensions, and ultimately develop an algorithm for placing, testing in-bounds fit, detecting collisions until all pieces are on the board.  It would be quite an undertaking - but in my mind, it seemed feasible and likely to take much less time than solving 50 more puzzles by hand.

## A 3D Pyramid Coordinate System

One of the first things that I needed to define was a coordinate system to describe the various points or "locations" on the pyramid.  The most logical system that I could think of is a simple 3-dimension X, Y, Z system.  Assuming the board is always oriented such that you are always looking at a face of the pyramid (as is the case with the Kanoodle board layout), the X axis runs left-to-right, Y axis runs front-to-back, and the Z axis runs from bottom-to-top of the pyramid.

[insert image of coordinate axis system]

Locations are described as [X, Y, Z].  Therefore the lower left corner of the pyramid would be represented as [0, 0, 0], lower right would be [5, 0, 0], the rear base is [0, 5, 0], and the tip of the pyramid is [0, 0, 5]

## Defining Pieces
Pieces can be thought of as molecules made up of atoms. Each molecule is unique in shape and color.  Some contain four atoms, and others contain five.  The domain language I used was that Pieces are composed of Nodes.

When we consider how Pieces fit onto the board, we need to acknowledge a few things:

### Piece Shape definition
In order to place a piece on the board, we need to specify "where" or which location that piece is being placed - however, pieces based on their shape will have four or five distinct locations that they will occupy on the board.  Therefore, the notion of placing a piece on the board will require two things - a) the concept of a Root Position for the piece which will represent the location where the piece is placed, and b) a specification of the location of the other Atoms in the Molecule relative to the Root.

[insert image of root and offset]

When we think about how pieces can rotate and be oriented in different ways for a given root location, we need to define a way to represent that rotation behavior.

If we start with the assumption that a given piece has a default starting Orientation, with a root position and Nodes offset from the root in a pre-defined direction, we can define a system of Rotation based on that default starting position.  In Kanoodle Solver, I defined Rotation as the counter-clockwise turn of a piece on the flat plane, i.e. as though the piece is sitting flat on the table.  Given the honeycomb layout of the Kanoodle board, there are 5 distinct orientations of a piece as you rotate from the root position - the 6th rotation returns you to the starting position.

[Insert image of rotation]
