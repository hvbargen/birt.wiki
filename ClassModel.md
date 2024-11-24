BIRT is a huge mess of classes. For newbies like me, it is very hard to understand what's going on.

I'll try to collect what I think about the class model.

Classes which end with `Area` (instances of `IArea` interface) are (I think) part of the IR (intermediate representation).
At least they represent the logical output of the report.
They have a known x-y-position and a known (or easily computable) width and height.
But their position is not yet final.
The position can be changed as the result of the page-breaking.

TODO:
  - Content
  - Item
  - Handle
  - Design