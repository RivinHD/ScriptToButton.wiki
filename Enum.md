The Enum Property is a special variable which didn't exist like that in other programming languages. You can add a enum variable to the Properties by writing a new comment over the variable with the syntax:
<br><br> **#STB-Input-{Space}-Enum**
***
# Enum Syntax
The Enum is very special.
<br><br> syntax: **[ selected Item ,[ Items ]]**
<br><br>The variable must be of type list or tuple. The first element must be of type string and represents the **selected Item**. 
<br>The second element must be of type list or tuple, it represents the **Items** of the enumeration, which must be of type string


# Example
This Property is only displayed in the Panel.
```python
 #STB-Input-Panel-Enum
 MyEnum = ["dog",["cat", "bird", "dog", "sheep"]]
```
***

This Property is displayed in the Panel and also in the Dialog.
```python
 #STB-Input-Panel-Enum /// #STB-Input-Dialog-Enum
 MyEnum = ("dog",("cat", "bird", "dog", "sheep"))
```
***
This Property is only displayed in the Dialog.
```python
 #STB-Input-Dialog-Enum
 MyEnum = ("dog",["cat", "bird", "dog", "sheep"])
```