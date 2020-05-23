In the end I want to have the possibility to define boards in a plain-text file. For this a format needs to be defined, and the current available boards (and scenarios).

Current thought is something like (eg. for the vault board):
```
 + + +-+ +-+ + +-+ +-+ + +
  R b b Y b b Y b b b y b 
 + + + + + + + + + + + + +
  t D D Y b|p Y b b b y b 
 + + + + + + + + + + + + +
 |v b b h b b P b h b y b|
 + + + + + +-+-+ + + + + +
  d v b b b b b b b b y b 
 + + + + +-+ + +-+ + + + +
 >b v b b|b b b b|b b b b<
 + + + + + + + + + + + + +
  b v b|b b O O b b|p b b 
 + + + + + + + + + + + + +
  b v p|b b O O b b|P d d 
 + + + + + + + + + + + + +
 >b v b b|b b b b|b b y b<
 + + +-+ +-+ + +-+ + + + +
  c t b b b b b b b b y b 
 + + + + + +-+-+ + + + + +
 |b b b h b b p b h b y b|
 + + + + + + + + + + + + +
  d v b b b b d d d d y b 
 + + + + + + + + + + + + +
  b v b b b b y b b b b R 
 + + +^+ +-+ + +-+ +-+ + +
```
Flags will be listed separately as a list of coordinates, with 1,1 always being the top-left corner.

#### Especially the codes for the conveyor belts are up for discussion.
Legend:
* b: basic element
* h: hole
* 1 to 8: Starting positions
* R: Repair element
* O: Option element
* t: Rotator clockwise
* T: Rotator counter-clockwise
* p: Pusher 1-3-5
* P: Pusher 2-4
* c: Single-speed conveyor belt exiting left
* C: Dual-speed conveyor belt exiting left
* v: Single-speed conveyor belt exiting downwards
* V: Dual-speed conveyor belt exiting downwards
* y: Single-speed conveyor belt exiting upwards
* Y: Dual-speed conveyor belt exiting upwards
* d: Single-speed conveyor belt exiting right
* D: Dual-speed conveyor belt exiting right
* |: Vertical wall
* -: Horizontal wall
* \>: Vertical wall + lasermount pointing right
* <: Vertical wall + lasermount pointing left
* ^: Horizontal wall + lasermount pointing up
* _: Horizontal wall + lasermount pointing down

Problems: 
* Cannot handle pushers with two walls in a corner to choose from
* Cannot handle multiple lasers

Advantages:
* Staying visually close to the real boards.

Or is the version without + more easy to parse visually?
```
      -   -     -   -     
  R b b Y b b Y b b b y b 
                          
  t D D Y b|p Y b b b y b 
                          
 |v b b h b b P b h b y b|
            - -           
  d v b b b b b b b b y b 
          -     -         
 >b v b b|b b b b|b b b b<
                          
  b v b|b b O O b b|p b b 
                          
  b v p|b b O O b b|P d d 
                          
 >b v b b|b b b b|b b y b<
      -   -     -         
  c t b b b b b b b b y b 
            - -           
 |b b b h b b p b h b y b|
                          
  d v b b b b d d d d y b 
                          
  b v b b b b y b b b b R 
      ^   -     -   -     
```
Version where basic elements are spaces. I think this one is too difficult to create without mistakes:
```
      -   -     -   -     
  R     Y     Y       y   
                          
  t D D Y  |p Y       y   
                          
 |v     h     P   h   y  |
            - -           
  d v                 y   
          -     -         
 >  v    |       |       <
                          
    v  |    O O    |p     
                          
    v p|    O O    |P d d 
                          
 >  v    |       |    y  <
      -   -     -         
  c t                 y   
            - -           
 |      h     p   h   y  |
                          
  d v         d d d d y   
                          
    v         y         R 
      ^   -     -   -     
```
Basic elements are dots (actually the parser can be written to create a basic element out of everything it doesn't understand so it's up to the writer of the board):
```
      -   -     -   -     
  R · · Y · · Y · · · y · 
                          
  t D D Y ·|p Y · · · y · 
                          
 |v · · h · · P · h · y ·|
            - -           
  d v · · · · · · · · y · 
          -     -         
 >· v · ·|· · · ·|· · · ·<
                          
  · v ·|· · O O · ·|p · · 
                          
  · v p|· · O O · ·|P d d 
                          
 >· v · ·|· · · ·|· · y ·<
      -   -     -         
  c t · · · · · · · · y · 
            - -           
 |· · · h · · p · h · y ·|
                          
  d v · · · · d d d d y · 
                          
  · v · · · · y · · · · R 
      ^   -     -   -     
```

You can contribute by writing boards and scenarios in this format, or by helping me figure out the best way to define the format.