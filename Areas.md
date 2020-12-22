Describes the Area where the button with this linked text is shown. The syntax is simple, write in the first line of the script a new comment with the synatx: 
<br><br>**#STB-Area-{Type}**
<br>

You can also show the button in multiple areas by writing "///" and then the new Area.
<br> To display the Button in the Area, take the name of the Area to be displayed and replace the spaces of the Area with "_".
> # Areas
> * 3D_Viewport
> * UV_Editor
> * Image_Editor
> * Compositor
> * Texture_Node_Editor
> * Shader_Editor
> * Video_Sequencer
> * Movie_Clip_Editor
> * Dope_Sheet
> * Timeline
> * Graph_Editor
> * Drivers
> * Nonlinear_Animation
> * Text_Editor

> # Example
> ```python
> #STB-Area-3D_Viewport
>
> <your code goes here>
>```
>```python
> #STB-Area-3D_Viewport /// #STB-Area-Compositor
>
> <your code goes here>
>```