BIRT is a huge mess of classes. For newbies like me, it is very hard to understand what's going on.

I'll try to collect what I think about the class model.

## IArea

Classes which end with `Area` (instances of `IArea` interface) are (I think) part of the IR (intermediate representation).
At least they represent the logical output of the report.
They have a known x-y-position and a known (or easily computable) width and height.
But their position is not yet final.
The position can be changed as the result of the page-breaking.

An important special case of an `Area` is the `ContainerArea`. This class and subclasses provide a `split` method which is called when the area does not fit as a whole on the current page.

An `Area` also has a parent area. This means that the logical layout (or each page?) is essentially a tree of areas.

Areas are usually created in the `AreaFactory`, in the method `createNewArea`. This method receives three arguments:

- The parent area (`IArea`)
- The layout context (essentially I think this is for managing many variables during the creation process)
- The content (`IContent`).

So, areas are basically created from corresponding `IContent` instances.

## IContent

etc...

TODO:
  - Content
  - Item
  - Handle
  - Design