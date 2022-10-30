Welcome to the annotation_tool wiki!

So here is small description with technicalities how application works:

1. Click any image in menu list (dot at right indicates that this image has some annotation and they are written to data file)
2. There are 3 labels on select (click) label (button) will indicate selection, then you can start draw annotation
3. Annotation can be modified, resized, moved or destroyed (On hover you will see small cross button `X` on click annotation will be destroyed)
4. On click to save changes all modification will be stored (written to data file) and will be available after next launch of application

Also if you click on already stored menu item changes will be loaded from data file.

There are few parameters in code to manage some properties:

Here in [`templates/index.html`](https://github.com/labadze/annotation_tool/blob/59551c272a6a896e6de5905407abcd107b57f131/templates/index.html#L70)
You can change annotation text, server url etc. 

