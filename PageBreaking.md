# How the page-breaking works

**This is really a wild guess - I don't really know how this works!**

For page-breaking, one must use the "Fixed Layout" preference:

![image](https://github.com/user-attachments/assets/c6ef7090-5b2a-407a-baa9-0757a99a2857)

I think that the the page-breaking somehow starts at this point:

The IR has created a logical structure of the report content.
This IR is no longer connected to the data sources, all the eg. JDBC processing was already performed in the process of creating the IR.
The IR assumes an infinite page height, but it can contain "hard page break" instructions eg based on the page-break interval or the page-break-before "always" property value.

The page-breaking based on the actual page size (e.g. an A4 portrait page is 297 mm high) comes into play when e.g. the PDF emitter is used.
So this happens in the `RenderTask` phase (?).

The page-breaking algorithms seems to work like this:
It manages an y-value and a maximum y-value for the current page.
The layout object in the IR already have a known (or computable) height.

If the height of the current layout object does not fit onto the current page,
then (depending on its page-break properties) the algorithm tries to split it.

Splitting means that the layout object is divided in two parts:
The first part, with a height that hopefully still fits onto the current page (it is split recursively to achieve this!), and the rest which goes to the next pages.

Look for `split` methods in the code.

One example is the `split` method in the `BlockContainerArea` class.

[Page breaking and PDF tagging](PageBreakingPDFTagging)
