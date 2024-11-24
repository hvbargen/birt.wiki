To create output with BIRT, you have basically two choices:

You can use separate `RunTask` and `RenderTask`.

Or you can use a single `RunAndRenderTask`.

Note: This is how I *think* it works.

The `RunTask` executes the report and creates a logical representation of the output.
This is internally called "intermediate representation" or "IR" for short in the code.

This IR is then serialized to a file, usually with the suffix `.rptdocument`.

In the next step, one calls the `RenderTask` to deserialize the IR and generate the actual output, e.g. in the PDF format.
For different output formats, there are different so-called "emitters".

You can use the same IR to create output in different formats from the same data (without accessing the DB again), for example, to generate a `.docx` format and a `.pdf` format from the same data, by running a RenderTask twice with different emitters.

The serialized IR (`*.rptdocument`) is usually quite big or even huge, much, much bigger thant the resulting PDF.

With a `RunAndRenderTask`, AFAIK the **main difference is that there is no serialization and deserialization of the IR.**
However, the IR object structure is still needed in memory.

There are some differences apart from that:

- Using page variables only works with the two-step approach.
- Some of the (JS) events are not fired in the same order (?).
- And the page breaking results are not always the same when one compares the different approaches. I think this is a bug.