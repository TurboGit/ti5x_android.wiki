The goal here is to create a graphic that can be embedded (inlined) into the HTML help message.

* Create the graphic in SVG with Inkscape for example.
* Export this graphic in PNG (250 x 250 pixels max). Either export the whole page after having resized the page to the graphic or export the selection.
* Convert the PNG in base64

`$ base64 graph.png > graph.b64`

Then in the HTML help message.

* Start with:

`<P><IMG SRC="data:image/png;base64,`

* Insert the content of graph.b64

* End with:

`" ALT="<some description>">`
