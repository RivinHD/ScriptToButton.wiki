> # Properties Syntax
> The syntax is simple, put over the variable you want to add a new comment with the syntax:
<br><br>  **#STB-Input-{Space}-{Datatype}**
> <br>
> >  ## #STB
> > symbolizes the Add-on name **S**ctip **T**o **B**utton
>
> > ## Input
> > Define that this comment is registered as an input 
>
> > ## {Space}
> > * **Panel**
> > <br>To show the property in the "Properties" Panel
> > * **Area**
> > <br>To show the property in a popup window when the button is pressed
>
> > ## {Datatype}
> > * [String]()
> > * [Int]()
> > * [Float]()
> > * [Bool]()
> > * [Enum]()
> > * [IntVector]()
> > * [FloatVector]()
> > * [BoolVector]()
>
> > ## Examples
> > ```python
> > #STB-Input-Panel-String
> > MyString = "This is my text"
> >```
> > ```python
> > #STB-Input-Panel-Int
> > MyInt = 3
> >```
> > ```python
> > #STB-Input-Panel-Float
> > MyFloat = 7.8 
> >```
> > ```python
> > #STB-Input-Panel-Bool
> > MyBool = True
> >```
> > ```python
> > #STB-Input-Panel-Enum
> > MyEnum = ["dog",["dog", "cat", "bird"]]
> > ```
> > ```python
> > #STB-Input-Panel-IntVector
> > MyIntVector = [7, 1, 30]
> > ```
> > ```python
> > #STB-Input-Panel-FloatVector
> > MyFloatVector = [10.0, 2.0, 3.0]
> > ```
> > ```python
> > #STB-Input-Panel-BoolVector
> > MyBoolVector = [True, False, False, True]
> > ```
