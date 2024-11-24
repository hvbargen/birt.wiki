# Images

Images need an alternative text (`altText` attribute).
Note that this property is a JS expression, you you need to enclose it in quotes.

Example:

![image](https://github.com/user-attachments/assets/f7c65ddf-e6d9-4890-84e3-e30a923fc271)

(The text is German here).

If the image is actually text (for example, if you use a SVG image for rotated text), there should also be an `actualText` attribute.

**However, the attribute `actualText`is not yet available in BIRT.**

If the image is just eye-candy and does not belong to the actual content, it must be marked as an artifact using the `Artifact` tag.

**However, this tag is not yet supported/tested.**