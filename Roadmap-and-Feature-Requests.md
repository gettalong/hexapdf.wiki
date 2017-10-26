# Roadmap

- [x] More styling options for texts represented by TextFragment objects (text color, text rendering style, superscript, subscript, ...)
- [x] More general styling option for layout boxes (i.e. text fragments, inline boxes or text boxes), like background color, borders, links, ...
- [x] Custom styling of layout boxes via callbacks
- [ ] Support for OpenType tables that allow complex text layout (e.g. GPOS, GSUB, ...)
- [ ] Smart text extraction with positioning, i.e. for representing the text of a PDF page in a terminal
- [ ] New optimization option for images by using external image compressors
- [ ] Page-wise box layouting (i.e. how to arrange boxes on a page given certain constraints like width, height and stretchability)
- [ ] Optional Content Groups (layers)

# Feature Requests

Here you can list features that you would like to see in HexaPDF, one list item per feature.

- High level API to convert HTML to PDF

    > This can only be done once HexaPDF gained support for text layout similar to Prawn. But even then it is hard to do because a full HTML *and* CSS parser needs to be implemented, i.e. more or less a big part of a browser on top of HexaPDF. (gettalong)

- pdf form support.  Both making pdf forms and filling them

    > This will certainly be done. (gettalong)