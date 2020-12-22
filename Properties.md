# Properties Syntax
The syntax is simple, write over the variable you want to add a new comment with the syntax:
<br><br>  **#STB-Input-{Space}-{Datatype}[-{Sort}]**
 <br>
 >  ## #STB
 > Symbolizes the Add-on name **S**ctip **T**o **B**utton.

 > ## Input
 > Defined that this comment is registered as an input.

 > ## Space
 > * **Panel**
 > <br>To show the property in the "Properties" Panel
 > * **Dialog**
 > <br>To show the property in a popup window when the button is pressed

 > ## Datatype
 > INFO: changes in Properties don't save the script to the disk 
 > * [String](https://github.com/RivinHD/ScriptToButton/wiki/String)
 > * [Int](https://github.com/RivinHD/ScriptToButton/wiki/Int)
 > * [Float](https://github.com/RivinHD/ScriptToButton/wiki/Float)
 > * [Bool](https://github.com/RivinHD/ScriptToButton/wiki/Bool)
 > * [Enum](https://github.com/RivinHD/ScriptToButton/wiki/Enum)
 > * [IntVector](https://github.com/RivinHD/ScriptToButton/wiki/IntVector)
 > * [FloatVector](https://github.com/RivinHD/ScriptToButton/wiki/FloatVector)
 > * [BoolVector](https://github.com/RivinHD/ScriptToButton/wiki/BoolVector)
 > * [List](https://github.com/RivinHD/ScriptToButton/wiki/List)
 > * [Object](https://github.com/RivinHD/ScriptToButton/wiki/Object)

> # [Sort]
> (only for Type: Input)<br>
 > [column, row]<br>
 > See [Sort Properties](https://github.com/RivinHD/ScriptToButton/wiki/Sorting) for further instruction

 > ## Examples
 > ```python
> #STB-Input-Panel-String
 > MyString = "This is my text"
 >```
 > ```python
 > #STB-Input-Panel-Int
 > MyInt = 3
 >```
 > ```python
 > #STB-Input-Panel-Float
 > MyFloat = 7.8 
 >```
 > ```python
 > #STB-Input-Panel-Bool
 > MyBool = True
 >```
 > ```python
> #STB-Input-Panel-Enum
 > MyEnum = ["dog",["dog", "cat", "bird"]]
 > ```
 > ```python
 > #STB-Input-Panel-IntVector
 > MyIntVector = [7, 1, 30]
 > ```
 > ```python
 > #STB-Input-Panel-FloatVector
 > MyFloatVector = [10.0, 2.0, 3.0]
 > ```
 > ```python
 > #STB-Input-Panel-BoolVector
 > MyBoolVector = [True, False, False, True]
 > ```
 >```python
 > #STB-Input-Panel-List
 > MyList = ['HI', 10, ('select',['select', 'remove', 'move']), True]
 >```
 >```python
 > #STB-Input-Panel-Object
 > MyObject =  bpy.data.objects['Cube']
 >````
