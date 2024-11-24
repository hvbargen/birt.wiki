# How the page-breaking is important for correct PDF tagging

For a correctly tagged PDF, a multi-page table must be a single `Table` element in the tag structure.

And each output on a PDF page must be either marked as an artifact or associated with a tag element in the tag structure.

The PDF emitter creates and manages the tag structure as following:

Internal to the PDF emitter, in the `PDFPageDevice` class itself there are three attributes, which all point into the same tree structure:

	PdfStructureTreeRoot structureRoot = null;
	PdfStructureElement structureDocument = null;
	PdfStructureElement structureCurrentLeaf = null;

The important one is `structureCurrentLeaf`. As its name says, this point to a leaf (could be a non-leaf node as well) to which the following content is associated. The other two variable just point to the tree's root and the document node, which is always the one and only direct child of the root node.

The node internals are mostly internal magic needed by the OpenPDF library.

When rendering output, the `PDFPageDevice` class calls `beginMarkedContent` with the `structureCurrentLeaf`, unless it is inside an artifact.

When opening an `IArea` object, the `PDFRender` method `visitChildren`calls `pushTag`, which adds a tag as a child to the `structureCurrentLeaf` node and makes this child the new `structureCurrentLeaf`. After visiting the container`s children, the method calls `popTag`, which makes `structureCurrentLeaf` point to its parent.

This works fine, but not for page-breaking, because the information that the table on page 2 is still the same as the one on page 1 is lost.

The idea for solving this is:

When we split an object, we must store this information. To be more precise, if an object is direct part of the "rest" in a split operation (first, rest), then it must "remember" which object "first" was. On subsequenct pages, all parts must point to the *same"* first, e.g. a table on page 3 of a long table must know it comes from the table on page 1, not the table on page 2.

And we need a mapping of these objects to nodes in the tag tree.

In our table example, the table on page 3 must know that it really is page-breaking result coming from the table on page 1, or more precise, that it should use the same tree node as the table on page 1.
