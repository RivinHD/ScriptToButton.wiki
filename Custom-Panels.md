Specify the name of the Panel this Text/Button is grouped to. 
The syntax is simple, write in the first line of the script a new comment with the syntax:
<br><br>**#STB-Panel-{name}**
<br>

The name can contain spaces and can be terminated with `///`. This can also be used to add [Areas](https://github.com/RivinHD/ScriptToButton/wiki/Areas) to the Button.

# Example
```python
#STB-Panel-This is my Panel

<your code goes here>
```
```python
#STB-Panel-My Panel /// #STB-Area-3D_Viewport

<your code goes here>
```