# Important properties at report level

![image](https://github.com/user-attachments/assets/a1b4e2a5-d4e3-42de-bc28-be3c8bc2c6a0)

The `locale` property must be set. It is needed for the natural language.

The `pdfaDocumentTitleEmbed` property must be set to `true`.

The `pdfVersion` property should be `1.7`. Not sure if this is actually necessary.

The `pdfConformance` property must be `PDF.A1A` or `PDF.A1B`.
Note that BIRT does not support PDF/A-2 or newer at the time of this writing.
Probably one could use the newer versions as well once they are available.

The `pdfUAConformance` property muast be `PDF.UA-1`.
BIRT does not support PDF/UA-2 yet.

The `pdfaDocumentTitleEmbed` must be `true`.

The `title` property must be set. It should be in the same language as defined by the `locale` property.

Last but not least: You should specify a TrueType font for the `report` predefined style.
Note that even TOC entries need an embedded/subsetted font for PDF/A and PDF/UA.

![image](https://github.com/user-attachments/assets/51336d56-5799-46da-bdeb-f3e41d019216)

