# How to develop accessible reports?

I am *not* an expert in this topic. So take this with a grain of salt.

I will only write about creating **accessible PDF reports** with BIRT here.
If you want to create accessible HTML, Excel or Word output - I can't help you.

I'll assume that you know the basics of the PDF format and I'll use terms that are expected as known in this area.

# Accessible PDF means PDF/UA

Accessible PDF means PDF/UA. This is in a way a specialization of PDF/A, which needs a lot more information and has some restrictions.

The "UA" means "universally accessible".
That means it should be understandable for everyone, using assistive technology.

For example, I blind person or someone who cannot read could use a reader software to read the PDF aloud.
And a color-blind person or a person who cannot see good should be able to understand it as well.
That is, you must not use colors alone for transporting information, the font size must not be too small, the contrast must be good enough.
For images, there must be an alternative text describing the image.
The language must be specified.

Creating accessible output is quite difficult and one cannot just take an existing PDF document and "transform" it to be PDF/UA, at least not with a lot of manual work (which cannot be done automatically at the time of this writing).

So if you want to *automatically* generate documents (which is what BIRT is made for), you'll have to include everything which is necessary for accessibility directly during the generation.

There is an ISO norm for the PDF/UA format.

Currently, the plan is to support PDF/UA-1.

This is an older version. There is also PDF/UA-2, which tries to fix some design flaws in PDF/UA-1.
But let's try to create valid PDF/UA-1 first. Later on we might try to support PDF/UA-2.

What makes PDF/UA special?

- The basis is PDF/A (PDF for long-term archival), which means that the PDF must be self-contained and must not contain interactive elements.
- In particular, all fonts must be embedded/subsetted.
- The PDF must be tagged. More on this later.
- The PDF must be declared as being PDF/UA conformant.

There are more restrictions, but these are essential.

Is "PDF/UA conformant" the same as "accessible"?

Clearly not.
For a document to be accessible, there are several conditions that cannot be verified except by a human expert.
But for a PDF file, one could say that being PDF/UA conformant is a necessary precondition for being accessible.

Two examples:
- Only a human can decide if the reading order is logical.
- A table spanning more than one page must be one Table element in the PDF tag structure. But if there are two similar tables on two pages, software alone cannot tell if this is just a page-breaking artifact or if they are really two distinct tables.
 
How can one test if a PDF is PDF/UA conformant?

There are different programs to test this, but the best-known is the free (though not open-source) PDF Accessibility Checker (PAC).

Our goal is to create PDF/UA output with BIRT which passes the PAC validator AND which is really accessible.
The latter point cannot be tested automatically, as said before.
But we want to at least be able to create the logically correct tag structure, even for elements spanning multiple pages.

# Tagged PDF

A tagged PDF contains a tree of elements.
Such an element consists of a tag, e.g "TD" for a table data cell, and content.
The content is a sequence of other such elements or plain text.
The tag structure is similar to a basic HTML (no CSS) represantation of the report content.
The visisble elements must be marked and linked to the structure tree.

Furthermore, many documents contain elements which are not actual content, but (unimportant) artifacts.
Such artifacts can be e.g. border lines, page numbering info and other page header and footer conten, repeated header rows (when a table is longer than one page).

Whatever is rendered on the pages, it must be either be linked to a tag element in the structure tree or be marked as an artifact.

# What is needed in BIRT to generate PDF/UA?

- at [report level](report-level)
- [overall layout structure](layout-structure)
- [tables](tables)
- [lists](list-items)
- [grids](grid-items)
- [HTML dynamic text](html-text)
- [images](images)